# composition conventions

## the meta files

Each file owns one kind of statement. A sentence goes where it's owned, and nowhere else.

| file | owns | never contains |
|---|---|---|
| `conventions.md` | rules to follow: level, sources, availability labels, notation, the checks, repository practice | how anything is drawn, what exists |
| `visual-conventions.md` | how a page is drawn: palette, type, page parts, figures, structure, interaction | rules about content, what exists |
| `references.md` | the catalog: textbooks, charts, and scores, each with its availability | rules, what is open |
| `status.md` | what exists, in a line each, and what is open | descriptions of features, verification results, history |
| `README.md` | the public front: what the hub is and the live link | rules, status, anything instructor-only |

A convention settled in conversation holds until it's written to the file that owns it.

Update by replacing, not appending. A change edits the sentence that's now wrong. Where no sentence is wrong, nothing is added: a file records the state, not the sequence of states that reached it.

A commit reference belongs in a commit, not in a file.

## level

Students run from lower-division undergraduates to graduate composers, and each piece of material is written for one level. Before a substantial piece, the level, the area (composition, orchestration, notation, or a tool), and the audience are confirmed. A short piece is inferred.

- Lower-division undergraduates read notation and know the fundamentals, and are new to writing their own music. Material defines each specialized term on first use and assumes no advanced theory or orchestration.
- Upper-division undergraduates have common-practice harmony and basic formal analysis. Orchestration and notation are treated as craft to refine.
- Graduate composers have the analytical and technical vocabulary of the field. Where an idea is contested, material names who holds each position, as one composer would for another.

Orchestration, notation, and analysis are tied to what the student is writing.

## sources

Conceptual and pedagogical questions are answered from the texts in `meta/references.md`, searched first. A claim the texts don't support is flagged rather than stated. Where a topic has no source, the gap is flagged and a handout offered. Bibliographic details are checked against the source itself.

Each entry in `meta/references.md` names where it is. "In project" means uploaded to the Claude project and searchable there. "Dropbox" means in the textbook folder named in the project instructions, read in a chat once Inés grants access to the folder for that chat. "Canvas" means in the students' Canvas set, out of reach from a chat: where a page needs a Canvas-only item, Inés supplies the passage or the score image.

Auner and the Tymoczko handouts are each two PDFs, and both are searched.

## notation

Music isn't engraved here. Score examples are images or files Inés or the student supplies, and materials analyze them as given.

## prose

Prose follows the "how I want you to communicate" section of Inés's profile.

## checks before pushing a page

Where a page has a `<script>` block, extract it and run `node --check`.

Render the page in jsdom and confirm every SVG has children and the console is clean. Click every button and confirm the same.

Check every external link and confirm it resolves at its final address.

## checks before pushing a meta file

Split every file in `meta/` and every `README.md` into sentences and report any that appear in two files, or twice in one. A hit means two owners for one statement; delete the copy outside its owner.

Grep the meta files for every path and identifier they name, and confirm each still exists. A moved file or a renamed class leaves the sentence that described it behind.

Read `status.md` end to end. Any sentence that would still be true if the work had gone differently is a rule and belongs in a conventions file; any sentence about what was done rather than what is, comes out.

## repository

Commits go to main, one logical change each, authored as Inés Thiebaut <ines.thiebaut@users.noreply.github.com>, and each is pushed. Commit messages name what changed.

A reorganization, a mass rename, or a deletion is described first and waits for confirmation.

Repo files aren't presented or attached in chat. Inés pulls locally.

Folders are added as materials need them. An area's folder is `score-studies/`, `orchestration/`, `notation/`, or `tools/`, and each page or tool is one HTML file in it.

`meta/` is Markdown and instructor-only by convention. GitHub Pages publishes the whole repository from the root of main: `meta/` and every Markdown file are public at the repo and at the Pages URL.

A student-facing page is linked from `index.html`, under its area, when it's built.
