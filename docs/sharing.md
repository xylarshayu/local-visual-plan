# Sharing a page

A rendered page is one HTML file, so the simplest way to share it is to send
the file. When a link is better, there are three options. All of them are
optional: nothing here runs unless you ask for it.

| You want | Use | What the reader needs |
|---|---|---|
| A durable link for a PR or a ticket | `share.mjs <page> --server <url>` | Network access to your share server |
| A link for the next half hour | `share.mjs <page> --tunnel` | Nothing; the link is public while it lives |
| Something readable inside the PR itself | `render.mjs <doc> --github` | Nothing; it is Markdown |

## A share server you host

`share/` is a small store for rendered pages. It is infrastructure you deploy
yourself; `install.sh` never touches it.

Standalone, with no dependencies:

```sh
PRESENT_SHARE_TOKEN=your-secret node share/serve.mjs --port 8787
```

Or mounted in an existing Fastify server:

```js
import sharePlugin from './share/fastify-plugin.mjs'
app.register(sharePlugin, { token: process.env.PRESENT_SHARE_TOKEN, dir: './share-data' })
```

Both mounts are thin wrappers over the same handler core (`share/core.mjs`),
and one test suite covers both.

The HTTP surface is three routes:

- `POST /p` takes a Bearer upload token and the raw `text/html` body. An
  optional `?ttl_days=` sets the lifetime (default 90, `0` keeps it forever).
  Uploads are capped at 8 MiB by default (`PRESENT_SHARE_MAX_BYTES`). The
  document id and title are read from the page itself, so the store never
  needs telling what it received.
- `GET /p/:id` serves the page back.
- `GET /healthz` is a liveness check.

`PRESENT_SHARE_DIR` (default `./share-data`) holds `manifest.json` plus one
`<id>.html` per share. A daily sweep deletes anything past its lifetime.
Tokens can also live in `<dir>/tokens.json`, as a label plus a SHA-256 hash
per secret, instead of one shared `PRESENT_SHARE_TOKEN`.

Push a page to it:

```sh
node skills/present/renderer/share.mjs .visual-plans/my-plan/index.html --server https://share.example
node skills/present/renderer/share.mjs .visual-plans/my-plan/index.html --server https://share.example --pr 482
```

`--pr <N>` also posts the link as a comment on that pull request through the
`gh` CLI. The upload token is read from `$PRESENT_SHARE_TOKEN`, or from the
variable named by `--token-env`. `share.mjs` ships inside the installed skill
and is self-contained; it does not import anything from `share/`.

### Security posture

The upload token is the trust boundary. Anyone holding it can publish
arbitrary HTML at your server's origin, so:

- tokens are compared in constant time (`timingSafeEqual`) and can be stored
  as hashes rather than plaintext;
- uploads are size-capped;
- share ids are 8 characters drawn from `crypto.randomBytes` with rejection
  sampling, so they are unbiased and not guessable from one another;
- every served page gets this Content-Security-Policy:

  ```
  default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:; font-src data:
  ```

  That enforces the offline promise on the server side: the page may run its
  own inlined code and can load or fetch nothing else. The policy does not
  set `form-action` and no policy blocks a top-level navigation, so a hostile
  wireframe body is limited, not ruled out: it could still post a form or
  redirect the tab.

The server has no reader authentication of its own. Put it somewhere only
your reviewers can reach (a private network, a VPN, an authenticating proxy).

## A temporary tunnel

```sh
node skills/present/renderer/share.mjs .visual-plans/my-plan/index.html --tunnel --minutes 30
```

Serves the one file from a local loopback port and opens a public tunnel to
it, by default with plain `ssh` to pinggy (no account), falling back to
`cloudflared`. Set `PRESENT_TUNNEL_CMD` to use your own command; `{port}` is
substituted.

This trades privacy for convenience on purpose. The link is unguessable but
it is on the public internet for as long as the tunnel lives, and a third
party carries the traffic. `share.mjs` prints that warning on every
`--tunnel` run, and refuses when the page title matches
`PRESENT_NO_TUNNEL_PATTERN`, a regular expression you set for confidential
markers.

## Markdown for a pull request

```sh
node skills/present/renderer/render.mjs doc.md --github
```

Writes `github.md` next to the HTML: a reduced GitHub-flavoured rendition
with native `mermaid` fences, callouts as GitHub alerts, and wireframes as
placeholders. Good enough to preview in a PR comment with no clicks, next to
or instead of a hosted link.
