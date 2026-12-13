---
title: Scoped API keys for the public API
objective: Let an org create API keys limited to chosen scopes, store only a hash of each key, and accept them on every /v1 route next to session tokens.
status: proposed
---

Today every `/v1` request in `shop` authenticates with a session token:
`requireAuth()` in `src/auth/middleware.ts` reads the bearer token, calls
`lookupSession()`, and hands the route an `Actor` whose permissions come from
the user's role. Integrations borrow a person's session, so they break when
that person logs out and they can do everything that person can. This plan
adds org-owned API keys that carry an explicit list of scopes, reusing the
existing permission check, audit log and migration runner. Nothing changes
for session tokens.

```diagram title="A request authenticating with an API key"
sequenceDiagram
  autonumber
  participant C as Client script
  participant M as requireAuth()
  participant K as keys repo
  participant P as can()
  participant H as Route handler
  C->>M: GET /v1/orders with Bearer shop_live_7Kq2Xw9p_...
  M->>K: findByPrefix("shop_live_7Kq2Xw9p")
  K-->>M: row with secret_hash, scopes, revoked_at
  Note over M: sha256(token) must equal secret_hash
  alt unknown, revoked or expired
    M-->>C: 401 invalid_key
  else key is good
    M->>P: can(actor, "orders:read")
    alt scope not granted
      P-->>C: 403 scope_not_allowed
    else granted
      P->>H: actor of kind api_key
      H-->>C: 200 orders
    end
  end
```

<!-- chapter: Decisions -->

Three choices here are expensive to undo once customers hold keys: the key
format, how keys are stored, and the create endpoint's contract. They are
pinned first; everything after them is ordinary code.

```callout tone=decision title="Hash at rest, look up by prefix, show once"
A key is `shop_live_` plus an 8-character public **prefix** plus 32 random
base62 characters. The database stores the prefix (unique index, safe to show
in the UI and in logs) and a **SHA-256 of the whole key**, never the key itself.
The plaintext is returned by `POST /v1/keys` once and is shown exactly once in
the Settings dialog. A lost key is revoked and replaced, never recovered.

SHA-256 rather than bcrypt is deliberate: the secret part carries about 190
bits of randomness, so there is nothing to brute-force, and a slow hash would
add tens of milliseconds to every API call.
```

```callout tone=risk title="A key is a long-lived bearer credential"
A leaked key works from anywhere until someone revokes it. The plan limits
the damage rather than preventing leaks: keys carry only the scopes they were
granted, they expire after 90 days unless the creator picks a term of up to
365 days, `last_used_at` shows a key that is still in use, revoke is one click
and takes effect on the next request, and the fixed `shop_live_` prefix lets secret scanners in CI and code hosts
recognise a pasted key.
```

```data-model title="Schema change"
+ api_keys
+   id uuid PK
+   org_id uuid FK -> orgs.id -- owner; keys outlive the user who made them
+   created_by uuid FK -> users.id
+   name text -- 1 to 64 chars, shown in Settings
+   prefix text -- unique; shop_live_ plus 8 base62 chars, public
+   secret_hash bytea -- sha256 of the full key
+   scopes text[] -- subset of the creator's permissions at creation
+   last_used_at timestamptz -- nullable, written at most once a minute
+   expires_at timestamptz -- 90 days after creation unless set, at most 365
+   revoked_at timestamptz -- nullable
+   created_at timestamptz
~ audit_events
~   actor_kind enum(user,system,api_key) -- was: enum(user,system)
+   api_key_id uuid FK -> api_keys.id -- set when actor_kind is api_key
.   org_id uuid FK -> orgs.id
. orgs
.   id uuid PK
.   name text
orgs ||--o{ api_keys : owns
users ||--o{ api_keys : created
api_keys ||--o{ audit_events : acts in
```

Keys belong to the org: `created_by` is recorded, and a key keeps working
when that person leaves.

```api-endpoint method=POST path=/v1/keys title="Create a key"
+ auth Bearer session token -- a key cannot mint another key
+ body name string -- required, 1 to 64 chars
+ body scopes string[] -- required, each must pass can() for the caller
+ body expires_in_days int -- optional, 1 to 365, default 90
request:
{
  "name": "Warehouse sync",
  "scopes": ["orders:read", "inventory:write"],
  "expires_in_days": 90
}
response 201:
{
  "id": "key_01J9ZK4T8M",
  "name": "Warehouse sync",
  "prefix": "shop_live_7Kq2Xw9p",
  "secret": "shop_live_7Kq2Xw9p_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "scopes": ["orders:read", "inventory:write"],
  "expires_at": "2027-03-13T00:00:00Z",
  "created_at": "2026-12-13T10:24:00Z"
}
response 403:
{
  "error": "scope_not_allowed",
  "message": "You cannot grant scopes you do not have.",
  "scopes": ["inventory:write"]
}
```

`secret` appears in this response and nowhere else: `GET /v1/keys` returns
the same object without it.

<!-- chapter: Implementation -->

```steps
# Add the api_keys table and the audit column
reuse src/db/migrate.ts -- the existing numbered SQL migration runner
new src/db/migrations/0042_api_keys.sql -- api_keys, unique prefix index, audit_events.api_key_id
edit src/db/schema.ts -- ApiKeyRow type next to SessionRow
> One additive migration. audit_events gains a nullable column and an enum value, so existing rows and readers are untouched.
# Generate and hash keys
reuse src/util/ids.ts -- base62(bytes, n) already encodes order ids
new src/keys/secret.ts -- generateKey(), hashSecret(), matches(), looksLikeKey()
new src/keys/repo.ts -- create, list, findByPrefix, revoke, touch
> The only genuinely new logic is the hashing helper, and it is pure.
> create() inserts under the unique prefix index; on a unique violation it generates a new key and tries once more, then fails. With 62^8 possible prefixes a second collision means a bug, not bad luck.
# Create, list and revoke keys over the API
reuse src/auth/permissions.ts -- can() checks each requested scope against the caller
reuse src/audit/log.ts -- record key.created and key.revoked
new src/routes/v1/keys.ts -- POST /v1/keys, GET /v1/keys, DELETE /v1/keys/:id
edit src/routes/v1/index.ts -- mount the keys router
> A caller can only grant scopes that can() already allows them, so a key never holds more than its creator could do.
# Authenticate requests that carry a key
reuse src/http/rateLimit.ts -- tokenBucket(id, perMinute), today called once per request with the org id
edit src/auth/middleware.ts -- branch on the shop_ prefix before the session lookup
edit src/auth/actor.ts -- Actor gains kind "api_key" and keyId
edit src/http/limits.ts -- a key actor also spends from its own bucket
> Session tokens are 32 hex characters and can never start with shop_, so the existing path is unchanged.
> No lookup cache. The prefix lookup is a unique-index point read, and a per-process cache cannot be evicted on other instances, so a revoked key would keep working for up to 60 s.
> Rate limits: each key has its own bucket, capped at 10% of the org bucket by default, so one script cannot starve the dashboard. The org bucket still applies.
# Settings page for keys
reuse web/components/DataTable.tsx -- the members list already uses it
reuse web/components/Dialog.tsx
new web/settings/ApiKeysPage.tsx -- list, create, revoke
new web/settings/CreateKeyDialog.tsx -- scope picker, then the key shown once with Copy
edit web/settings/nav.ts -- add "API keys" under Developer
> No new components: a table, a dialog and a checkbox list.
```

```filetree
. src/
+   src/db/migrations/0042_api_keys.sql -- new table, audit column
~   src/db/schema.ts -- ApiKeyRow
+   src/keys/secret.ts -- generate, hash, compare
+   src/keys/repo.ts -- queries
+   src/routes/v1/keys.ts -- create, list, revoke
~   src/routes/v1/index.ts -- mount
~   src/auth/middleware.ts -- key branch
~   src/auth/actor.ts -- kind api_key
~   src/http/limits.ts -- per-key bucket
.   src/http/rateLimit.ts -- reused as is
.   src/auth/permissions.ts -- reused as is
.   src/audit/log.ts -- reused as is
. web/settings/
+   web/settings/ApiKeysPage.tsx
+   web/settings/CreateKeyDialog.tsx
~   web/settings/nav.ts
. test/
+   test/keys.secret.test.ts -- format, hashing, compare
+   test/auth.api-key.test.ts -- 401, 403 and 200 paths
```

The middleware change is small. Everything that is not a key falls through
to the session lookup exactly as before.

```diff file=src/auth/middleware.ts mode=unified
@@ -1,4 +1,6 @@
 import { lookupSession } from "./session";
 import { unauthorized } from "../http/errors";
+import { keys } from "../keys/repo";
+import { looksLikeKey, matches } from "../keys/secret";
 import type { Actor } from "./actor";
 
@@ -14,6 +16,18 @@ export async function requireAuth(req: Request): Promise<Actor> {
@note: The only new path. Every request reads the row by its unique prefix, so a revoke takes effect on the next request. last_used_at is written at most once a minute per key, without waiting for the write.
   const token = bearer(req.headers.get("authorization"));
   if (!token) throw unauthorized("missing_token");
+  if (looksLikeKey(token)) return authenticateKey(token);
   const session = await lookupSession(token);
   if (!session) throw unauthorized("invalid_token");
   return session.actor;
 }
+
+async function authenticateKey(token: string): Promise<Actor> {
+  const prefix = token.slice(0, 18);
+  const row = await keys.findByPrefix(prefix);
+  if (!row || !matches(token, row.secret_hash)) throw unauthorized("invalid_key");
+  if (row.revoked_at || row.expires_at < new Date()) throw unauthorized("key_inactive");
+  if (!row.last_used_at || Date.now() - row.last_used_at.getTime() > 60_000) {
+    void keys.touch(row.id); // touch() logs and swallows its own errors
+  }
+  return { kind: "api_key", keyId: row.id, orgId: row.org_id, permissions: row.scopes };
+}
```

The hashing helper is the one piece of new logic worth reading closely.

```code lang=ts file=src/keys/secret.ts hl=11,15-16
@note line=5: base62(bytes, n) pads to exactly n characters, so every prefix is 18 long.
@note line=11: Plain SHA-256 on purpose: the input is random, not a password.
@note line=16: Constant-time compare, so response timing reveals nothing about the hash.
import { randomBytes, createHash, timingSafeEqual } from "node:crypto";
import { base62 } from "../util/ids";

export function generateKey() {
  const prefix = "shop_live_" + base62(randomBytes(6), 8);
  const plaintext = prefix + "_" + base62(randomBytes(24), 32);
  return { prefix, plaintext, hash: hashSecret(plaintext) };
}

export function hashSecret(plaintext: string): Buffer {
  return createHash("sha256").update(plaintext).digest();
}

export function matches(plaintext: string, stored: Buffer): boolean {
  const candidate = hashSecret(plaintext);
  return candidate.length === stored.length && timingSafeEqual(candidate, stored);
}

export const looksLikeKey = (token: string) => token.startsWith("shop_live_");
```

<!-- chapter: Settings page -->

Keys live under Settings, Developer. The list never shows a secret, only the
public prefix; the create dialog shows the full key once.

<!-- tabs:start -->
<!-- tab: Before -->

```wireframe surface=page title="Settings, Developer (today)"
<div class="wf-toolbar"><span class="wf-title">Settings</span><span class="wf-subtitle">Developer</span></div>
<div class="wf-col">
  <span class="wf-title">API access</span>
  <span class="wf-muted">Integrations sign in with a team member's session token. Ask that person to stay logged in.</span>
  <div class="wf-card">
    <span class="wf-title">Your session token</span>
    <div class="wf-row" style="padding:0"><input class="wf-input" value="a91f...e07c (expires when you log out)"><button class="wf-btn">Copy</button></div>
  </div>
</div>
```

<!-- tab: After: key list -->

```wireframe surface=page title="Settings, API keys"
<div class="wf-toolbar"><span class="wf-title">API keys</span><span class="wf-subtitle">3 active</span><span class="wf-spacer"></span><button class="wf-btn wf-primary">Create key</button></div>
<ul class="wf-list">
  <li class="wf-listitem"><span class="wf-col" style="padding:0;gap:2px"><span>Warehouse sync</span><span class="wf-muted">shop_live_7Kq2Xw9p</span></span><span class="wf-spacer"></span><span class="wf-badge">orders:read</span><span class="wf-badge">inventory:write</span><span class="wf-muted">used 2 min ago</span><button class="wf-btn wf-ghost">Revoke</button></li>
  <li class="wf-listitem"><span class="wf-col" style="padding:0;gap:2px"><span>Accounting export</span><span class="wf-muted">shop_live_Qm40dLzr</span></span><span class="wf-spacer"></span><span class="wf-badge">orders:read</span><span class="wf-muted">used yesterday</span><button class="wf-btn wf-ghost">Revoke</button></li>
  <li class="wf-listitem"><span class="wf-col" style="padding:0;gap:2px"><span>Old storefront</span><span class="wf-muted">shop_live_Hx2b91Te</span></span><span class="wf-spacer"></span><span class="wf-badge">products:write</span><span class="wf-muted">never used</span><button class="wf-btn wf-ghost">Revoke</button></li>
</ul>
```

<!-- tab: After: key created -->

```wireframe surface=sheet title="Create key dialog, after Create"
<div class="wf-toolbar"><span class="wf-title">Key created</span><span class="wf-spacer"></span><span class="wf-badge">shown once</span></div>
<div class="wf-col">
  <span class="wf-muted">Copy this key now. You will not be able to see it again; if you lose it, revoke it and create a new one.</span>
  <div class="wf-row" style="padding:0"><input class="wf-input" value="shop_live_7Kq2Xw9p_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"><button class="wf-btn wf-primary">Copy</button></div>
  <span class="wf-muted">Scopes: orders:read, inventory:write. Expires 13 Mar 2027.</span>
</div>
<div class="wf-row"><span class="wf-spacer"></span><button class="wf-btn">Done</button></div>
```

<!-- tabs:end -->

<!-- chapter: Rollout -->

Keys ship behind the existing `api_keys` feature flag, on for internal orgs
first.

- [ ] Security review of the key format and the hashing helper
- [ ] Docs page "Authenticate with an API key" drafted
- [ ] Migration 0042 dry-run against a staging snapshot
- [ ] One week on internal orgs with the flag on
- [ ] Alert on the rate of `invalid_key` 401s
- [ ] Flag on for every org
