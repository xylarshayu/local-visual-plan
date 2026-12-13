# The renderer

Everything a skill does on the page goes through one engine in
`skills/present/renderer/`. It is plain Node ESM with no `npm install`: the
Markdown parser (`marked`) and Mermaid are vendored in `renderer/vendor/`.

You can run it without an agent.

## Render a page

```sh
node skills/present/renderer/render.mjs doc.md --open
```

When a skill is installed (for example at `~/.claude/skills/present`), call the
renderer by its path inside that install directory:
`node <skill-dir>/renderer/render.mjs ...`. Your shell is usually in the
project you are presenting, and input and output paths resolve against it.

| Flag | What it does |
|---|---|
| `--out <path>` | Where to write the HTML. Default: `./.visual-plans/<slug>/index.html`, where `<slug>` is the kebab-cased title. Falls back to `/tmp/visual-plans/<slug>/index.html` when the working directory is not writable. |
| `--lean` | Leave out the inlined Mermaid bundle. The file drops from about 3.6 MB to under 300 KB and Mermaid diagrams show as labelled code. Drawn figures and steppers are unaffected. |
| `--open` / `--no-open` | Open the result in a browser. Off by default. The opener tries `$BROWSER`, `wslview`, `explorer.exe`, then `xdg-open`, and always prints a `url:` line you can click. |
| `--theme mono\|manual` | `mono` (default) is ink on white with one accent. `manual` is the original warm palette with hand-drawn diagrams. Overrides the `theme:` frontmatter key. |
| `--prev <path>` | The version to diff against for change highlights: an older source file or a rendered `index.html` (its embedded source is used). Default: the page being overwritten, when one exists. |
| `--fresh` | No change highlights. |
| `--replies <path>` | A JSON file of agent replies to reviewer notes, `{"replies":[{"anchor":"...","reply":"...","note":"..."}]}`, shown as inline cards at the elements they answer. |
| `--github` | Also write `github.md` next to the output: a reduced GitHub-flavoured rendition (native `mermaid` fences, callouts as GitHub alerts, wireframes as placeholders) for pasting into a PR comment. |
| `--watch` | Re-render on every save and serve the page at a loopback-only `127.0.0.1` URL with live reload. The file on disk stays pure: the reload snippet is injected at serve time only. The change-highlight baseline is frozen when the watch starts. |

## Recap a diff

```sh
node skills/present/renderer/recap.mjs [<range>] --open
```

`<range>` is `A..B`, a single ref (compared with the working tree), or nothing
(working tree and index against `HEAD`). `--staged` recaps only staged
changes; `--max-files N` sets how many per-file diff tabs to include (default
8). Token-shaped strings (API keys, AWS-style keys, PEM headers,
`Authorization:` values) are masked before any diff content enters the page.

## Check a rendered page

```sh
node skills/present/renderer/check.mjs .visual-plans/my-page/index.html
```

Loads the page in a local headless Chromium and fails, listing captions, for
any Mermaid diagram that did not render to SVG. It also warns about drawn
figures whose labels spill out of their box, overlap, or are too small. It
looks for a browser in `--browser`, `$PF_BROWSER`, common Chromium names on
`PATH`, then a Playwright cache. With no browser it skips and exits 0.

## Use it as a library

```js
import { renderPlan } from './skills/present/renderer/render.mjs'
const { html, title, slug, warnings } = renderPlan(markdownSource, { lean: false })
```

## The source format

A page is ordinary Markdown with a few fenced blocks (`steps`, `diff`, `code`,
`diagram`, `figure`, `stepper`, `data-model`, `api-endpoint`, `wireframe`,
`callout`, `questions`, `filetree`, `embed`) and HTML-comment directives for
tabs, collapsibles and chapters. Unknown blocks render as labelled `<pre>`, so
the file stays readable anywhere.

- [`references/format.md`](../skills/present/references/format.md): the block
  contract, authoring syntax and output HTML for every block.
- [`references/figures.md`](../skills/present/references/figures.md): when to
  draw a figure or a stepper, and how to draw one that passes the lint.
- [`references/diagrams.md`](../skills/present/references/diagrams.md): which
  Mermaid diagram for which job.
- [`references/wireframe.md`](../skills/present/references/wireframe.md): the
  wireframe class catalogue.
- [`references/feedback.md`](../skills/present/references/feedback.md): the
  export grammar and how an agent ingests it.

## Installing the skills

```sh
npx skills add xylarshayu/local-visual-plan            # all three skills
npx skills add xylarshayu/local-visual-plan -s present # only the base skill
```

The repo follows the open [Agent Skills](https://agentskills.io) layout, so
the [skills.sh](https://skills.sh) CLI installs it. Installed this way, `present-plan` and `present-recap` are thin adapters that
use the engine from the sibling `present` install, so install them alongside
it (the default does).

Or from a clone:

```sh
./install.sh
```

`install.sh` is POSIX `sh` and idempotent. It copies all three skills into
`~/.claude/skills/` (Claude Code) and `~/.agents/skills/` (the shared path
read by Codex, Gemini CLI, Cursor, OpenCode and Copilot), giving each adapter
its own copy of the engine so no install depends on another. Any `present`,
`present-plan` or `present-recap` folder already there is replaced. It also
removes installs under the project's earlier skill names (`visual-plan`,
`visual-recap`, `presentation-plan`, `presentation-recap`) so an old and a new
skill never both trigger. It deletes those folders without asking, and
BuilderIO's skills use the first two names, so move those aside first if you
have them.

## Repo layout

```
skills/
  present/
    SKILL.md            base skill: authoring, rendering and feedback craft
    references/         format.md, figures.md, diagrams.md, wireframe.md, feedback.md
    figures/            starter SVG figures (layer stack, exploded, plan, swimlane, ...)
    renderer/
      render.mjs        CLI and library: Markdown to one HTML file
      recap.mjs         git diff to page-shaped Markdown, then render
      check.mjs         post-render check in a local headless Chromium
      watch.mjs         --watch: re-render and live reload on loopback
      share.mjs         push a page to a share server, or open a tunnel
      github-md.mjs     --github: reduced rendition for PR comments
      open.mjs          browser opener
      template.html     output document shell
      styles.css, annotate.css
      interactivity.js  tabs, collapse, theme, chapters, steppers, Mermaid init
      annotate.js       notes, review panel, export, change navigator
      vendor/           marked, Mermaid, the Virgil font
      test/             offline tests and fixtures
  present-plan/SKILL.md   adapter: planning discipline and sign-off workflow
  present-recap/SKILL.md  adapter: diff recap workflow
share/                  optional self-hosted store for rendered pages
evals/                  trigger and behaviour evals for the skill prompts
tools/plan-browser/     a small local browser for a folder of rendered pages
examples/               source for the pages shown in the README
docs/design/            the original design notes
```

The renderer lives inside `skills/present/` on purpose: the development
layout and the installed layout are the same, so `SKILL.md` can always point
at `renderer/render.mjs`.
