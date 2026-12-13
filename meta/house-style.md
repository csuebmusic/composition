# house style

Canonical conventions for the composition lessons hub. This file is authoritative. When it disagrees with something said in conversation, defer to the file and flag the discrepancy so we can reconcile it. A convention lives in conversation until it stabilizes, then gets promoted here.

Canonical files:

- `meta/house-style.md` (this file)
- `meta/references.md` (the reference set, where each book is, and how to use it)

## style

The "how I want you to communicate" section of the profile preferences governs style, including the split between student- and public-facing output and the between-us layer. This file doesn't restate it.

## register

Register is set per material, not fixed for the project. Each piece is written to one of these levels.

Lower-division undergraduate: composers early in their training who read notation and know the fundamentals, but are new to writing their own music. Warm, clear, and scaffolded. Define specialized terms the first time they appear and build vocabulary deliberately. Assume they can read a score, not that they know advanced theory or orchestration.

Upper-division undergraduate: developing composers with theory and analysis behind them. More analytical, less glossed. Assume fluency with common-practice harmony and basic formal analysis, and introduce orchestration and notation practice as craft to be refined rather than concepts met for the first time.

Graduate: emerging professional composers. Rigorous and precise, written to them as peers. Assume analytical and technical fluency and the vocabulary of the field, and where an advanced or contested idea matters, situate it the way one composer would for another.

Internal and planning material (for us): practical and concrete. Where students get stuck, at each level, and what to do about it.

Connect technical work to creative outcomes: orchestration, notation, and analysis are in service of what the student is trying to write, so tie the craft back to the music wherever it is relevant.

## visual language

Student-facing materials are HTML built on the project's stylesheet, `assets/style.css`. Specs, READMEs, and internal notes are Markdown.

Colors are referenced through named CSS variables, never hardcoded hex in component CSS. The locked core palette:

```
--bg          #f7f7f4    soft near-white paper
--bg-alt      #ecece7    lifted panel: callouts, figures, tables
--ink         #1d2127    cool near-black, body text
--ink-soft    #4c515a    secondary text
--ink-faint   #838994    captions, footer, grid labels
--rule        #d2d1cb    panel borders, axes
--rule-soft   #e6e5e0    faint grid, section rules
--accent      #345b7d    steel blue, marks and links
--accent-soft #23415c    darker steel, emphasis on the page
--warn-bg     #f2ede3    caution panel
--warn-ink    #6b4a22
--serif       Courier Prime    mono-first: both names hold one face
--mono        Courier Prime
```

The palette shares its custom-property names with the other csuebmusic repos, so diagrams and widgets port between repos and re-skin themselves. Composition is mono-first: `--serif` and `--mono` both resolve to Courier Prime, its own identity apart from the sans-body audio repos. A ported widget that leaned on a sans body, or on caps for contrast, reads flatter here, so weight, size, and color carry the hierarchy instead. Typography is Courier Prime throughout, loaded from Google Fonts in the stylesheet.

Pages are self-contained and browser-only: viewable with no build step and no external runtime dependency.

Analytical and pedagogical diagrams (form, texture, register and orchestration maps, process) are hand-authored inline SVG in the house style. The SVG is written inline in the HTML, since CSS variables resolve only when the SVG is embedded, not when it is loaded through `<img src>`.

Notation is treated as given. Music is not engraved here. Score examples arrive as images or external files that you or the student supply, and materials reference and analyze them rather than typesetting them. `figure.score` carries a supplied score image.

Domain-specific diagram color families (instrument families for orchestration and register maps, section colors for form diagrams, voice colors for texture and process diagrams) are added to the stylesheet when the first diagram that needs them lands, the way the audio repos grew their meter and cable families.

## feedback

This is a lessons hub with no formal rubric. Feedback ties to the goal of the lesson and to the student's developing craft: what the piece is trying to do, what is working, and the next concrete move. Keep it constructive and actionable rather than purely evaluative, and pitch it to the student's level.

## git workflow

Commit directly to `main` using this project's token. One logical change per commit, with a descriptive multi-line message, and push after each commit so the work can be pulled locally. For destructive or wide-reaching operations (reorganizations, mass renames, deletions), describe the plan first and wait for confirmation before executing.

## repository layout

The structure lands as materials do rather than being imposed up front. The starting skeleton:

```
composition/
├── README.md              overview
├── index.html             the hub landing page
├── score-studies/         close-reading guides for specific scores and passages
├── orchestration/         orchestration lessons and handouts
├── notation/              notation lessons and handouts
├── tools/                 interactive analytical and pedagogical HTML
├── assets/                the repo's own style.css, score images, audio
└── meta/                  conventions files, ours only
```

## before drafting

Before a substantial deliverable, confirm the level (lower-division, upper-division, or graduate), the area (composition, orchestration, notation, or a tool), whether it is student-facing or for planning, and any length or format constraint. For short requests, infer and proceed.
