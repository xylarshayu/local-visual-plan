# local-visual-plan

Three agent skills and a Node renderer with no npm dependencies that turn a
plan, a git diff or any topic into **one self-contained HTML page** you review
in a browser. The page opens from `file://`, the renderer adds nothing that
loads from the network, and your notes go back to the agent as text you copy.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.png">
  <img alt="A rendered page: a side nav of chapters, and a drawn exploded view of the page's layers with a seven-step stepper, at the step that explains the review layer." src="docs/assets/hero-light.png">
</picture>

<sub>Real output: <a href="examples/tour/page.md"><code>examples/tour/page.md</code></a>, a tour of the renderer written in its own format and rendered by this repo. Every image below is a screenshot of a page rendered from <a href="examples/"><code>examples/</code></a>.</sub>

An agent's plan usually arrives as a wall of chat text, and approving it means
scrolling. Here the agent writes ordinary Markdown with a few fenced blocks,
`render.mjs` turns it into a page with real diffs, diagrams and stepped
figures, and you answer on the page: pin a note to any element, answer the
open questions, press Export, paste. The next render shows what changed, with
the agent's reply under each note.

No account, no server, no `npm install`. The renderer is plain Node with two
vendored libraries. [Quick start](#quick-start) is three lines.

## Three skills, one renderer

<table>
  <tr><th width="170" align="left">Skill</th><th align="left">What you get</th></tr>
  <tr><td><code>present</code></td><td>A page on any topic: a codebase, a design, a concept, a pile of notes</td></tr>
  <tr><td><code>present-plan</code></td><td>An implementation plan to sign off before code is written: ordered steps, file tree, diffs, open questions</td></tr>
  <tr><td><code>present-recap</code></td><td>A recap of a git diff: what changed, the key per-file diffs with Viewed boxes, secrets masked</td></tr>
</table>

You ask in plain words: "present how the auth flow works", "make a visual
plan for scoped API keys", "recap this branch". `present` holds the renderer
and the authoring guide. The other two are short skills that add the rules
for a plan or a recap and call the same renderer.

## What it renders

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/stepper-dark.gif">
  <img alt="Animation: a drawn pipeline diagram of the renderer. Stepping from 1 to 7 lights up one stage at a time while the text beside it explains that stage." src="docs/assets/stepper-light.gif">
</picture>

<sub>A <code>stepper</code> block: one drawn SVG and seven steps, each lighting the parts it talks about. Recorded from the tour page.</sub>

A page is Markdown plus these blocks. An unknown block falls back to labelled
code, so the source stays readable anywhere.

- **Code and change:** `diff` and `code` with notes on single lines and
  hunks, `filetree` with added, modified and deleted marks, `steps` that name
  what is reused and what is new.
- **Shape:** `data-model` for tables and relations, `api-endpoint` for a
  route with its parameters and example bodies, `wireframe` for UI mock-ups.
- **Pictures:** `diagram` (Mermaid, inlined), `figure` (an SVG you draw,
  linted and inlined), `stepper` (a figure explained one step at a time),
  `embed` (a local HTML file in a sandboxed frame that runs when you click).
- **Structure:** chapters with a side nav, tabs, collapsibles, callouts in
  four tones, a presenter mode.
- **Decisions:** one `questions` block, where each question carries a default
  the reader can accept or override.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/block-diff-dark.png">
  <img alt="A diff block: a file header, two hunks with old and new line numbers, added lines in green, and an author's note attached to the second hunk." src="docs/assets/block-diff-light.png">
</picture>

<sub>A <code>diff</code> block with the author's note on a hunk, from <a href="examples/plan/plan.md"><code>examples/plan/plan.md</code></a>, like the four below.</sub>

<table>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/block-data-model-dark.png">
        <img alt="A data-model block: three tables with typed columns and key marks, a new table and a new field in green, a changed enum with its old value struck through, and the relations listed below." src="docs/assets/block-data-model-light.png">
      </picture>
      <br><sub><code>data-model</code> showing a schema change</sub>
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/block-api-dark.png">
        <img alt="An api-endpoint block: POST /v1/keys with its auth and body parameters, a request body, a 201 response and a 403 error as collapsible JSON trees." src="docs/assets/block-api-light.png">
      </picture>
      <br><sub><code>api-endpoint</code></sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/block-code-dark.png">
        <img alt="A code block with a file name, line numbers, two highlighted ranges and three line notes." src="docs/assets/block-code-light.png">
      </picture>
      <br><sub><code>code</code> with line notes</sub>
    </td>
    <td valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/block-wireframe-dark.png">
        <img alt="A wireframe block inside tabs labelled Before, After: key list and After: key created. The open tab is a mock-up of a settings screen listing three API keys with a Create key button." src="docs/assets/block-wireframe-light.png">
      </picture>
      <br><sub><code>wireframe</code> in before and after tabs</sub>
    </td>
  </tr>
</table>

## The review loop

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/figure-review-loop-dark.png">
  <img alt="A drawn figure with three lanes. Reader: reviews, then exports one Markdown blob. Agent: resolves anchors to lines, edits page.md. Renderer: re-renders with replies. Reader: sees the changes and the replies." src="docs/assets/figure-review-loop-light.png">
</picture>

<sub>A <code>figure</code> block from the tour page.</sub>

1. **Review on the page.** Click a step, a hunk, a table row, a bullet, or
   select some text, and pin a note to it. Answer the open questions. Tick
   files as viewed. Everything is kept in that browser's `localStorage`.
2. **Export.** One button gives you a Markdown blob that starts
   `<!-- presentation-feedback v2 -->`: the checklist with what you ticked,
   each note with the anchor it sits on and a short excerpt, each answer with
   its question. The page sends
   nothing; you copy the text.
3. **Paste it to the agent.** The skill resolves every anchor to exact source
   lines through a map embedded in the page, edits the Markdown, and renders
   again with its replies.
4. **Read the next version.** Edited and new elements are marked, a navigator
   walks them (`n` and `p`), and each reply sits under the note it answers.
   The page keeps the anchor maps of earlier versions, so you can choose
   which version the change marks compare against.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/review-notes-dark.png">
  <img alt="A plan page under review: a file tree and a diff, and the review panel on the right listing four notes (one marked note to self), three answered questions and progress meters." src="docs/assets/review-notes-light.png">
</picture>

<sub>Round one on <a href="examples/plan/plan.md"><code>examples/plan/plan.md</code></a>: four notes pinned (one private, so it stays out of the export) and three questions answered. The export this produced is committed as <a href="examples/plan/feedback-export.md"><code>feedback-export.md</code></a>.</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/review-replies-dark.png">
  <img alt="The second version of the same plan: under the prefix field of a data-model block, an agent reply card that quotes the reviewer's note and answers it, and a panel listing what was edited, added and removed since version 1." src="docs/assets/review-replies-light.png">
</picture>

<sub>Round two: <a href="examples/plan/plan-v2.md"><code>plan-v2.md</code></a> rendered over the first page with <code>--replies examples/plan/replies.json</code>. The reply sits where the note was left, and the panel lists what changed since v1. Notes belong to one version of a page, which is why the panel counts 0 here.</sub>

The notes and answers in these two screenshots were typed into the real page
by a browser automation script and exported with the page's own Export
button.

A recap works the same way, with a Viewed box on each file:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/recap-dark.png">
  <img alt="A recap page: the tree of changed files with a note on each, then per-file diff tabs with two files ticked as viewed and the diff of github-md.mjs open." src="docs/assets/recap-light.png">
</picture>

<sub><a href="examples/recap/recap.md"><code>examples/recap/recap.md</code></a>: a recap of commit <code>e4a8ac8</code> of this repo.</sub>

## Quick start

You need Node.js and nothing else.

```sh
git clone https://github.com/xylarshayu/local-visual-plan
cd local-visual-plan
node skills/present/renderer/render.mjs examples/tour/page.md --out tour.html
```

Open `tour.html` in a browser. That is the page in the first screenshot. With
`--open` the renderer opens it for you on Linux and WSL; on macOS it prints
the path.

To have an agent write pages for you, install the skills:

```sh
npx skills add xylarshayu/local-visual-plan   # with the skills.sh CLI
./install.sh                                  # or from the clone
```

`install.sh` copies the three skills into `~/.claude/skills/` (Claude Code)
and `~/.agents/skills/` (the path shared by Codex, Gemini CLI, Cursor,
OpenCode and Copilot), replacing any `present`, `present-plan` or
`present-recap` folder already there. It also deletes folders named
`visual-plan`, `visual-recap`, `presentation-plan` and `presentation-recap`
from those two places, because they were this project's earlier skill names.
BuilderIO's skills use the first two names, so move those aside first if you
have them.
Then ask in the agent's chat: "present how the sync engine works", "make a
visual plan for this", "recap this branch".

Without an agent, the renderer is an ordinary command-line tool:

```sh
node skills/present/renderer/render.mjs doc.md --watch            # live reload on 127.0.0.1 while you write
node skills/present/renderer/recap.mjs HEAD~3..HEAD --out r.html  # recap a commit range
node skills/present/renderer/render.mjs doc.md --github           # also write a Markdown version for a PR comment
```

All flags, the library API and the source format are in
[docs/renderer.md](docs/renderer.md).

## Why it stays offline

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/figure-offline-dark.png">
  <img alt="A drawn figure of a boundary around your machine. Inside: page.md, render.mjs, index.html and a browser on file://. Outside: CDN script, web font and remote image, each marked never fetched; a share server reached only if you run share.mjs; and your agent, reached only by the text you copy." src="docs/assets/figure-offline-light.png">
</picture>

- **One file.** Styles, scripts, your figures and the review layer are inlined
  into the HTML. Mermaid (about 3.3 MB) is inlined only when the page has a
  diagram; `--lean` leaves it out, and the tour page drops from 3.6 MB to
  under 300 KB.
- **Nothing remote is added.** The renderer links no remote script,
  stylesheet or font, and a remote image written in Markdown becomes a
  labelled placeholder. Checked by hand, not in the test suite: opened from
  `file://` in Chromium with a request log attached, each example page made
  one request, for the file itself.
- **Nothing is sent.** Review state lives in `localStorage`, and the review
  layer has no code that sends it anywhere. The way out is the text you copy.
- **Sharing is a separate, deliberate command.** `share.mjs` can push a page
  to a small store you host yourself, served under a Content-Security-Policy
  that blocks every network load, or open a short-lived tunnel. See
  [docs/sharing.md](docs/sharing.md).

Two things are yours to control. Raw HTML in the Markdown, in prose or in a
`wireframe` body, reaches the page as written, so a `<script src="https://…">`
you put there will load. And an `embed` runs your local HTML file in a
sandboxed frame whose policy blocks HTTP but cannot block WebRTC. A page is
only as safe as its source. See [Status and limits](#status-and-limits).

## How it works

`renderPlan()` is one function from a Markdown string to an HTML string. It
reads the frontmatter, splits the page into chapters, lifts each fenced block
out behind a placeholder and renders it with its own renderer, runs the
remaining prose through a vendored `marked`, and stitches the pieces back.
Every element gets a stable anchor and a source-line range, embedded in the
page as a map. That map is what lets a note pinned in the browser come back
to the agent as exact lines to edit. The result goes into one template with
the CSS and JS inlined. The stepper animation under
[What it renders](#what-it-renders) walks through these stages.

The engine lives inside `skills/present/renderer/` on purpose, so the
development layout and the installed layout are the same. `recap.mjs` turns a
git diff into the same Markdown format and masks token-shaped strings before
any diff content reaches a page.

## Tests

```sh
node skills/present/renderer/test/run.mjs         # renderer, 183 tests
node skills/present/renderer/test/recap-run.mjs   # diff collector, 33
node skills/present/renderer/test/github-md.mjs   # --github output, 30
node skills/present/renderer/test/annotate.mjs    # review-layer logic, 17
node share/test/run.mjs                           # share server, 30
```

293 tests, offline, with nothing to install. A sixth suite,
`skills/present/renderer/test/browser.mjs`, drives rendered figures, steppers and embeds in a real
Chromium (35 checks) and needs Playwright to be available.

The skills themselves are prompts, and unit tests cannot see whether a prompt
triggers on the right request or writes a valid page. [evals/](evals/) covers
that: it runs the real `claude` CLI against labelled cases and grades the
result with code, not with a model. Results are committed in
`evals/results/`.

## Status and limits

- **A personal tool with one maintainer.** The agents listed above get the
  skills installed in the right place, but the evals only exercise Claude
  Code.
- **The evals are run by hand**, not in CI. The last committed results are in
  `evals/results/`.
- **The source is trusted.** Raw HTML in the Markdown, in prose or in a
  `wireframe`, is passed through to the page. Render Markdown that you or
  your agent wrote, not Markdown from a stranger.
- **An `embed` can reach the network over WebRTC.** Its sandbox and
  Content-Security-Policy block HTTP requests, not STUN traffic. Embed only
  code you have read.
- **A page with a Mermaid diagram is about 3.6 MB.** That is the price of
  opening anywhere with no network.
- **Export excerpts can run words together.** An excerpt is the element's
  text with the markup removed, so a note on a table row joins its cells. The
  committed export shows it.
- **Review state is per browser.** Notes live in `localStorage` for that page
  in that browser. To move a review, export it.
- **`--open` has no macOS opener yet**, and `check.mjs` (the post-render check
  for diagrams that failed to draw) needs a local Chromium and skips without
  one.
- **A wide Mermaid diagram can overflow** its column in a narrow window.
- **No minimum Node version is declared.** The numbers in this README were
  measured on Node 24.

## Docs

- [docs/renderer.md](docs/renderer.md): flags, recap, the checker, the library
  API, install details, repo layout.
- [docs/sharing.md](docs/sharing.md): the optional share server, tunnels, the
  PR fallback, and their security posture.
- [skills/present/references/format.md](skills/present/references/format.md):
  the contract for every block.
- [skills/present/references/feedback.md](skills/present/references/feedback.md):
  the export grammar and how an agent ingests it.
- [docs/design/](docs/design/): the original design notes.
- [tools/plan-browser/](tools/plan-browser/): a small local server for
  browsing a folder of rendered pages.

## Credits

Inspired by [BuilderIO/skills](https://github.com/BuilderIO/skills), whose
`visual-plan` and `visual-recap` skills set the bar for how an agent's plan
should look, and whose planning discipline (research first, lead with reuse,
decide the hard-to-reverse bets first, one block of open questions) is
adapted here. The renderer and everything it emits are an independent, fully
local implementation.

## Licence

MIT, see [LICENSE](LICENSE). The vendored `marked`, Mermaid and Virgil font
keep their own licences, listed in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
