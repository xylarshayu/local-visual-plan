<!-- presentation-feedback v2 -->
doc: scoped-api-keys-for-the-public-api (pf-33a224e249be)
source: examples/plan/plan.md

## checklist — 2/6 checked
- [x] Security review of the key format and the hashing helper [task:security-review-of-the-key-format]
- [x] Docs page "Authenticate with an API key" drafted [task:docs-page-authenticate-with-an-api]
- [ ] Migration 0042 dry-run against a staging snapshot [task:migration-0042-dry-run-against-a-staging]
- [ ] One week on internal orgs with the flag on [task:one-week-on-internal-orgs-with]
- [ ] Alert on the rate of invalid_key 401s [task:alert-on-the-rate-of-invalid-key]
- [ ] Flag on for every org [task:flag-on-for-every-org]

## note — field "api_keys.prefix" [data-model:schema-change:api-keys-prefix]
> prefixtextshop_live_ plus 8 base62 chars, public
prefix needs a unique index, and the plan should say what happens if a generated prefix collides.

## note — step "Authenticate requests that carry a key" [step:authenticate-requests-that-carry-a-key]
> Authenticate requests that carry a keyreusesrc/cache/lru.ts60 s lookup cache, the same one sessions useeditsrc/auth/middleware.tsbranch on t…
Revocation has to take effect at once. With the 60 s cache a revoked key keeps working for up to a minute on every instance. Evict on revoke, or drop the cache.

## note — hunk "src/auth/middleware.ts · hunk 2" [diff:src-auth-middleware-ts:h2]
> @@ -14,6 +17,21 @@ export async function requireAuth(req: Request): Promise<Actor> {
keys.touch() writes last_used_at on every request that carries a key: one UPDATE per API call. Write it at most once a minute per key.

## answer — "Who owns a key?" [q:who-owns-a-key]
accepted default: The org. created_by is recorded, and the key keeps working when that person leaves.

## answer — "Should keys expire by default?" [q:should-keys-expire-by-default]
custom: 90 days by default

## answer — "How are keys rate limited?" [q:how-are-keys-rate-limited]
custom: Per key, capped at 10% of the org bucket by default, so one script cannot starve the dashboard.
