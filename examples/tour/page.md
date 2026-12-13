---
title: How present turns Markdown into one page
objective: A tour of the renderer for someone who has never seen it. What goes into the file, how it gets there, how a review comes back, and why nothing loads from the network.
repo: https://github.com/xylarshayu/local-visual-plan/blob/master
---

<!-- chapter: One file, nothing loads -->

An agent writes a Markdown file. `render.mjs` turns it into a single `index.html` that a reader opens from disk. The renderer is plain Node: its only import outside the standard library is a vendored copy of `marked`, so there is nothing to install, and the page it writes makes no network request when it opens.

Everything the page needs is inside it:

| Piece | Comes from | Included |
|---|---|---|
| Stylesheets | `styles.css`, `annotate.css` | Always |
| Interactivity | `interactivity.js` | Always |
| Review layer | `annotate.js` | Always |
| Anchor map and source | `pf-anchor-map`, `pf-source` | Always |
| Your figures | each `.svg`, linted and inlined | Per figure |
| Change history | `pf-changes`, `pf-history` | When a previous version exists |
| Agent replies | `pf-replies` | When rendered with `--replies` |
| Mermaid | `vendor/mermaid.min.js` | Only if the page has a diagram, never with `--lean` |
| Hand-drawn font | `vendor/virgil.woff2`, base64 | Only for a hand-drawn diagram |

```callout tone=decision title="Inline everything, fetch nothing"
The page has to open with no server and no network: from a downloads folder, attached to a ticket, or archived next to the code. So every byte it needs travels in the file. The cost is size. Mermaid is the largest piece by far (about 3.3 MB in this checkout), so it is added only when a diagram needs it, and `--lean` leaves it out and shows the diagram source as code.
```

<!-- chapter: From Markdown to HTML -->

One function, `renderPlan()`, turns the source into the finished HTML string. It does not build one tree for the whole page. It cuts the page apart with placeholders, so that Markdown prose and the custom blocks each go through the code that understands them, and then stitches the pieces back together.

```stepper figure=figures/pipeline.svg title="One render, top to bottom"
code: fm skills/present/renderer/render.mjs | parseFrontmatter, computeDocId
code: chapters skills/present/renderer/render.mjs | transformChapters
code: extract skills/present/renderer/render.mjs | extractBlocks
code: blocks skills/present/renderer/render.mjs | renderBlock, loadFigure
code: prose skills/present/renderer/render.mjs | neutralizeRemoteRefs, tagProseAnchors
code: e-nest skills/present/renderer/render.mjs | transformGrouping, makeSegment
code: insert skills/present/renderer/render.mjs | renderMarkdownSegment
code: assemble skills/present/renderer/template.html
code: assemble skills/present/renderer/render.mjs | renderPlan

# Read the frontmatter
parts: src e-fm fm
key: Only five keys mean anything: title, objective, status, theme and repo.
changed: The page has a title and a docId.

Unknown keys are ignored. With no `title`, a leading `# H1` becomes the title. The docId is `pf-` plus the first 12 hex characters of the SHA-256 of the exact source bytes, so any edit to the file gives the page a new identity.

# Cut the page into chapters
parts: e-ch chapters
key: Chapters are found before anything else, so each one maps to real lines of the source.
changed: Each chapter has a section, an anchor and a side-nav entry.

A `<!-- chapter: Title -->` comment starts a chapter. Markers inside code fences are skipped.

# Lift the custom blocks out
parts: e-ex extract e-blocks blocks
key: Each recognised fence is rendered by its own renderer and parked behind a placeholder token.
changed: The Markdown now holds tokens where the blocks were.

A stepper, a figure, a diff or a table of questions never meets `marked`. An unknown block type is shown as a labelled code block; it is never dropped and never run. Figure files are read, linted and inlined at this point.

# Run the prose through marked
parts: e-prose prose
key: Only prose reaches marked, and remote references are neutralised on the way out.
changed: Headings, paragraphs, tables and list items carry anchors.

A remote image becomes a labelled placeholder, a remote link opens in a new tab, and a link to a sibling `.md` file is pointed at its `.html`. The function is shown below the stepper.

# Recurse into tabs and collapsibles
parts: e-nest
key: The body of a tab or a collapsible is a segment that goes through the same steps again.
changed: Nested blocks render like top-level ones.

Code fences cannot nest, so grouping is written with HTML comments. Each body is base64-encoded into a token with its line offset, so anchors inside it still point at the right lines.

# Put the blocks back
parts: e-in-prose e-in-blocks insert
key: Block HTML is inserted after marked has run, so marked never rewrites it.
changed: The body is complete.

# Assemble one file
parts: e-asm assemble e-out out
key: The template receives the body, the data islands, both stylesheets and both scripts, and Mermaid only when a diagram needs it.
changed: One index.html, written to the output path.

Every replacement into the template is a function, not a string. The Mermaid bundle contains sequences such as `` $` `` that a string replacement would treat as a pattern and expand.
```

The one step that guards the offline promise in prose is short enough to read whole:

```code lang=js file=skills/present/renderer/render.mjs hl=2,23
@note line=2: Protocol-relative URLs (//host/x) count as remote too.
@note line=11: A link stays a link: clicking it is the reader's choice, not a load.
@note line=23: A remote image is replaced by an inert span that shows its alt text.
function neutralizeRemoteRefs(html) {
  const REMOTE = /^(?:https?:)?\/\//i;
  html = html.replace(
    /<a\b([^>]*?)\shref\s*=\s*(["'])([^"']*)\2([^>]*)>/gi,
    (m, pre, q, url, post) => {
      // A sibling page's source (`ch2.md`) is rendered next to it as `ch2.html`.
      const sib = /^(?:\.\/)?([^/:?#]+)\.md(#.*)?$/i.exec(url.trim());
      if (sib) return `<a${pre} href=${q}${sib[1]}.html${sib[2] || ""}${q}${post}>`;
      if (!REMOTE.test(url.trim())) return m;
      const href = url.trim().replace(/^\/\//, "https://");
      const extra = /\starget\s*=/i.test(pre + post) ? "" : ` target="_blank" rel="noopener"`;
      return `<a${pre} href=${q}${href}${q}${post}${extra}>`;
    },
  );
  // Images with a remote src: replace with an inert labeled placeholder span.
  html = html.replace(
    /<img\b([^>]*?)\ssrc\s*=\s*(["'])([^"']*)\2([^>]*)>/gi,
    (m, pre, q, url) => {
      if (!REMOTE.test(url.trim())) return m;
      const shown = url.replace(/^(?:https?:)?\/\//i, "");
      const altM = /\balt\s*=\s*(["'])([^"']*)\1/i.exec(pre + " " + m);
      const label = altM ? altM[2] : shown;
      return `<span class="ext-img-placeholder" data-external-src="${esc(shown)}">${esc(label)}</span>`;
    },
  );
  return html;
}
```

<!-- chapter: What is inside the file -->

Open any rendered page in a text editor and you find the same layers, in this order from the top of the file to the bottom: the stylesheets in the head, then your content, then the data islands, then Mermaid if the page has a diagram, then the two scripts. The drawing stacks them with the first at the bottom, and groups `annotate.css` with the script it styles.

```stepper figure=figures/inside.svg title="One page, taken apart"
code: styles skills/present/renderer/styles.css
code: content skills/present/renderer/render.mjs | renderMarkdownSegment, loadFigure
code: islands skills/present/renderer/render.mjs | anchorMapScript, embeddedSourceScript
code: mermaid skills/present/renderer/vendor/mermaid.min.js
code: interact skills/present/renderer/interactivity.js
code: review skills/present/renderer/annotate.js | buildExportMarkdown
code: review skills/present/renderer/annotate.css

# The stylesheet
parts: styles
key: One stylesheet holds the design tokens for light and dark, and every figure paints with those tokens only.
changed: The page follows the system theme, or the reader's choice.

A figure that sets a literal colour is a render warning, which is why the drawings on this page change with the theme.

# Your content
parts: content
key: The rendered body: chapters, prose with anchors, the blocks, and each figure's SVG inlined.
changed: Every element a reader can comment on has a stable anchor.

Inlined figures are stripped of scripts, event handlers and `<foreignObject>`, and their ids are prefixed so two figures can both use `id="arrow"`.

# The data islands
parts: islands
key: Inert script tags carry the anchor map and the page's own source, so the page can explain itself to an agent later.
changed: An agent can map any note back to lines of the source.

`pf-anchor-map` is JSON: for each anchor, its kind, label and source lines. `pf-source` is the Markdown itself, base64-encoded. Three more islands appear only when they have something to say, drawn dashed: `pf-changes` and `pf-history` after a re-render, and `pf-replies` when the agent has answered notes.

# Mermaid
parts: mermaid
key: The largest layer, so it ships only when the page has a diagram and never under --lean.
changed: Diagrams render in the browser, in the page's own colours.

Drawn dashed because it is often absent. When present, the diagrams are rendered on load with Mermaid's `base` theme and colours read from the page's CSS tokens.

# Interactivity
parts: interact
key: Theme, tabs, side-nav scroll-spy, steppers and diagram rendering, in one plain script with no framework.
changed: The page responds to the reader.

# The review layer
parts: review
key: Notes, answers, Export and presenter mode. Review state is kept in localStorage under the page's docId.
changed: The reader can talk back.

A note can be for the agent or private to the reader; private notes are left out of the export. A page with more than one chapter also gets a Present button that shows one chapter at a time.

# One file
key: Six layers, one .html. Copy it, attach it, open it from disk.
changed: Nothing else is needed to read or review the page.
```

<!-- collapsible: Where each layer lives in the repo -->

```filetree
. skills/present/renderer/
.   skills/present/renderer/render.mjs -- the CLI and the whole pipeline
.   skills/present/renderer/template.html -- the shell every page is poured into
.   skills/present/renderer/styles.css -- tokens, layout, blocks, figures
.   skills/present/renderer/interactivity.js -- theme, tabs, scroll-spy, steppers, Mermaid
.   skills/present/renderer/annotate.js -- notes, answers, Export, presenter mode
.   skills/present/renderer/annotate.css -- the review layer's styles
.   skills/present/renderer/vendor/ -- marked for Node; Mermaid and Virgil for the page
.   skills/present/renderer/watch.mjs -- live reload for --watch
.   skills/present/renderer/check.mjs -- headless check of a rendered page
.   skills/present/renderer/share.mjs -- optional upload to a share server
```

<!-- collapsible:end -->

<!-- chapter: The review loop -->

A page is also a review form. The reader pins notes to anything with an anchor and answers the open questions. Export turns all of it into one Markdown blob, which the reader pastes into the agent's chat. Nothing is sent anywhere by the page itself.

```figure src=figures/review-loop.svg title="One round of review"
The reader reviews and exports; the agent resolves each note to source lines, edits page.md and re-renders with replies; the reader sees what changed.
```

The export starts with a fixed header. `doc:` names the page and its docId, and `source:` is the path of the Markdown, repo-relative when it sits in a git repo:

```code lang=text file="Export header (skills/present/renderer/annotate.js)"
@note line=2: The agent hashes the current source and compares. A mismatch means the page moved under the review.
<!-- presentation-feedback v2 -->
doc: how-present-turns-markdown-into-one-page (pf-…)
source: examples/tour/page.md
```

Then come up to three kinds of section, each heading naming an anchor in square brackets:

| Section | Holds | Agent's job |
|---|---|---|
| `## checklist` | every task-list item, checked or not | update the list |
| `## note` | the anchor's kind and label, a short excerpt, the note text | resolve the anchor, then edit |
| `## answer` | the question, then `accepted default:` or `custom:` | fold the decision into the page, drop the question |

The agent resolves each anchor through the page's `pf-anchor-map` to exact lines, or by matching the excerpt when the source has changed. It edits the Markdown, not the HTML, and re-renders over the old page. Because the previous page still sits at the output path, the renderer diffs against it: edited and new elements get a marker, and a changes navigator walks them. Replies are a small JSON file passed with `--replies`:

```code lang=json file=replies.json
{"replies":[{"anchor":"step:...","note":"short quote of the note","reply":"what the agent did"}]}
```

<!-- chapter: Why it stays offline -->

The renderer reads local files and writes one. The page it writes makes no network request on its own: there is no script or font to fetch, and remote images were replaced at render time. The only thing that leaves is text the reader chooses to copy. Sharing a page through a server is a separate command that the author runs on purpose.

```figure src=figures/offline.svg title="What crosses the boundary"
Inside the machine, page.md is rendered to index.html and opened from file://. CDN scripts, web fonts and remote images are never fetched. The Export text leaves only when the reader copies it, and a share server sees the page only if someone runs share.mjs.
```

```callout tone=warning title="Wireframes are trusted HTML"
A `wireframe` block's body is passed through as HTML on purpose, so a page is only as safe as its source. Render Markdown you or your agent wrote, not Markdown from a stranger. A shared page is served under a strict Content-Security-Policy, so even a hostile wireframe cannot fetch anything there.
```

<!-- tabs:start -->
<!-- tab: Live reload -->

`--watch` serves the page from a loopback-only server and reloads it on save. The reload script is added only to the copy it serves; the file on disk is the same as a plain render.

```diagram title="--watch, one save"
sequenceDiagram
  participant E as Editor
  participant W as fs.watch
  participant R as render.mjs
  participant S as Server on 127.0.0.1
  participant B as Browser
  B->>S: GET /__pf_events (EventSource)
  E->>W: save page.md
  W->>R: change event, 150 ms debounce
  Note over R: re-render, write index.html
  R->>S: rebuild done
  S-->>B: data: reload
  B->>S: GET /
  S-->>B: index.html plus the reload script
  Note over W: re-armed after every event
```

The watcher is re-armed after every event because editors that save by renaming a new file into place end the old watch. Any path other than the page and the event stream gets a 404.

<!-- tab: Sharing -->

`share.mjs` uploads a rendered page to a small server you host (`share/serve.mjs`), or serves it through a temporary tunnel. The upload is one endpoint:

```api-endpoint method=POST path=/p title="Upload a page"
. auth Bearer upload token -- compared as a SHA-256 hash, never stored in plain text
. query ttl_days int -- days to keep; default 90, 0 keeps it forever
. body page raw HTML -- the rendered index.html, at most 8 MiB by default
response 201:
{"id": "8 random characters", "url": "https://<server>/p/<id>", "docId": "pf-…", "title": "…", "expires_at": "ISO time, or null"}
response 401:
{"error": "bad or missing upload token"}
response 413:
{"error": "page exceeds max_upload_bytes (8388608)"}
response 400:
{"error": "empty or non-HTML body"}
```

Every shared page is served with this policy. Scripts and styles may only be inline, and images and fonts only `data:` URLs, so the page works as it did from disk and still cannot reach anything:

```code lang=js file=share/core.mjs
export const CSP =
  "default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:; font-src data:";
```

<!-- tabs:end -->

<!-- chapter: Open questions -->

```questions
# Should --watch also watch the figure files a page uses?
default: No, keep watching page.md only; save the page to pick up a figure change.
option: Watch every figure src as well -- one more watcher per file, re-armed the same way
option: Watch the page's folder -- simplest, but re-renders on unrelated files

# Should a page with diagrams be able to ship them pre-rendered?
default: No, keep rendering in the browser; it keeps diagrams in step with the theme.
option: Pre-render to SVG at render time -- drops the bundle, needs a headless browser at render time
option: Keep --lean as the only lighter option

# Should share.mjs warn before uploading a page with a wireframe?
default: No, the share server's policy already stops any network access.
option: Warn and ask for confirmation
option: Refuse unless --allow-wireframes is passed
```
