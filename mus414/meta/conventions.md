# mus 414 conventions

Everything for MUS 414 lives in `mus414/`, and its meta files are in `mus414/meta/`. The hub's top-level folders and files are for the private lessons.

## the course files

| file | owns | never contains |
|---|---|---|
| `meta/conventions.md` | rules for the course folder | what exists, course information |
| `meta/status.md` | what exists for the course, and what is open | rules, course information |
| `outline.md` | course information and the meeting chart | rules, status |
| `<family>.html` | topics and terms for one instrument family, linked from its meetings | course information, status |
| `templates/` | printable score templates for the Sevsay exercises, linked from the outline and the family pages that assign them | answers, clefs, key signatures |
| `worksheets/` | printable history worksheets for the score studies, answered in order on the students' own paper, and the semester timeline, linked from the family pages | answers |

## family pages

A family page has the topics and terms for one instrument family, divided by meeting. Its sections, in order:

- the instrument and its parts, first in the family's first meeting
- the topics, each term with a short definition in `dl.vocab`
- the module's exercises and their hints, where it has them
- score study: the terms in the module's score, in a table
- terms in four languages
- readings: the Adler, Piston, Sevsay, and Gould pages for each topic, and Solomon for percussion
- sources

A family page defines only what the tool pages don't. Registers and register colors are on `tools/instruments.html`; marks, techniques, players, and divisions on `tools/markings.html`; transpositions and wind clefs on `tools/transposition.html`; string harmonics on `tools/harmonics.html`. Where a topic is on one of these pages, the family page points to it in a sentence.

Sevsay's rules for condensed scores are on `strings.html`, and the other family pages point there.

Figures are drawn for the page from the facts in the sources. Scans of textbook pages aren't published.

Each family has a topic-by-source chart for Inés, sent in chat and not committed.

## shared with the hub

Repository practice, prose, and the checks before pushing are in `meta/conventions.md`. How a page is drawn is in `meta/visual-conventions.md`. Both apply to `mus414/`.
