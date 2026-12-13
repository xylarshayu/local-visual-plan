---
title: "Recap: renderer scripts run their main through a symlink"
objective: 7 files changed, 34 insertions(+), 12 deletions(-) in commit e4a8ac8 (e4a8ac8^..e4a8ac8).
---

Each renderer script with a command line decided whether it was being run
directly with `` import.meta.url === `file://${process.argv[1]}` ``. When the skill folder is
reached through a symlink (the commit message names the skills CLI, which
links skill folders instead of copying them), Node resolves the link for
`import.meta.url` but leaves `argv[1]` as typed, so the two never match:
`main()` was skipped and the script exited 0 having written nothing. The
commit replaces the check in all six scripts that have a command line and adds
a test that runs each one through a linked skill folder.

```diagram title="Why the old check never matched through a link"
flowchart LR
  L["node linked-skill/renderer/render.mjs"] --> A["process.argv[1]<br/>the path as typed, link kept"]
  L --> U["import.meta.url<br/>file URL of the real file"]
  A --> O{"before<br/>url === 'file://' + argv[1]"}
  U --> O
  O -->|"never equal through a link"| X["main() skipped<br/>exit 0, nothing written"]
  A --> N{"after<br/>realpath(argv[1]) ===<br/>realpath(fileURLToPath(url))"}
  U --> N
  N -->|"equal"| M["main() runs"]
```

```callout tone=decision title="Why real paths on both sides is the right comparison"
`fileURLToPath()` turns the module URL back into a path, decoding escapes
such as `%20`, and `realpathSync()` on both sides resolves every link in
either path, so "is this module the entry point" no longer depends on how
the script was reached. The `process.argv[1] &&` guard keeps the check safe
when there is no script argument at all, as under `node -e`.
`watch.mjs` needed no change: it has no command line of its own and is only
imported by `render.mjs --watch`.
```

```callout tone=risk title="One new way to fail: importing with an argv[1] that is not a file"
`realpathSync()` throws when its path does not exist. Importing a renderer
module from a process whose `argv[1]` is not a real file now fails at import
time, where the old string compare just returned false. For example
`node -e "import('./skills/present/renderer/render.mjs')" not-a-file`
rejects with `ENOENT`; the same import without the extra argument still
works. Normal use (running a script, or importing it from another script)
is unaffected.
```

## What was verified

| Invocation (Node 24, macOS) | Before, at `e4a8ac8^` | After, at `e4a8ac8` |
| --- | --- | --- |
| `node <real path>/renderer/render.mjs s.md` | writes the page | writes the page |
| `node <linked skill>/renderer/render.mjs s.md` | exit 0, no page | writes the page |
| `node "<dir with a space>/renderer/render.mjs" s.md` | exit 0, no page | writes the page |

The third row is a side effect the commit message does not mention: the old
check compared a percent-encoded URL with a raw path, so a space anywhere in
the path broke it the same way. At `e4a8ac8` the test suite reports 181
passed, 0 failed. The new test run against the parent commit's scripts fails
with "render.mjs exited without writing the page".

## Files

```filetree
. skills/present/renderer/
~   skills/present/renderer/check.mjs -- guard and two imports
~   skills/present/renderer/github-md.mjs -- guard and two imports
~   skills/present/renderer/open.mjs -- guard and two imports
~   skills/present/renderer/recap.mjs -- guard; fileURLToPath was already imported
~   skills/present/renderer/render.mjs -- guard; fileURLToPath was already imported
~   skills/present/renderer/share.mjs -- guard and two imports
~   skills/present/renderer/test/run.mjs -- new symlinked-install test
.   skills/present/renderer/watch.mjs -- unchanged, no entry point of its own
```

## Key changes

<!-- tabs:start -->
<!-- tab: run.mjs -->

```diff file="skills/present/renderer/test/run.mjs" mode=unified
@@ -10,7 +10,8 @@
 // Run:  node skills/visual-plan/renderer/test/run.mjs
 
 import assert from 'node:assert/strict'
-import { readFileSync, readdirSync, mkdtempSync, mkdirSync, writeFileSync, cpSync } from 'node:fs'
+import { readFileSync, readdirSync, mkdtempSync, mkdirSync, writeFileSync, cpSync, existsSync, symlinkSync } from 'node:fs'
+import { spawnSync } from 'node:child_process'
 import { tmpdir } from 'node:os'
 import { dirname, join } from 'node:path'
 import { fileURLToPath, pathToFileURL } from 'node:url'
@@ -2142,6 +2143,22 @@ fixture('<figure + stepper lint>', (check) => {
@note: The regression test. It links the skill folder into a temp dir and runs each script through the link, as an installed skill would be run.
   })
 })
 
+fixture('<run through a symlinked install>', (check) => {
+  check('the skills CLI links skill folders: through a link the renderer still writes its page and every script runs', () => {
+    const dir = mkdtempSync(join(tmpdir(), 'pf-symlink-'))
+    symlinkSync(join(__dirname, '..', '..'), join(dir, 'present'))
+    writeFileSync(join(dir, 's.md'), '# Hello\n\nA page.\n')
+    const run = (script, ...args) => spawnSync(process.execPath, [join(dir, 'present', 'renderer', script), ...args], { cwd: dir, encoding: 'utf8' })
+    const r = run('render.mjs', 's.md', '--out', 'out.html')
+    assert.equal(r.status, 0, r.stderr)
+    assert.ok(existsSync(join(dir, 'out.html')), 'render.mjs exited without writing the page')
+    for (const [script, ...args] of [['check.mjs'], ['github-md.mjs'], ['open.mjs'], ['share.mjs'], ['recap.mjs', '--help']]) {
+      const o = run(script, ...args)
+      assert.ok((o.stdout + o.stderr).trim(), `${script} exited ${o.status} without running`)
+    }
+  })
+})
+
 // ---------------------------------------------------------------------------
 // Summary + exit code.
 // ---------------------------------------------------------------------------
```

<!-- tab: check.mjs -->

```diff file="skills/present/renderer/check.mjs" mode=unified
@@ -29,7 +29,8 @@
 //      happens during best-effort auto-discovery and just skips)
 //   2  usage error (bad flags, missing argument, no such input file)
 
-import { existsSync, readdirSync, accessSync, constants, readFileSync, writeFileSync, mkdtempSync, rmSync } from "node:fs";
+import { existsSync, readdirSync, accessSync, constants, readFileSync, writeFileSync, mkdtempSync, rmSync, realpathSync } from "node:fs";
+import { fileURLToPath } from "node:url";
 import { join, resolve, delimiter } from "node:path";
 import { homedir, tmpdir } from "node:os";
 import { execFileSync } from "node:child_process";
@@ -322,6 +323,6 @@ function main() {
   process.exit(0);
 }
 
-if (import.meta.url === `file://${process.argv[1]}`) {
+if (process.argv[1] && realpathSync(process.argv[1]) === realpathSync(fileURLToPath(import.meta.url))) {
   main();
 }
```

<!-- tab: github-md.mjs -->

```diff file="skills/present/renderer/github-md.mjs" mode=unified
@@ -22,7 +22,8 @@
 // CLI:
 //   node github-md.mjs <plan.md> [--out <path>]
 
-import { readFileSync, writeFileSync } from "node:fs";
+import { readFileSync, writeFileSync, realpathSync } from "node:fs";
+import { fileURLToPath } from "node:url";
 import { resolve } from "node:path";
 
 /* ========================================================================== *
@@ -533,6 +534,6 @@ function main() {
   console.log(`github: ${outPath}`);
 }
 
-if (import.meta.url === `file://${process.argv[1]}`) {
+if (process.argv[1] && realpathSync(process.argv[1]) === realpathSync(fileURLToPath(import.meta.url))) {
   main();
 }
```

<!-- tab: share.mjs -->

```diff file="skills/present/renderer/share.mjs" mode=unified
@@ -16,7 +16,8 @@
 //   node share.mjs <index.html> [--server URL] [--token-env NAME] [--ttl-days N]
 //                  [--pr N] [--tunnel] [--minutes N] [--open]
 
-import { readFileSync } from "node:fs";
+import { readFileSync, realpathSync } from "node:fs";
+import { fileURLToPath } from "node:url";
 import { resolve } from "node:path";
 import http from "node:http";
 import { spawn, spawnSync, execFile } from "node:child_process";
@@ -394,6 +395,6 @@ async function main() {
   else await runServerMode(args, html);
 }
 
-if (import.meta.url === `file://${process.argv[1]}`) {
+if (process.argv[1] && realpathSync(process.argv[1]) === realpathSync(fileURLToPath(import.meta.url))) {
   main();
 }
```

<!-- tab: open.mjs -->

```diff file="skills/present/renderer/open.mjs" mode=unified
@@ -7,6 +7,8 @@
 
 import { spawnSync } from "node:child_process";
 import { resolve } from "node:path";
+import { realpathSync } from "node:fs";
+import { fileURLToPath } from "node:url";
 
 function hasCommand(cmd) {
   // `command -v` via the shell is the most portable existence check.
@@ -134,7 +136,7 @@ export async function openUrl(url) {
 }
 
 // CLI entry
-if (import.meta.url === `file://${process.argv[1]}`) {
+if (process.argv[1] && realpathSync(process.argv[1]) === realpathSync(fileURLToPath(import.meta.url))) {
   const target = process.argv[2];
   if (!target) {
     console.error("usage: node open.mjs <file>");
```

<!-- tab: recap.mjs -->

```diff file="skills/present/renderer/recap.mjs" mode=unified
@@ -16,7 +16,7 @@
 //     <range>   A..B, a single <ref> (compared to the working tree), or omitted
 //               (working tree + index vs HEAD). Use base..head for a PR/branch.
 
-import { readFileSync, writeFileSync, mkdirSync, accessSync, constants } from "node:fs";
+import { readFileSync, writeFileSync, mkdirSync, accessSync, constants, realpathSync } from "node:fs";
 import { dirname, resolve, join, basename } from "node:path";
 import { fileURLToPath } from "node:url";
 import { execFileSync } from "node:child_process";
@@ -466,6 +466,6 @@ async function main() {
   }
 }
 
-if (import.meta.url === `file://${process.argv[1]}`) {
+if (process.argv[1] && realpathSync(process.argv[1]) === realpathSync(fileURLToPath(import.meta.url))) {
   main();
 }
```

<!-- tab: render.mjs -->

```diff file="skills/present/renderer/render.mjs" mode=unified
@@ -12,7 +12,7 @@
 // CLI:
 //   node render.mjs <plan.md> [--out <path>] [--lean] [--open] [--no-open]
 
-import { readFileSync, writeFileSync, mkdirSync, accessSync, constants, existsSync } from "node:fs";
+import { readFileSync, writeFileSync, mkdirSync, accessSync, constants, existsSync, realpathSync } from "node:fs";
 import { dirname, resolve, join, isAbsolute, relative } from "node:path";
 import { fileURLToPath } from "node:url";
 import { createHash } from "node:crypto";
@@ -2513,6 +2513,6 @@ async function main() {
@note: The fix, identical in all six scripts: compare real paths on both sides instead of a URL string against a path.
   }
 }
 
-if (import.meta.url === `file://${process.argv[1]}`) {
+if (process.argv[1] && realpathSync(process.argv[1]) === realpathSync(fileURLToPath(import.meta.url))) {
   main();
 }
```

<!-- tabs:end -->
