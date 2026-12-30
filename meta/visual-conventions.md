# composition visual conventions

## palette

Soft near-white paper, cool near-black ink, and one steel-blue accent for marks and links.

Colors are addressed through these variables. Component CSS uses no hex values.

| variable | value | use |
|---|---|---|
| `--bg` | `#f7f7f4` | page background |
| `--bg-alt` | `#ecece7` | lifted panel: callouts, definitions, figures, code |
| `--ink` | `#1d2127` | body text |
| `--ink-soft` | `#4c515a` | secondary text |
| `--ink-faint` | `#838994` | captions, footer |
| `--rule` | `#d2d1cb` | panel borders, footer rule |
| `--rule-soft` | `#e6e5e0` | section rules, table rows |
| `--accent` | `#345b7d` | marks, links, labels |
| `--accent-soft` | `#23415c` | emphasis in text, link hover |
| `--warn-bg` | `#f2ede3` | caution panel ground |
| `--warn-ink` | `#6b4a22` | caution panel text and border |
| `--range-bar` | `#7396b5` | an instrument's range in a range chart |

The variable names are shared with the csuebmusic audio repos. MUS 312 uses its own names.

Diagram color families (instrument families, form sections, voices) are added to `assets/style.css` with the first diagram that needs them, and recorded in this table.

## type

Courier Prime throughout, at 400 and 700 with italics, self-hosted as woff2 in `assets/fonts/` in latin and latin-ext subsets, under the SIL Open Font License, with the license file beside them. `--serif` and `--mono` both resolve to it.

Hierarchy is set by weight, size, and color. A widget ported from a repo with a sans body, or with capitals for contrast, is restyled the same way.

Headings are written lowercase in the source, apart from acronyms and proper nouns.

## page parts

A page opens with `.title-block`, holding `h1` and `.subtitle`, then an optional `p.lede`. It closes with `footer.handout-footer`: "composition studio | inés thiebaut" on the left, and "CSU East Bay" on the right, linked to the [music department page](https://www.csueastbay.edu/music/index.html).

In the body: `.callout` with a `.callout-label`, `.warn` for a caution, `dl.vocab` for definitions, `ol.steps` for a numbered procedure, and plain tables. All of them live in `assets/style.css`.

A long reference page takes `nav.index`: a sticky index in a left column, with `a.group` for each section and `a.sub` for a subsection, that marks the section being read and becomes an inline list at 900px and narrower. Its CSS sits in the page.

## figures

Analytical and teaching diagrams (form, texture, register and orchestration maps, process) are hand-authored SVG written inline in the page, so the variables resolve. A diagram sits in a `figure` with a `figcaption`. A form diagram takes `figure.form-diagram`.

A supplied score image sits in `figure.score`, on `--bg` rather than the panel ground.

## structure

Student-facing pages are hand-authored HTML, one file each, linking `assets/style.css` with a `?v=N` query and `assets/favicon.svg`. Bump N whenever the stylesheet changes. Pages are self-contained: no build step, no runtime dependency, no external request. Page-specific CSS sits in a `<style>` block in the page and uses the variables above.

## interaction

A link off this site opens in a new tab: `target="_blank" rel="noopener"`. A link within the site opens in place.
