<!--
SPDX-License-Identifier: MIT
© 2026 Hannes Stauss (scalarion@nimblescape.com)
Licensed under the MIT License. See LICENSE in the repository root for details.
-->

# Requirements

This document lists what nimblescape Markdown Paper must do. It is the
specification of the extension and of the npm package
`@nimblescape/markdownpaper`. Each requirement has an ID as its heading, so
that code, tests and pull requests can link to it, for example
`[R-REN-004](docs/requirements.md#r-ren-004)`. The requirements state what is
decided, as a clean summary; the discussions that led to them are not part of
this document ([R-GEN-007](#r-gen-007)).

Markdown Paper makes the pages and the PDF of a document that is written in
Markdown, in a layout that the repository of the document defines: a folder
with a description of the fields, style sheets and templates. One renderer
makes the page preview in VS Code and the PDF, so the preview shows the pages
of the PDF. The extension nimblescape Markdown Notes keeps the notes of the
authors in the same Markdown files; the pages leave them out.

## Plan

The plan of Markdown Paper is a part of the Claude document
[One plan of all products](https://claude.ai/artifact/SatbygA2FkJiW3ob623NEy) ([decision 65](#decisions)). It lists
the decisions on Markdown Paper that wait for Hannes, among them the release
(step 15), each with a short description and a recommendation. The built
steps 1 to 49 keep the numbers that the code, the tests and the documents
name; their list is in the
[last version of the plan file](https://github.com/nimblescape/markdown/blob/23c2c0a/docs/plan.md#73-nimblescape-markdown-paper) in the
history of nimblescape Markdown.

## General

### R-GEN-001

**Purpose and the two packages.** Markdown Paper holds the workflow of a
paper: layouts, the renderer, the page preview, the PDF, the scaffold of new
projects, the instructions for AI agents, and the citations
([decision 1](#decisions), [decision 11](#decisions)). Markdown Notes holds
the notes and the footnotes of Markdown files and has its value on its own;
the two packages are split cleanly, and the notes stay plain Markdown.

- Markdown Paper uses Markdown Notes through its interface
  ([R-GEN-003](#r-gen-003)); Markdown Notes knows nothing of Markdown Paper.
- Markdown Paper works without Markdown Notes: then a Markdown file has no
  clean editing view and no slash commands of the notes, and the pages still
  leave the notes out ([R-REN-002](#r-ren-002)).
- The extension extends the editors that VS Code has for Markdown files and
  adds no editor of its own: the pages are in the Markdown preview of VS Code
  ([R-PRV-001](#r-prv-001)).

### R-GEN-002

**VS Code, Marketplace rules and privacy.** The extension supports VS Code
1.125 and later and uses no proposed API of VS Code, because the Visual Studio
Marketplace does not accept extensions that use one.

- Restricted Mode: the page preview, the checks and the scaffold work. A
  workspace that is not trusted cannot set the program of the browser
  (`browserPath` of [R-SET-001](#r-set-001)), so it cannot start a program.
- Virtual workspaces: the page preview and the checks work; "Export PDF"
  needs a file on the disk, because the browser reads the file and its images
  from the disk.
- The extension collects no telemetry. It connects only to GitHub, for the
  layouts on GitHub in the list of "New Project" ([R-NEW-004](#r-new-004)),
  and to the Zotero web API
  (`api.zotero.org`) after the author connected Zotero, for `/cite` and
  "Update Sources from Zotero" ([R-CITE-006](#r-cite-006)), and to
  `storage.googleapis.com` for the download of Chromium after the author
  agreed ([R-PDF-002](#r-pdf-002)). It starts a program only for "Export
  PDF": the browser of [R-PDF-002](#r-pdf-002).
- The command `mp` connects to GitHub for `create`, `layouts`, `new project`
  with a layout on GitHub, and `get`, which runs Git with the access of the
  author. `mp source`
  connects to the services of the metadata of sources in
  [R-CITE-005](#r-cite-005), only for the identifiers and files that its call
  names. `build` and `preview` with `--download-browser` connect to
  `storage.googleapis.com` for the download of Chromium, only when no browser
  is installed. The other subcommands connect to no address.
- The pages run only the scripts of the extensions of VS Code
  ([R-PRV-004](#r-prv-004)) and, in the PDF, those of the renderer
  ([R-REN-001](#r-ren-001)); a script in a Markdown file or in a layout does
  not run.

### R-GEN-003

**The interface of Markdown Notes.** Markdown Notes returns a versioned
interface from its activation, as the Git extension of VS Code does:
`getAPI(version)`. Markdown Paper asks for the version that it knows and works
without it.

- Version 1: `fileOf(uri)` returns the file behind a document of the clean
  editing view of Markdown Notes (scheme `markdownnotes`), so that the page
  preview, the checks and "Export PDF" read the file itself, with its
  footnotes. Markdown Paper asks `fileOf` for each document that is no file.
  Without the interface, the file is the open document with the same path.
- Also in version 1: `registerFormatStep(step)` with `applies(lines,
  file)` and `format(lines, file)`, a step of the formatter of Markdown Notes,
  for [R-CLI-002](#r-cli-002) and [R-CITE-004](#r-cite-004);
  `registerHiddenBlocks({ find(lines) })`, blocks at the end of a file that the
  clean editing view leaves out, for the database of [R-CITE-001](#r-cite-001);
  `registerSlashCommand({ label, description, detail, run(editor, range) })`, a
  slash command of the text editor (a slash and small letters), for `/cite`,
  `/citenarrative` and `/research` of [R-CITE-002](#r-cite-002) and for `/toc`, `/lof`,
  `/lot` and `/lol` of [R-REN-004](#r-ren-004). Each call returns a
  `Disposable`. Markdown Notes has them since commit `bf3b719` of its
  [pull request 1](https://github.com/nimblescape/markdownnotes-vscode/pull/1).
  Markdown Paper adds its format step with `registerFormatStep`
  ([R-CLI-002](#r-cli-002)); an older version of Markdown Notes without it
  gets no step.
- For `/research` ([decision 43](#decisions)), Markdown Notes has since
  commit `657ff6c` of its pull request 1: `registerSlashCommand` with
  `selection: true`, which offers the command only when a typed slash
  replaced selected text, puts the text back, and gives `run(editor, range)`
  the range of that text; and `registerHiddenMarkers({ find(lines) })`, parts
  of lines that the clean editing view leaves out and keeps at their text.
  Markdown Paper registers the database of the sources as a hidden block
  ([R-CITE-001](#r-cite-001)); each start marker `<wbr><!--[research-->`
  outside code, the anchor at the start of each entry of the reference list
  and, in a paper document, the markers of the lists of the special sections
  as hidden markers; and `/research`. A version of Markdown Notes without a
  function gets no such part.
- For the parts that the format step writes, Markdown Notes has
  `registerGeneratedParts({ find(lines) })` (decision 74 of Markdown Notes):
  parts of a line and blocks of whole lines that its clean editing view
  keeps read-only. Markdown Paper registers the text of each citation
  between its square brackets, each entry of the reference list and, in a
  paper document, each list of a special section with its markers and the
  text of each link to a heading that the format step writes
  ([R-REN-009](#r-ren-009)) ([R-EDIT-001](#r-edit-001),
  [decision 71](#decisions), [decision 73](#decisions)). An edit of such a
  part in the clean editing view goes back. Each entry of the reference
  list and each list is locked (`locked: true`): an edit that takes the
  whole part goes back too ([decision 84](#decisions)). A version of
  Markdown Notes without the function keeps these parts editable there.
- The npm package of Markdown Notes, `@nimblescape/markdownnotes`, gives its
  formatter as the library function `formatMarkdown(lines)` for
  [R-CLI-002](#r-cli-002).
- For its editor of a whole file, Markdown Notes loads the
  plugins that other extensions contribute in their package.json, and its
  version 1 has `registerEditorPlugin(name, connect)`, which connects the
  part of such a plugin in the other extension. Markdown Paper contributes
  its plugin of the editor ([R-EDIT-001](#r-edit-001)).
- The ID of Markdown Notes is `nimblescape.nimblescape-markdownnotes`.

### R-GEN-004

**Licenses.** `THIRD-PARTY-NOTICES.md` names every package that the build
bundles into the extension or into the npm package, with its version, its
license and the place of its source code, and holds the text of each license.
It also names the data files of other projects in the bundle, the CSL style
and the CSL locales of `csl/` ([R-CITE-003](#r-cite-003)), with their
authors and their license. citeproc-js has two licenses to choose from; the
extension uses it under the CPAL 1.0 and does not change its files
([decision 30](#decisions)).

### R-GEN-005

**Name and release.** The extension ID is `nimblescape.nimblescape-markdownpaper`,
the display name "nimblescape Markdown Paper", and the repository
`nimblescape/markdownpaper-vscode`. The publisher is
`nimblescape`. The npm package is `@nimblescape/markdownpaper` with the command
`mp` ([decision 5](#decisions), [decision 51](#decisions)). The release uses the same
workflows and checks as the other extensions of the publisher and follows
the [release rules](../CONTRIBUTING.md#release-rules). Nobody publishes the
extension or the npm package until the owner asks for it. Until the release,
nothing is published: no npm package, no extension on the Marketplace and no
release tag. Tests, the CI and other repositories that need a package or a
layout before the release install it from its GitHub repository, at a branch
or a commit ([decision 36](#decisions)).

### R-GEN-006

**Language.** The code, the settings, the commands and the documentation use
English terms: "table of contents", "list of figures", "list of tables",
"list of listings", "reference list", "appendix". The words that the renderer
writes into a document, such as "Inhaltsverzeichnis", "Abbildung 1" or "Anhang A", come from
the language of the layout ([R-LAY-005](#r-lay-005)).

### R-GEN-007

**This specification.** This document holds all requirements of Markdown
Paper and the decisions ([decision 12](#decisions)). The decisions that wait
for Hannes are in the Claude document [One plan of all products](https://claude.ai/artifact/SatbygA2FkJiW3ob623NEy), and the
section [Plan](#plan) links to it ([decision 65](#decisions)). Everything that
is built or decided is in it: each decision is also a requirement, each
function of the extension and of the command is described, and a change of
the code changes this document in the same commit
([decision 34](#decisions)).

- A requirement is the clean summary of a decision: what the extension or
  the command does. It holds no texts of the discussion, such as quotes of
  messages, their dates and times, or the choices that were not taken
  ([decision 23](#decisions)). It states what holds now, not how the
  decision came about, and links no discussion document and no earlier
  design ([decision 68](#decisions)).
- The same holds for every file of the repository: the other documents, the
  lists of features, the code comments and the titles of the tests state a
  request as a short summary, without quotes, names, dates or times.

### R-GEN-008

**Document driven.** The Markdown file holds everything that the reader reads
as text, so that it is complete on GitHub and for AI agents without a
renderer ([decision 26](#decisions)):

- The file holds the numbers of the captions (`Figure 1:`, `Table 2:`,
  `Listing 3:`), the numbers in the links to figures, tables, listings and
  headings, the lists of the special sections
  ([R-REN-004](#r-ren-004)), the code of the listings and the reference list.
- The formatter writes these parts and keeps them current, only from the
  file and its source files, the same in VS Code and on the command line, so
  that a check of the format in CI finds a file whose parts are old.
- The headings keep no numbers in the file, because a number changes the ID
  that GitHub gives a heading, and links from other files would break. The
  renderer numbers the headings ([R-REN-003](#r-ren-003)).
- The renderer adds only the look: the layout, the numbers of the headings,
  the page numbers, the numbers of the lines of a listing and the source
  after the caption of a listing. It does not number a caption again.

### R-GEN-009

**Development tools.** The extension uses the same TypeScript and ESLint
setup as the other nimblescape extensions ([decision 63](#decisions)):

- TypeScript is exactly version 6.0.3. typescript-eslint supports TypeScript
  only up to version 6.0, so Dependabot proposes no other version of
  TypeScript. A move to another version is one decision for all nimblescape
  extensions together.
- `npm run lint` checks the sources with ESLint and typescript-eslint, with
  the shared `eslint.config.mjs`: the recommended rules, and the rules that
  find promises that nobody waits for, with the types of the `tsconfig.json`
  files. CI runs it after the type check.
- `tsconfig.json` has the shared settings of the type check of the
  nimblescape extensions.

### R-GEN-010

**Built on nimblescape Markdown.** The renderer, the pages and the PDF of
Markdown Paper come from the packages of nimblescape Markdown
([decision 64](#decisions)):
[`@nimblescape/markdownrender`](https://github.com/nimblescape/markdown/tree/main/packages/markdownrender)
turns the text into HTML, and
[`@nimblescape/markdownlayout`](https://github.com/nimblescape/markdown/tree/main/packages/markdownlayout)
makes the pages of a layout with Paged.js and the PDF in Node.js
([R-ARCH-002](https://github.com/nimblescape/markdown/blob/main/docs/specification.md#r-arch-002)
of nimblescape Markdown). `mp build`, "Export PDF" and the page preview use
these packages, and the code of the extension holds no copy of them.

*(proposal)* The functions that only a paper needs are plugins of the
renderer and the layout: the plugin `paper` leaves out the notes of Markdown
Notes and the markers of the arguments to research, and gives the cites of the
listings their place and their links; the citations and the reference list in
CSL, the diagrams of Mermaid and PlantUML, and the hints of a template follow.
The functions that other documents need too, such as the lists of the special
sections, the captions and their numbers, the footnotes and the listings, are
parts of the packages. A function that the packages lack, and that is not a
function of the paper, goes into the packages first, in the repository of
nimblescape Markdown.

## Documents

### R-DOC-001

**Front matter.** A document is a Markdown file that starts with a front
matter: YAML between two lines `---`.

- The field `layout` names the layout ([R-LAY-001](#r-lay-001)): a folder of
  `layouts/`, a built-in layout, or a layout on GitHub with its reference
  `<owner>/<repository>/<folder>@<rev>` ([R-CLI-004](#r-cli-004)). A file
  without the field gets the built-in layout `plain`.
- The map `repos` names the repositories of the code of the listings, each
  with its reference `<owner>/<repository>@<rev>` ([R-CLI-004](#r-cli-004)).
- The other fields are the fields of the layout ([R-LAY-002](#r-lay-002)).
  The templates show them, and the PDF name uses them.
- The field `lang`, for example `lang: de-AT`, changes the language of the
  layout for this file: the hyphenation, the words of the renderer and the
  CSL locale of the citations ([R-CITE-003](#r-cite-003)).
- A new document gets a YAML comment as its first line in the front matter,
  with the command that prints its rules:
  `# nimblescape Markdown Paper. The rules of this file: npx -y @nimblescape/markdownpaper instructions document`.
  A document gets no HTML comment of a format of its own; the comment of the
  format of Markdown Notes stays the only one.
- The renderer reads the text after the front matter with the lines of the
  front matter as empty lines, so the line of each block is its line in the
  file ([R-PRV-003](#r-prv-003)).

### R-DOC-002

**Checks.** A file whose front matter has the field `layout` gets these checks,
in the text editor as warnings after a pause in typing, and with
`mp check <file>`:

- The layout must exist and be readable; else an error at the field `layout`.
- A problem of `layout.json` shows at the field `layout` and names the file.
- Each required field of the layout must have a value; else a warning at the
  field, or at the field `layout` when the field is missing.
- The value of a parameter must be one of its names; else a warning at the
  field that lists them ([decision 37](#decisions)).
- Each link to `#fig-…`, `#tab-…`, `#lst-…` or `#sec-…`, and each link whose
  text is a word and a number, such as `[Kapitel 2.1](#methoden)`, must find
  its figure, table, listing or heading ([R-REN-009](#r-ren-009)), and so must
  each entry of the list of a special section ([R-REN-004](#r-ren-004)).
- The checks of the sources and the citations: a citation style that cannot
  be applied ([R-CITE-003](#r-cite-003)), the lines of the database that are
  no source ([R-CITE-001](#r-cite-001)), the titles of citations and each
  `(RESEARCH)` ([R-CITE-002](#r-cite-002)), and the paragraphs of the
  reference list ([R-CITE-004](#r-cite-004)). All of them are warnings.
- The Markdown preview of a paper document adds the problems of the renderer,
  for example a template that does not exist. Each problem shows once.
- While the clean editing view of Markdown Notes shows a paper with the
  schema of its layout ([R-DOC-005](#r-doc-005)), Markdown Notes shows the
  problems of the front matter against the schema in the view, with quick
  fixes: a missing required field, a value that is not one of the names of
  a parameter, and a front matter that does not parse. Markdown Paper then
  leaves out its own warnings of these three in VS Code, so that each
  problem shows once; `mp check` keeps them.
- `mp check` prints each problem as `file:line:column: severity:
  message` on the standard error and exits with 0 without problems, 1 with
  problems and 2 when it cannot check.

### R-DOC-003

**Hover of a field.** The pointer on the key of a field of the front matter
shows the description of the field from `layout.json`, whether it is
required, the names of a parameter, and the default. The comment of a field in
a new document lists the names of a parameter too.

### R-DOC-004

**Paper documents and notes documents.** A Markdown file is a paper document
when it uses a feature of Markdown Paper, and a notes document when it uses
only features of Markdown Notes or none ([decision 17](#decisions)).

- The only feature of Markdown Paper that makes a file a paper document is
  the field `layout` of the front matter ([R-DOC-001](#r-doc-001),
  [decision 62](#decisions)). Citations ([R-CITE-002](#r-cite-002)) and a
  database of sources do not make a file a paper document.
- The features of Markdown Notes, such as notes, footnotes, figures and
  tables with their anchors, and links of `/ref`, do not make a file a paper
  document.
- A paper document gets the checks ([R-DOC-002](#r-doc-002)), its pages in
  the Markdown preview ([R-PRV-005](#r-prv-005)), and the button "Export
  PDF" in the menu "Run" of the title of each of its three views and of its
  Markdown preview to the side ([decision 75](#decisions)). "Show Page
  Preview" is in the Command Palette, because "Open Preview to the Side" of
  VS Code in the title of the text editor does the same.
- A paper document has the three views of a Markdown file of Markdown Notes
  ([R-PREV-006](https://github.com/nimblescape/markdownnotes-vscode/blob/main/docs/requirements.md#r-prev-006)
  of Markdown Notes, [decision 70](#decisions)): "Text Editor", the clean
  editing view of Markdown Notes; "Markdown Preview", its pages in its
  layout ([R-PRV-001](#r-prv-001)); and "Markdown Editor", the editor of a
  whole file of Markdown Notes with the plugin `paper`
  ([R-EDIT-001](#r-edit-001)). Markdown Notes gives the list of the editors
  and the buttons of the views; a notes document has the same three views
  without the parts of the paper.
- A notes document keeps the Markdown preview of VS Code, which Markdown Notes
  uses. "Export PDF" in the Command Palette and in the Explorer, and the
  command line, still make the PDF of any Markdown file, with the built-in
  layout `plain` when the file names no layout.

### R-DOC-005

**The front matter in the page of the editor.** The author changes the
front matter of a paper in the page of its editor, in both editors of
Markdown Notes; Markdown Paper has no view of its own for it
([decision 56](#decisions)):

- In the editor of rendered Markdown, the form of the front matter at the
  top of the file
  ([R-FM-001](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-fm-001)
  of nimblescape Markdown) shows it with the JSON schema of the layout that
  Markdown Paper gives ([R-EDIT-001](#r-edit-001)).
- In the clean editing view of Markdown Notes, the text editor of a paper,
  the front matter is text. Markdown Paper gives the same schema through
  `registerFrontMatterSchema` of Markdown Notes ([R-GEN-003](#r-gen-003)),
  with `repos` as a read-only key besides `layout`, which the schema marks
  read-only. The keys of the schema stay and only the text after a key
  changes; the lines of `layout` and `repos`, which only `mp create` and
  `mp get` write, stay as they are; the problems of the schema show as
  warnings with quick fixes; and the completion offers the keys and the
  values of the schema
  ([R-TEXT-009](https://github.com/nimblescape/markdownnotes-vscode/blob/main/docs/requirements.md#r-text-009)
  of Markdown Notes, [decision 72](#decisions)). Markdown Paper gives the
  schema again after a change of a file of a layout.
- In both editors, the keys of the layout keep their place: the author
  changes their values, but does not rename or remove them
  ([decision 69](#decisions)). An empty value keeps its key. A key that the
  layout does not know stays in the file after the keys of the layout
  ([decision 60](#decisions)).
- A document that is no paper gets no schema ([R-DOC-004](#r-doc-004)).
- The preview of a paper shows no front matter ([R-DOC-004](#r-doc-004)):
  its fields fill the templates of the layout.

## Layouts

### R-LAY-001

**The layout folder.** A layout is a folder `layouts/<name>/` in the
repository of the document ([decision 3](#decisions)).

- The renderer looks for the folder in the folder of the document, then in
  each folder above it up to the top folder of the workspace or of the
  command, and then in the built-in layouts. The first one counts.
- The name has letters, digits, `.`, `-` and `_`.
- The extension and the npm package hold the built-in layout `plain`: A4, a
  title page, numbered headings, the author and the page number in the
  footer, in English.
- The folder holds `layout.json`, the style sheets, the templates, fonts,
  images, and, for its maker, the source of the layout, for example a Word
  template.

### R-LAY-002

**`layout.json`.** The file describes the layout:

- `format`: `"nimblescape-layout 1.1.0"`, the name and the semantic version
  of the format, which the layout part of nimblescape Markdown reads
  ([R-GEN-010](#r-gen-010)). A higher minor version adds fields that an older
  renderer leaves out; a higher major version is a format that an older
  renderer does not read, and the checks say so. A layout of the format 1.0.0
  works without a change.
- `instructions`: the command that prints the rules of the format for AI
  agents, `npx -y @nimblescape/markdownpaper instructions layout`.
- `name`, `language` (a language tag such as `de-AT`), `citationStyle` (a
  built-in style or a CSL file of the layout folder,
  [R-CITE-003](#r-cite-003)).
- `stylesheets`, `before` and `after` (the templates of the fixed pages before
  and after the text), `document` and `preview` (the empty paper document and
  its PDF, [R-LAY-009](#r-lay-009)).
- `frontMatterSchema` (format 1.1.0): the file of the JSON
  schema of the front matter of the documents in the layout folder, from
  which the layout gets its fields when it has no `fields`.
- `fields`: the fields of the front matter, each with a description, and with
  `required` and `default` when needed. A field with `values`, a list of
  names, is a parameter of the layout: the author chooses one name in the
  front matter, and the style sheets read the choice from
  `data-field-<field>` ([R-LAY-008](#r-lay-008)). A layout can have any number
  of parameters, each with any number of names, and the layout keeps to itself
  what each name changes, for example the font and the margins of a variant
  ([decision 37](#decisions)).
- `$schema`: the JSON schema of `layout.json`,
  `schemas/layout.schema.json` of this repository. VS Code checks each
  `layouts/<name>/layout.json` with it and completes its keys; a layout of
  another repository names it with its address on GitHub.
- `headings`: `numbered`, `depth`, `unnumbered`, regular expressions of
  headings without a number, and `numberedSections`, the codes of the special
  sections that get a number ([R-REN-004](#r-ren-004)). `contents.depth`: the
  depth of the table of contents; `contents.front: false`: a table of contents
  without the chapters of the front part ([R-REN-013](#r-ren-013)).
  `hyphenate`, and `references.hyphenate` for
  the soft hyphens of the reference list ([R-REN-007](#r-ren-007)).
  `listings.lineNumbers`: the numbers of the lines
  before the code of a listing (`false` by default,
  [R-REN-011](#r-ren-011)). `pdfName`: the name of the PDF with fields, for
  example `{{matrikelnummer}}_{{author}}_{{type}}`. `terms`
  ([R-LAY-005](#r-lay-005)).
- Every path is relative to the layout folder and stays inside it.

`npx -y @nimblescape/markdownpaper instructions layout` prints the whole
format ([docs/layout.md](layout.md)).

### R-LAY-003

**Style sheets.** The style sheets of a layout use CSS Paged Media, which
Paged.js makes into pages ([decision 2](#decisions)): `@page` with size and
margins, margin boxes for the header and the footer, page counters,
`target-counter`, named pages, page breaks, and `@footnote`. The renderer
gives the style sheets fixed parts: the fields as attributes of `<body>` and
as CSS variables (`var(--field-author)` in a margin box), a class for each
template, the classes of the headings, of the special sections, of the
generated lists, of the captions, of the listings and the numbers of their
lines, of the footnotes, of the reference list and of the appendix. A relative `url()` names a file of the layout folder, for
example a font.

### R-LAY-004

**Templates.** A template is an HTML file of a fixed page, for example the
cover page or the affidavit, with the fields of the front matter:
`{{field}}` writes the value with HTML escapes, `{{#field}}…{{/field}}` writes
the part only when the field has a value, and `{{^field}}…{{/field}}` only when
it has none. A field without a value has the `default` of `layout.json`. A
template has no logic and no script; the renderer removes scripts and event
attributes. A relative `src` or `href` names a file of the layout folder.

### R-LAY-005

**Words of the language.** The renderer finds the special sections by the
words of their headings ([R-REN-004](#r-ren-004)), and writes the word of a
figure, of a table, of a listing and of an appendix before its number. The words come from
the language of the layout; German and English are built in:

| Code or word | German | English |
| --- | --- | --- |
| `TOC` | Inhaltsverzeichnis, Inhalt | Table of Contents, Contents |
| `LOF` | Abbildungsverzeichnis | List of Figures, List of Illustrations |
| `LOT` | Tabellenverzeichnis | List of Tables |
| `LOL` | Listingverzeichnis, Verzeichnis der Listings | List of Listings |
| `BIB` | Literaturverzeichnis, Literatur, Quellenverzeichnis, Quellen, Bibliographie, Bibliografie | Bibliography, References, Works Cited |
| `ADT` | Eidesstattliche Erklärung, Eidesstattliche Versicherung | Affidavit, Statutory Declaration, Declaration |
| `AST` | Abstrakt, Abstract, Kurzfassung, Zusammenfassung | Abstract, Summary |
| `ACC` | Danksagung, Dank | Acknowledgments, Acknowledgements |
| `FWD` | Vorwort | Foreword, Preface |
| `APX` | Anhang, Anhänge | Appendix, Appendices |
| figure | Abbildung | Figure |
| table | Tabelle | Table |
| listing | Listing | Listing |
| appendix | Anhang | Appendix |

`terms` of `layout.json` replaces the words of a code or of a word for the
layout. Another language gets the English words until a layout gives its own.

### R-LAY-006

**A layout from a Word template.** Many schools give a Word template, so an AI
agent makes the layout from it. `instructions layout` gives the agent the
steps: start the folder with `new layout`, read the XML files of the template
(paper size, margins, styles, numbering, header, footer, images, fonts), write
the style sheet and the templates, list the fields, make the PDF of an example
document, and compare its pages with a PDF of the template page by page until
they match. What CSS cannot do as Word does stays as a comment in the style
sheet.

### R-LAY-007

**A layout of another repository.** A layout can also come from another
repository on GitHub, for example one layout of the PHT for many students
([decision 18](#decisions), [decision 51](#decisions)). The folder
`layouts/` of the repository of the document counts first. The PHT layouts
have the repository `majikmate/markdownpaper-layout-pht`, under
CC BY-SA 4.0, and such a repository has a mark on GitHub by which Markdown Paper finds it and applies
it. The mark is the GitHub topic `nimblescape-markdownpaper-layout`: its name
names Markdown Paper, and the page of the topic,
<https://github.com/topics/nimblescape-markdownpaper-layout>, lists every
layout repository ([decision 29](#decisions)). The papers of one repository
can have different layouts, for example the thesis paper and the concept
paper of `scalarion/transcribe`. The PHT layouts are one folder for each
kind of work, without a version in the name ([decision 44](#decisions)):
`thesis/`, where each chapter starts on a new page, and `concept/`, the pages
of the concept paper, where a chapter follows the text before it; both have
the look of the PHT templates and the citation style of the PHT.

- A layout repository holds one layout at its root, or several layout
  folders, each with its own `layout.json`, up to two folder levels deep. The
  name of a folder is the name of its layout ([decision 41](#decisions)).
- A layout on GitHub has a reference: `<owner>/<repository>/<folder>`, with
  `@<branch, tag or commit>`, for example
  `majikmate/markdownpaper-layout-pht/thesis@main` ([decision 51](#decisions));
  the older form with `github:` before it still works. The front matter names
  it, and the renderer reads the layout from its clone in
  `.markdownpaper/repos/` of the project ([R-CLI-004](#r-cli-004)). A tag or a
  commit keeps the pages as they are; a branch follows the layout.
- An author who changes a layout copies it into `layouts/<folder>/`, and the
  documents name the copy, for example `layout: thesis`. The copy is a layout
  of the project: it stays as it is when the layout changes in its
  repository ([R-LAY-010](#r-lay-010)).
- There are no layouts in npm packages ([decision 51](#decisions)).

### R-LAY-008

**No logic in a layout.** A layout of version 1 holds only style sheets, the
templates and the fields of the front matter, which the pages get as
attributes, for example `kapitelumbruch: false` as
`data-field-kapitelumbruch="false"` ([R-REN-001](#r-ren-001)), on the body,
on the text `main.paper-text` and on each template section. Paged.js applies
the breaks and the named pages to the content without its body, so a rule
of a break or of a named page that depends on a field starts at the text or
at the template section, for example
`main.paper-text[data-field-kapitelumbruch="nein"] h1 { break-before: auto; }`. It holds no
script, because a layout from another repository would run its code on the
computer of the author ([decision 19](#decisions)). The renderer removes
scripts and event attributes from the templates ([R-LAY-004](#r-lay-004)).

### R-LAY-009

**The empty paper document and its preview.** Each layout holds an empty
paper document and its PDF, so that a person sees the pages of the layout
before choosing it, and a new document starts with an example of each
function ([decision 40](#decisions)).

- `document` of `layout.json` names the empty paper document, a Markdown file
  of the layout folder, and `preview` names its PDF, by convention
  `document.md` and `document.pdf`. The JSON schema of `layout.json` requires
  both fields. The checks of a document do not report a missing one, because
  the author of a document cannot change the layout.
- The front matter of the empty paper document holds the values of the cover
  page, for example the placeholder texts of the Word template of a school;
  its field `layout` is not used. A new document gets these values for the
  fields that its options or answers do not give, and a field without a value
  gets the `default` of `layout.json`.
- The text after the front matter explains how to write a document of the
  layout, with example texts: the text, the headings, the footnotes, the
  figures, the tables, the listings, the citations, the special sections, the
  notes and the PDF. It can link to VS Code and to the extensions.
- The files that the empty paper document links to, for example an image in
  `images/` or the code of a listing in `code/`, are files of the layout
  folder. A new project gets them at the same paths, and the links in
  `paper/paper.md` get `../` before them; a new document gets them beside it.
  Links in code blocks and in code spans stay as they are.
- `mp preview <layout folder>` makes the preview: it writes a
  project with the empty paper document into a temporary folder, runs the
  format steps of the paper (the citations, the reference list and the lists
  of the special sections), and writes the PDF into the layout folder, with
  the name of `preview`. `--write` also writes the formatted document back
  into the layout folder, with its own front matter.
- "New Layout" and a new project copy a layout without its preview PDF,
  because the PDF shows the pages of the other layout.
- The `layout.json` of a copy keeps the form of the file of the other layout,
  for example an array on one line: the copy changes only the fields whose
  values differ, such as `name` and `language`. So a comparison of the copy
  with the other layout shows only real changes.

### R-LAY-010

**The newest version of a layout on GitHub.** A project gets the newest
version of its layout on GitHub from the repository of the layout, not from a
copy ([decision 46](#decisions)):

- A project names a layout on GitHub by its reference with a rev
  ([R-LAY-007](#r-lay-007)), and `mp get` clones it into
  `.markdownpaper/repos/` ([R-CLI-004](#r-cli-004)). The project keeps no copy
  of it, and `layout.json` has no field that names where a layout comes from.
- `mp get` gives each reference to a branch the newest commit of the branch,
  with a fast-forward; a reference to a tag or a commit keeps its version, and
  `mp get -u` moves a reference to a tag to the newest tag.
- "Get Layouts and Repositories" in the Command Palette of VS Code runs
  `mp get` in a new terminal of VS Code, with the Git and the access of the
  author: in the folder of the Markdown file of the active editor or of the
  active Markdown preview, else in the folder of the workspace, which the
  author chooses when the workspace has more than one. `mp get` finds the
  project there, so the command gets the layouts and the repositories of
  `repos` of all papers of the project.
- A copy of a layout in `layouts/` is a layout of the project
  ([R-LAY-007](#r-lay-007)): no command changes it from the repository of the
  layout that it was copied from.

## Renderer

### R-REN-001

**One renderer for the preview and the PDF.** The renderer makes one HTML page
of a document in its layout; Paged.js turns it into pages in the page preview
and in the browser that prints the PDF ([decision 2](#decisions),
[decision 3](#decisions)).
The renderer and the pages are the ones of the packages of nimblescape
Markdown ([R-GEN-010](#r-gen-010)).

1. It reads the front matter and finds the layout ([R-LAY-001](#r-lay-001)).
2. It reads the style sheets and fills the templates with the fields.
3. It turns the Markdown text into HTML with markdown-it, with the raw HTML
   of the fixed list of safe elements
   ([R-REN-001](https://github.com/nimblescape/markdown/blob/main/docs/rendering.md#r-ren-001)
   of nimblescape Markdown), links from addresses and footnotes, and the steps of
   [R-REN-002](#r-ren-002) to [R-REN-010](#r-ren-010).
4. It writes the page: a content security policy that lets only the scripts of
   the renderer run, loads nothing from the internet and lets no form send
   data, the folder of the document as the base address for
   images, the style sheets, the fields, the fixed pages and the text, and
   Paged.js. The page reports when Paged.js has made all pages.

The renderer uses no API of VS Code, so the extension and the command line use
the same code. Scripts in the Markdown text or in a template do not run.

### R-REN-002

**Notes left out.** The pages leave out the notes of Markdown Notes, as
version 1 of its format defines them: each footnote whose label is `note-` and
four small letters or digits, its references, and the start markers
`<wbr><!--[note-7k2q color-->`. HTML comments do not show. Until Markdown Notes
gives this as a library function, the renderer does it itself at the level of
the tokens of markdown-it.

### R-REN-003

**Headings.** Each heading gets the ID that GitHub gives it, so that a Markdown
link to a heading, such as `[Kapitel 2.1](#methoden)`, works on GitHub and on
the pages without an added anchor ([decision 16](#decisions)). When the layout
numbers headings, the renderer numbers them as 1, 1.1, 1.1.1 to the depth of
the layout.

- The ID is the text of the heading as the file writes it, also a marker such
  as `{BIB}`, in small letters, without punctuation and with a hyphen for each
  space: `# Quellen {BIB}` is `quellen-bib`. The space before an HTML element
  at the end counts, as on GitHub: `## Leitfaden <a id="x"></a>` is
  `leitfaden-`. A second heading with the same ID gets `-1`, a third `-2`.

- A heading with `{-}` or `{.unnumbered}` at its end gets no number, nor do
  the headings below it. The marker does not show.
- A heading that a pattern of `headings.unnumbered` of the layout matches gets
  no number, nor do the headings below it.
- A file whose headings start with numbers, such as `# 1 Einleitung`, keeps
  its numbers, and the renderer adds none.

### R-REN-004

**Special sections and lists.** These sections have no chapter number, nor do
the headings below them ([decision 10](#decisions)), unless
`headings.numberedSections` of the layout names their code, for a template
that numbers its reference list ([decision 38](#decisions)):

| Code | Section |
| --- | --- |
| `TOC` | Table of contents (Inhaltsverzeichnis), a list |
| `LOF` | List of figures (Abbildungsverzeichnis), a list |
| `LOT` | List of tables (Tabellenverzeichnis), a list |
| `LOL` | List of listings (Listingverzeichnis), a list |
| `BIB` | Reference list (Literaturverzeichnis, Bibliography) |
| `ADT` | Affidavit (Eidesstattliche Erklärung) |
| `AST` | Abstract (Abstrakt) |
| `ACC` | Acknowledgments (Danksagung) |
| `FWD` | Foreword (Vorwort) |
| `APX` | Appendix part, with the appendices `APX-A`, `APX-B`, … ([R-REN-006](#r-ren-006)) |

- The renderer finds a special section by the words of its heading in the
  language of the layout ([R-LAY-005](#r-lay-005)), or by its code in curly
  brackets at the end of the heading, for example `# Quellen und Materialien
  {BIB}`. The marker does not show. `BIB` and `APX` count only as chapters
  (`#`).
- The heading gets the class `section-<code>`, the class `unnumbered` (not
  when it has a number) and the attribute `data-section` with the code, for
  example `data-section="BIB"`, and an appendix `data-section="APX-A"`.
- The file holds the list of each of these four sections, between two hidden
  markers under the heading that the author writes; the formatter writes the
  list and keeps it current ([decision 28](#decisions),
  [R-GEN-008](#r-gen-008)):

  ```markdown
  # Inhaltsverzeichnis

  <!-- toc -->
  - [1 Einleitung](#einleitung)
  - [1.1 Methoden](#methoden)
  - [Anhang A: Interviewleitfaden](#interviewleitfaden)
  <!-- /toc -->

  # Abbildungsverzeichnis

  <!-- lof -->
  - [Abbildung 1: Teilnehmende nach Schulstufe](#fig-teilnehmende)
  <!-- /lof -->
  ```

  The markers of the other lists are `<!-- lot -->` and `<!-- lol -->`. The
  numbers stand in the texts of the links; each figure, table and listing of
  a list needs its anchor `fig-…`, `tab-…` or `lst-…`, which the formatter of
  Markdown Notes gives each caption of a kind whose list marker the file
  holds. On GitHub the lists are lists of links. A list that the format
  writes for the first time gets these anchors in the same format: Markdown
  Notes runs its steps and the steps of other extensions again while the text
  changes, at most three rounds, so the step of the paper writes the entries
  with the anchors ([R-CLI-002](#r-cli-002)).
- The pages show the list of the file with the page of the target of each
  entry, which Paged.js writes with `target-counter`; the rest of the
  section does not show. An entry of the table of contents gets the level of
  its heading, and its number its own element, for the indent of the layout.
  An entry whose target is not in the file is a warning
  ([R-DOC-002](#r-doc-002)). The renderer compares the decoded target, so an
  entry of a heading with letters outside ASCII, such as
  `#eidesstattliche-erklärung`, finds its heading and its page.
- The format step of the paper writes the lists ([R-CLI-002](#r-cli-002)),
  and a section without the markers gets the same list from the renderer:
  the table of contents lists the headings to the depth of the layout, with
  their numbers, also the special sections and the appendices, but not its
  own heading; the list of figures, the list of tables and the list of
  listings list the label and the text of each caption
  ([R-REN-005](#r-ren-005), [R-REN-011](#r-ren-011)).
- The slash commands `/toc`, `/lof`, `/lot` and `/lol` insert the table of
  contents, the list of figures, the list of tables or the list of listings
  ([decision 76](#decisions)): the heading with the first word of the
  section in the language of the layout ([R-LAY-005](#r-lay-005)), such as
  `# Inhaltsverzeichnis`, and under it the list between its markers, as the
  format step writes it. On an empty line the section takes the line; in a
  paragraph it comes after the paragraph. An empty line stands before and
  after the section, a line follows it also at the end of the file, and the
  cursor stands at the end of the heading. A heading with other words keeps
  the section with its code in curly brackets, such as `# Übersicht {TOC}`.
  The commands work only in a paper document. A paper that has the section
  already, or the open marker of its list outside code, gets a message with
  the line of the heading, and no second section. The commands work in the text
  editor, also in the clean editing view of Markdown Notes, and in the
  editor of a whole file of Markdown Notes ([R-EDIT-001](#r-edit-001)).
- The reference list gets no soft hyphens, and the layout gives its entries
  their indent.

### R-REN-005

**Figures and tables.** A figure and a table have their caption in a
paragraph directly before them, with the number that the formatter of
Markdown Notes writes ([decision 8](#decisions), [decision 27](#decisions)),
and the lists of [R-REN-004](#r-ren-004) list them.

- A paragraph that starts with `Figure 1:` directly before an image alone in
  its paragraph is the caption of the figure, and the page shows it above the
  image, as APA 7 does:

  ```markdown
  Figure 1: Teilnehmende nach Schulstufe

  ![Teilnehmende nach Schulstufe](images/teilnehmende.png)
  ```

  An image alone in its paragraph without such a paragraph is a figure
  without a caption and without a number. An image within a line of text
  stays in the line.
- A paragraph that starts with `Table 1:` directly before a table is the
  caption of the table: `Table 1: Teilnehmende nach Schulstufe` shows
  "Tabelle 1: Teilnehmende nach Schulstufe" above the table.
- The word of the language works too, for example `Abbildung 1:` and
  `Tabelle 1:`. GitHub shows a caption as a paragraph above its figure or
  table.
- The pages keep the number of the caption in the file and do not number it
  again ([R-GEN-008](#r-gen-008)). A caption without a number, such as
  `Table:`, gets the next number of its kind, so that a file without the
  format still has numbers.
- The label is the word of the language and the number: "Abbildung 1",
  "Figure 1", "Tabelle 2". Figures and tables count apart, through the whole
  document; in the appendix see [R-REN-006](#r-ren-006).

### R-REN-006

**Appendix.** A document can have an appendix part. A chapter heading of the
words of `APX`, such as `# Anhang` or `# Appendix`, starts it, usually after
the reference list; each `##` heading in it is one appendix ([decision
9](#decisions)):

- The appendices are labeled with letters: "Anhang A", "Anhang B"
  (`data-section="APX-A"`, `APX-B`). A single appendix has no letter: "Anhang".
- The figures, the tables and the listings of an appendix are numbered by its
  letter: A1, A2, B1, as APA 7 does, also when it is the only appendix.
- The table of contents lists each appendix with its label: "Anhang A:
  Interviewleitfaden".
- The layout `plain` starts the appendix part and each appendix on a new page.

### R-REN-007

**Hyphenation.** Justified lines need hyphens, and the browser has no
hyphenation dictionary for every language on every computer. The renderer
puts soft hyphens into the words of the text by the language of the layout,
with the patterns of TeX, so the lines are the same on every computer. It
leaves out headings, links, code, captions, the generated lists, the
reference list, addresses, paths, and every part with the class `no-hyphens`.
Words joined by a slash, such as "Forschungsfrage/n", are words of the text;
a path starts with a slash or has a file name with an extension. A
layout turns it off with `"hyphenate": false`, and hyphenates the reference
list, but not its links, with `"references": { "hyphenate": true }`, as a
Word template with automatic hyphenation does ([decision 38](#decisions)).

### R-REN-008

**Footnotes.** A Markdown footnote goes to the foot of the page of its first
reference. The renderer numbers the footnotes 1, 2, 3 in the order of their
first references, whatever their labels are; a second reference shows the
number again, as a link to the footnote. A link to the outside with its own
text gets a footnote with its address ([R-PDF-005](#r-pdf-005)). The style
sheet of the renderer holds only the rules without which this does not work
in Paged.js, and the look of the links of the PDF; a layout gives the
footnotes their look. The inline footnotes `^[text]` are no footnotes: they
stay text, as on GitHub.

### R-REN-009

**Links to figures, tables, listings and headings.** The slash commands of Markdown Notes
write figures, tables and links to them ([decision 13](#decisions), [decision
15](#decisions)): `/figure` picks an image of the folder and inserts the figure
with its caption and its anchor, `/table` inserts a table with its caption and
its anchor, and `/ref` inserts a link to a figure, a table or a heading, with
the number of a chapter. The anchor stands at the end of the line of the
caption; the renderer also reads the anchor of a figure at the end of the line
of the image. A heading needs no anchor: a link to a heading is a plain
Markdown link to the ID of the heading ([R-REN-003](#r-ren-003), [decision
16](#decisions)):

```markdown
## Methoden

Figure 1: Der Plan der Studie <a id="fig-plan"></a>

![Der Plan der Studie](images/plan.png)

Table 1: Noten nach Schulstufe <a id="tab-grades"></a>

[Abbildung 1](#fig-plan) zeigt den Plan, [Tabelle 1](#tab-grades) die Noten,
[Kapitel 2.1](#methoden) die Methoden.
```

- The anchor gives the figure or the table its ID, and does not show.
- An anchor at the end of a heading, `## Methoden<a id="sec-methods"></a>`,
  is a second ID of the heading for links, for files that have one; it does
  not show, and the table of contents shows the heading without it.
- The renderer writes the text of each link whose text is a word and a
  number anew: the label of a figure, a table or a listing ("Abbildung 1",
  "Tabelle A1", "Listing 2"), the label of an appendix ("Anhang A"), and for
  another heading the word of the link and the number of the heading
  ("Kapitel 2.1"). So the page always shows the number of the caption or of
  the heading, also in a file whose links are old. A link with other words,
  such as `[den Plan](#fig-plan)`, and a link to a heading without a number,
  for example of a special section, keep their text.
- A link to `#fig-…`, `#tab-…`, `#lst-…` or `#sec-…`, or a link whose text
  is a word and a number, without its target is a warning
  ([R-DOC-002](#r-doc-002)).
- The formatter of Markdown Notes writes the numbers of the captions and of
  the links in the order of the file ([R-GEN-008](#r-gen-008)); the format
  step of the paper ([R-CLI-002](#r-cli-002)) writes the numbers of the
  headings in the links by the rules of the layout, so the file shows the
  numbers of the pages: `[Kapitel 7](#methoden)` becomes
  `[Kapitel 2.1](#methoden)`, and a link to an appendix gets its label, such
  as `[Anhang B](#daten)`. A link in code or in an HTML comment, a link with
  other words, and a link to a heading without a number keep their text.
  The text of such a link to a heading is read-only in the editor and in the
  clean editing view of Markdown Notes, as the numbers of the captions and
  of the links to figures, tables and listings are
  ([R-EDIT-001](#r-edit-001), [decision 73](#decisions)).
- Markdown Notes defines the form of the anchors and of the links in
  [R-XREF-001](https://github.com/nimblescape/markdownnotes-vscode/blob/claude/project-thread-on67uj/docs/requirements.md#r-xref-001),
  [R-XREF-002](https://github.com/nimblescape/markdownnotes-vscode/blob/claude/project-thread-on67uj/docs/requirements.md#r-xref-002)
  and
  [R-XREF-003](https://github.com/nimblescape/markdownnotes-vscode/blob/claude/project-thread-on67uj/docs/requirements.md#r-xref-003):
  it writes an anchor only at the end of the line of the image or of the
  caption, with a name from up to three words of the caption, for example
  `tab-participants-grade`, and its clean editing view hides the anchors. The
  renderer also reads an anchor on the line after the caption.

### R-REN-010

**Markdown plugins.** The page preview and the PDF show what the Markdown
extensions of VS Code add to the Markdown preview, for example the diagrams of
Mermaid and PlantUML ([decision 17](#decisions)).

- In the page preview, the pages have the text of the renderer of the PDF
  with the same plugins and the style sheets of the PDF, and the scripts of
  the extensions draw in it, because the pages are in the Markdown preview of
  VS Code ([R-PRV-005](#r-prv-005)).
- For the PDF, the renderer takes the markdown-it plugins of the extensions
  that contribute `markdown.markdownItPlugins`, as the Markdown preview of
  VS Code does: the extension activates them and gives their function
  `extendMarkdownIt` to the renderer, which calls it on its markdown-it before
  its own steps. The page of the PDF loads the scripts that these extensions
  contribute with `markdown.previewScripts`, also ECMAScript modules, and has
  their style sheets of `markdown.previewStyles` as text. Paged.js makes the
  pages after these scripts have drawn their content: when the page has not
  changed for 200 milliseconds and no diagram of Mermaid or PlantUML waits,
  at the latest 10 seconds after the page has loaded, and while PlantUML
  renders, 65 seconds after it drew its last block. The PDF leaves out the
  plugin, the scripts and the style sheets of the Markdown extension of
  VS Code itself, of Markdown Notes, because the PDF shows no notes
  ([R-REN-002](#r-ren-002)), and of nimblescape PlantUML, whose renderer the
  PDF has in every case ([R-REN-015](#r-ren-015)).
- The page of the PDF gives these scripts what the Markdown preview gives
  them: the colors of the theme with the values of a light theme, as in
  [R-PRV-005](#r-prv-005), and the class `vscode-light` on the body.
- A diagram of Mermaid stands in the middle of the text of its page, at most
  as wide as the text, without the parts for the screen: Mermaid puts each
  diagram into an area that the mouse moves and zooms, moved to the middle of
  the width of the page at the time of the drawing, with buttons. The pages of
  the PDF and of the preview leave out the movement and the buttons.
- Footnotes are part of the renderer ([R-REN-008](#r-ren-008)). When the
  plugin of another extension adds footnotes too, for example
  markdown-it-footnote of the extension "Markdown Footnotes"
  (`bierner.markdown-footnotes`, in the extension pack of Markdown Notes),
  the footnotes show as the renderer shows them, in the PDF and in the page
  preview: each footnote once, at the foot of its page, and the inline
  footnotes as text. A notes document keeps the footnotes of that extension
  in the Markdown preview.
- The renderer itself stays without an API of VS Code
  ([R-REN-001](#r-ren-001)): it takes the plugins, the scripts and the style
  sheets as input. On the command line there are no extensions of VS Code;
  its PDF has the PlantUML diagrams ([R-REN-015](#r-ren-015)) and the
  Mermaid diagrams ([R-REN-016](#r-ren-016)), no other drawings of
  extensions.

### R-REN-011

**Listings.** Markdown Notes writes listings of source code with `/listing`
([R-CODE-001](https://github.com/nimblescape/markdownnotes-vscode/blob/claude/project-thread-on67uj/docs/requirements.md#r-code-001)): a caption line with the cite of
the source, the comment of the source and a fenced code block, whose code
and cite its formatter keeps current
([R-CODE-002](https://github.com/nimblescape/markdownnotes-vscode/blob/claude/project-thread-on67uj/docs/requirements.md#r-code-002)):

````markdown
Listing 1: [Reading the fields](../src/fields.ts#L12-L30) (fields.ts, L12-L30)<a id="lst-reading-fields"></a>

<!-- listing: ../src/fields.ts#read-fields -->

```typescript
export function readFields(lines: readonly string[]): Map<string, string> {
  …
}
```
````

- A paragraph that starts with `Listing:` before a fenced code block, with
  the comment of the source between them or not, is the caption of the
  listing: the page shows "Listing 1: Reading the fields" above the code. The
  word of the language works too. The pages keep the number of the caption
  in the file, `Listing 1:`, which the formatter of Markdown Notes writes, and
  a caption without a number gets the next number, as for a table
  ([R-REN-005](#r-ren-005)). The listings count apart from the figures and
  the tables, through the whole document; in the appendix see
  [R-REN-006](#r-ren-006).
- The caption is a link to its source: the target names the file and the
  lines, `#L12-L30`, one line `#L12`, or the whole file without `#L`. After
  the link, the file holds the cite of the source in parentheses, "(fields.ts,
  L12-L30)", "(fields.ts)" for a whole file ([decision 25](#decisions)). A
  page cannot open the source, so the page shows the text of the caption
  without the link, and the cite of the file after it: "Reading the fields
  (fields.ts, L12-L30)". The renderer adds no cite of its own, and the list
  of listings has the caption without the cite. A listing of a public
  repository has the link on its cite ([R-PDF-005](#r-pdf-005)).
- With `"listings": { "lineNumbers": true }` the page shows the number of
  each line before the code of each listing, from 1 in each listing; the
  default is no numbers ([decision 24](#decisions)). Other code blocks get no
  numbers. A number is an element without text that the style sheet shows,
  so a copy of the code from the page preview leaves the numbers out.
- The anchor `lst-…` names the listing for links, and a link such as
  `[Listing 1](#lst-reading-fields)` gets its label
  ([R-REN-009](#r-ren-009)). A listing without an anchor has the ID
  `listing-1`.
- The style sheet of a layout finds the caption by the classes `caption
  listing-caption`, the cite by `caption-source`, the code block by
  `listing`, and the numbers of the lines by `line-number`
  ([R-LAY-003](#r-lay-003)). The captions get no soft hyphens
  ([R-REN-007](#r-ren-007)).
- GitHub and the Markdown preview of a notes document show the caption as a
  link to the source with the cite, and hide the comment and the anchor; the
  clean editing view of Markdown Notes also hides the brackets, the target of
  the link and the cite.

### R-REN-012

**Justified lines with shrinking spaces.** Word shrinks the spaces of a
justified line to fit one more word or syllable on it. A layout does the same
with a negative `word-spacing` on its justified paragraphs, for example
`word-spacing: -0.045em`: the browser breaks the lines with the narrow spaces
and then widens the spaces of each full line to the width of the text. The
last line of a paragraph is not justified, so after Paged.js has made a page,
the renderer gives the last line of each such paragraph that ends on the page
its natural spaces again, in the PDF and in the page preview; when the line
fits only with narrower spaces, they shrink only as far as the line needs. A
change that would add a line to the paragraph does not happen
([decision 38](#decisions)).

### R-REN-013

**The parts of a document.** A document has up to three parts, each from a
chapter (`#`) on, and each part is an element of its own, so that a layout can
give it its own pages, for example a footer without a page number in the front
part, the page number 1 on the first page of the body, and the numbers I, II,
… in the appendix part ([decision 39](#decisions)):

| Part | Element | Chapters |
| --- | --- | --- |
| Front part | `div.paper-part.paper-front` | The special sections `ADT`, `AST`, `ACC`, `FWD`, `TOC`, `LOF`, `LOT` and `LOL` before the first other chapter |
| Body | `div.paper-part.paper-body` | The chapters, from the first other chapter on, with the reference list |
| Appendix part | `div.paper-part.paper-appendix` | The appendix part, from its heading (`APX`) on ([R-REN-006](#r-ren-006)) |

- Text before the first chapter is in no part.
- A special section of the front part gets no number, also when
  `headings.numberedSections` names its code ([R-REN-004](#r-ren-004)); in the
  body it gets one, for example a list of figures after the chapters.
- With `contents.front: false` in `layout.json`, the table of contents lists
  no chapter of the front part, in the list of the formatter and in the list of
  the renderer.
- An entry of the table of contents for a heading of the front part or of the
  appendix part has the class `contents-front` or `contents-appendix`, so that
  the layout can show its page in other numbers, such as I, II, ….
- A `counter-reset: page 1` on a part makes its first page the page 1, and the
  pages after it count on from there, in the footers and in the table of
  contents. The browser does not carry a reset on one page to the pages after
  it, so the renderer sets the number of each page after the layout of the
  page.

### R-REN-014

**Hints as alerts of GitHub.** A block quote whose first line is only the
mark of an alert of GitHub, `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`,
`[!WARNING]` or `[!CAUTION]`, is an alert, as GitHub shows it: a box with a
title. A hint of a template under a heading, such as the text in a blue box of
a Word template that tells the author what a chapter holds, is such an alert
with the text of the template word for word ([decision 45](#decisions)):

```markdown
> [!NOTE]
> Bitte achten Sie darauf, dass der Bezug zum Berufsfeld Schule oder zum Schulunterricht im Titel sichtbar ist.
```

- The renderer writes an alert as GitHub writes it: `<div class="markdown-alert
  markdown-alert-note">` with `<p class="markdown-alert-title">Note</p>` and
  the text after the mark. The layout draws it, for example as the box of the
  template without its title ([R-LAY-003](#r-lay-003)). Another block quote
  stays a quotation (`blockquote`).
- The built-in layout `plain` draws an alert with a line on its left in the
  color of its kind and its title, as GitHub does.
- A hint at the start of the reference list stays before its entries
  ([R-CITE-004](#r-cite-004)).

### R-REN-015

**PlantUML diagrams.** Every PDF, of "Export PDF" in VS Code and of
`mp build`, shows the PlantUML diagrams of a fenced code block with
the info string `plantuml` as the Markdown preview of VS Code shows them with
the extension nimblescape PlantUML: the same engine, the same settings, the same
included files and the same layout engine ([decision 49](#decisions)).

- The renderer of nimblescape PlantUML draws the diagrams, from its npm
  package `@nimblescape/plantuml`
  ([R-NPM-001](https://github.com/nimblescape/plantuml-vscode/blob/main/docs/requirements.md#r-npm-001)),
  in VS Code also when the extension is not installed. The bundles hold its
  markdown-it plugin; the extension and the npm package
  `@nimblescape/markdownpaper` hold the script of its page, its style sheet
  and the engine in a folder `plantuml/`.
- Each diagram is vector graphics in the PDF: the script draws it as SVG in
  the page of the PDF, and the page copies it out of its shadow root before
  Paged.js makes the pages, because a copy of an element has no shadow root.
  A diagram with an error shows the message of PlantUML with the text of the
  block, as in the Markdown preview. A diagram stands in the middle of the
  text, at most as wide as the text.
- The page of the PDF allows no WebAssembly, as the Markdown preview of
  VS Code by default, so PlantUML arranges the diagrams with its own layout
  engine Smetana, and the diagrams have the colors of a light theme.
- The settings `nimblescape.plantuml.*`, such as `umlNotation`, come in
  VS Code from the settings of the document, and on the command line from
  the file `.vscode/settings.json` of the workspace folder of the document:
  the nearest folder above the document with a folder `.vscode` or `.git`,
  else the folder of the document.
- The diagrams include files (`!include`) relative to the folder of the
  document, only from that folder and the workspace folders in VS Code, or
  the workspace folder of the document on the command line, up to 1 MB each.
- The page preview in the Markdown preview of VS Code has the PlantUML blocks
  of the renderer of the PDF ([R-PRV-005](#r-prv-005)). The installed
  extension draws them; without the extension, the script of the page of the
  PDF from the npm package draws them, with the same settings. The pages get
  copies of the diagrams.
- The development tools install the package from npmjs.com at a fixed
  version of `package.json`, and `THIRD-PARTY-NOTICES.md` names that
  version ([R-GEN-004](#r-gen-004)).

### R-REN-016

**Mermaid diagrams on the command line.** The PDF of `mp build`
shows the diagrams of Mermaid as the Markdown preview of VS Code shows them
with its built-in Mermaid extension in a light theme
([decision 49](#decisions)). "Export PDF" in VS Code uses that extension
itself ([R-REN-010](#r-ren-010)).

- A fenced code block whose info string names a language of the setting
  `markdown-mermaid.languages`, by default `mermaid`, and a container
  `::: mermaid` up to its line `:::` are diagrams, as in the extension.
- The npm package `@nimblescape/markdownpaper` holds the script of the page
  that draws them, in a folder `mermaid/`: the version of Mermaid of the
  Mermaid extension of VS Code 1.144 (11.17.2) with the layouts ELK and tidy
  tree. The script writes the elements, the IDs and the message of an error
  as the extension does. The diagrams of ZenUML and the icon packs `logos`
  and `mdi` of the extension are not part of it.
- The settings `markdown-mermaid.lightModeTheme`, by default `vscode`, which
  takes the colors of the light theme of the page, `markdown-mermaid.languages`
  and `markdown-mermaid.maxTextSize` come from the file `.vscode/settings.json`
  of the workspace folder of the document, as in [R-REN-015](#r-ren-015).
- Each diagram is SVG in the PDF, in the middle of the text and at most as
  wide as the text ([R-REN-010](#r-ren-010)).
- A new version of VS Code with another version of Mermaid makes a new version
  of the script.

### R-REN-017

**No text lost or shown twice at a page break.** Every line of the text shows
on exactly one page, in the PDF and in the page preview
([decision 81](#decisions)). The layout of the library does this
([R-LAYOUT-002](https://github.com/nimblescape/markdown/blob/main/docs/rendering.md#r-layout-002),
[R-LAYOUT-004](https://github.com/nimblescape/markdown/blob/main/docs/rendering.md#r-layout-004)):

- A word in which a page breaks ends the page at one of its soft hyphens,
  with a hyphen, and the next page starts with the rest of the word.
- After Paged.js has made a page, the layout measures the page again: text
  that still lies outside the page goes to the next page, from the last place
  before it where a line can break.
- The next page starts at exactly the place of the break, also in a
  paragraph with a text that repeats, such as "). " after each citation.
- A reference to a place in a source, such as "S. 18 – 19", "p. 3",
  "Kap. 2" or "§ 8", and a range of numbers with a dash, such as
  "2015 – 2023", stay on one line. The text stays the same for search and
  copy in the PDF.

## PDF

### R-PDF-001

**Export PDF.** "Export PDF" in the title bar of a Markdown file, in each
of its three views ([R-DOC-004](#r-doc-004)), and `mp build <file>` write
the PDF of the document.

- The PDF goes beside the Markdown file, with the name that `pdfName` of the
  layout gives; `--output` names another file, and `--html` also writes the
  HTML page.
- The extension shows the progress, and opens the PDF when the setting
  `openPdf` is on ([R-SET-001](#r-set-001)).
- The command prints the path of the PDF and the problems of the document. It
  exits with 0 for a PDF without problems, 1 for a PDF with problems, and 2
  when it wrote no PDF.

### R-PDF-002

**The browser.** An installed Google Chrome, Chromium or Microsoft Edge prints
the PDF ([decision 6](#decisions)). The extension and the command find it at
its usual places on Windows, macOS and Linux; the setting `browserPath`, the
option `--browser` or the environment variable `MARKDOWNPAPER_BROWSER` names
another program. The browser starts without a window, with a profile of its
own in a temporary folder, and talks with the renderer through a pipe, not
through a network port. Without a browser, the message says how to install
one or how to name it.

- When no Chrome, Chromium or Edge is installed, the extension and the command
  download Chromium once and use it ([decision 6](#decisions)). The download
  asks first in VS Code, and needs the option `--download-browser` of `pdf`
  and `preview` on the command line.
- The download is the headless shell of Chrome for Testing, the build of
  Chromium that the Chrome team makes for programs that print and test pages,
  in one fixed version of the package (156.0.8078.80), from
  `storage.googleapis.com`. Its size and its SHA-256 hash must be the values
  of the package for each platform: Windows, macOS on Intel and Apple
  silicon, Linux on x64. Chrome for Testing has no build for Linux on ARM.
- The download goes into the cache of the user, which the extension and the
  command share: `%LOCALAPPDATA%\nimblescape-markdownpaper\Cache` on Windows,
  `~/Library/Caches/nimblescape-markdownpaper` on macOS, and
  `$XDG_CACHE_HOME/nimblescape-markdownpaper` or
  `~/.cache/nimblescape-markdownpaper` on Linux. An installed browser comes
  before the download.

### R-PDF-003

**The finished PDF.** The PDF loses the marks of the soft hyphens of
[R-REN-007](#r-ren-007), so search and copy find whole words. It gets the
title, the author, the subject and the language of the document in its
metadata, and "nimblescape Markdown Paper" as its creator.

### R-PDF-004

**Only PDF.** The only output of a document is the PDF; there is no Word file
([decision 21](#decisions)).

### R-PDF-005

**The links of the PDF.** Built in step 38 ([decision 52](#decisions)).

- Every reference inside the paper is a link to its target: the links to
  headings, figures, tables and listings, the entries of the lists of the
  special sections, the footnote marks, a second reference to a footnote, and
  each citation to its entry in the reference list. A link inside the paper
  has the color of the text, without an underline, a box or another mark; the
  style sheet of the renderer gives every layout this look
  ([R-REN-008](#r-ren-008)).
- A link to the outside stays a link and looks the same. A bare web address
  and an autolink `<https://…>` show themselves, and so does a link whose
  text is its address. The reference list writes the full address, a DOI as
  `https://doi.org/…`, as APA 7 asks. A Markdown link with its own text to an
  outside address shows its text, and a footnote gives the address, so that a
  printed page shows every address: the footnote is numbered with the other
  footnotes, a second link to the same address shows the number of that
  footnote, and a link inside a footnote gets the address in parentheses after
  its text. An e-mail link shows the address without `mailto:`. An author
  writes no footnote for an address.
- The caption of a listing has no link. A listing from a public repository
  has the link to the shown lines on its cite, for example
  `(api.ts, L12-L30)`, and the address in a footnote, as every link to the
  outside with its own text; a listing from a private repository has none. A
  repository is public when the Git configuration of its clone says so
  ([R-CLI-004](#r-cli-004)); a missing clone counts as private. A listing of
  the repository of the paper itself has a relative link on its caption, and
  so no link in the PDF.

## Page preview

### R-PRV-001

**The pages in the Markdown preview.** The Markdown preview of VS Code shows
the pages of a paper document ([R-DOC-004](#r-doc-004)) in its layout, as the
PDF prints them ([R-PRV-005](#r-prv-005)). "Open Preview to the Side" of VS
Code in the title bar, and "Show Page Preview" in the Command Palette, open
the Markdown preview beside the text editor;
the keys and buttons of the Markdown preview of VS Code work as for any
Markdown file, and VS Code restores the preview after a restart. A file of
the clean editing view of Markdown Notes shows the pages of its text
([R-GEN-003](#r-gen-003)).

### R-PRV-002

**Updates.** The preview makes the pages again after a pause in typing (the
setting `previewDelay`, [R-SET-001](#r-set-001)), and after a change of a
file of the layout. It makes the new pages beside the old ones and then shows
them, so the pages do not flicker, and it keeps the place on the page.

VS Code loads the page of the preview again for "Markdown: Refresh Preview"
and for each change that an extension asks for in this way, for example a
note that Markdown Notes selects, or a click in the menu "Zoom"
([R-PRV-007](#r-prv-007)). The pages then show at the place of the
pages of before, not at the top: the script of the pages keeps the place of
the pages of its file in the storage of the page (`sessionStorage`), which
stays when VS Code loads the page again.

The script also keeps the last pages of its file in this storage, with their
styles and a key of the content they come from. When VS Code loads the page
again for the same content, the pages of before show again at once, without
a new layout: for example, a click on a note changes only the selected note.
The attributes `data-selected`, `data-reveal`, `data-deselect` and
`data-hidden`, with which Markdown Notes marks the selected note and the
hidden highlights, and the attribute `data-zoom-request` of the menu "Zoom",
do not count for the key. The pages show after VS Code
has scrolled the empty page. Pages too large for the storage are not kept,
and the page makes them again after each load.

### R-PRV-003

**From a page to the line, and back.** The pages keep the lines of the file
on their blocks (`data-line`), so the Markdown preview of VS Code works on the
pages as on any Markdown file: a double click on a page shows its line in the
text editor, and the preview follows the scrolling of the text editor and the
other way round.

### R-PRV-004

**Links and safety.** A link to a place in the document goes to that place on
the pages, and Go Back returns to the link ([decision 79](#decisions)): the
page keeps the place before the click, and Go Back and Go Forward return
through the places with the keys that the user binds to Go Back and Go
Forward of VS Code, for example Option+Cmd+Left, which Markdown Notes gives
the page (decision 87 of Markdown Notes; without Markdown Notes, the
default keys of VS Code apply), with
the back and forward buttons of the mouse, and with the buttons "Back" and
"Forward" at the bottom right of the preview, which show while there is a
place in their direction (the way back in a rendered page of nimblescape
Markdown,
[R-REN-004](https://github.com/nimblescape/markdown/blob/main/docs/rendering.md#r-ren-004);
[R-TEXT-011](https://github.com/nimblescape/markdownnotes-vscode/blob/main/docs/requirements.md#r-text-011)
of Markdown Notes). A key without a place goes on to VS Code; on Windows,
VS Code takes the back and forward buttons of the mouse for its own Go Back
and Go Forward. The places belong to the file of the preview and stay when
VS Code loads the page again. A link to a web address, an e-mail address or a file works as in
the Markdown preview of VS Code. The page preview runs in the Markdown
preview of VS Code with its rules of safety: only the scripts of the
extensions of VS Code run, among them the script of the pages and Paged.js of
this extension; a script in a Markdown file or in a layout does not run.

### R-PRV-005

**The Markdown preview of a paper.** The Markdown preview of a paper document
shows its pages: there is no other view for the pages ([decision
17](#decisions), [decision 20](#decisions)). A notes document keeps the
Markdown preview as VS Code shows it.

The pages take the same inputs as the page of the PDF, from the same code, so
that they depend only on the text, the layout and the installed Markdown
extensions, never on what the preview of VS Code or another extension does
with the text ([decision 77](#decisions), [R-GEN-010](#r-gen-010)): the text
of the renderer of the PDF, with the same markdown-it plugins as the PDF
([R-REN-010](#r-ren-010)), and exactly the style sheets of the page of the
PDF, in the same order.

- The extension gives VS Code a markdown-it plugin, as other extensions do
  (`markdown.markdownItPlugins`). For a paper document, the plugin adds the
  steps of the renderer ([R-REN-002](#r-ren-002) to [R-REN-009](#r-ren-009))
  to the tokens of VS Code, which VS Code also gives its outline. The HTML of
  the preview is a hidden element with the layout, its templates filled with
  the fields, the language and the style sheets of the page of the PDF, and
  then the text of the renderer of the PDF, not the HTML of the markdown-it of
  VS Code. The renderer has the markdown-it plugins of the PDF, those of the
  Markdown extensions of VS Code and of the PlantUML diagrams, and the plugin
  of Markdown Notes, which writes the highlights of the notes
  ([R-PRV-006](#r-prv-006)).
- The script of the pages (`markdown.previewScripts`) finds that element after
  each update of the preview, waits until the scripts of other extensions
  have drawn their content, for example the diagrams of Mermaid and the
  PlantUML diagrams, and lets Paged.js make the pages from a copy of the
  blocks of the text. The copy gets the PlantUML diagrams, which their script
  draws into shadow roots, as elements of their own
  ([R-REN-015](#r-ren-015)).
- Elements that the markdown-it plugin of another extension puts around the
  whole HTML of the preview, for example the elements of "Markdown Preview
  Github Styling", are not on the pages, as they are not in the PDF; so the
  text starts at the margins of the layout.
- The pages stand before the content of the preview, which stays in the page
  but hidden, so that the scripts of other extensions keep their elements and
  VS Code finds the lines on the pages: each block with a line gets the class
  of the lines of VS Code (`code-line`). After the new pages show, the script
  lets VS Code read the lines of the pages again.
- While a paper document shows, only the style sheets of the page of the PDF
  apply to the pages. The style sheets of the Markdown preview of VS Code, of
  the setting `markdown.styles`, of the theme and of other extensions are
  off; the pages have those of other extensions as the PDF has them. The
  style sheets of this extension and of Markdown Notes stay on: those of
  Markdown Notes paint the highlights of the notes, which the PDF does not
  have. So the text has the fonts and sizes of the layout, and the pages are
  white paper also in a dark theme. The colors of the theme that the scripts
  of other extensions read for their drawings, such as the diagrams of
  Mermaid, get the values of the light theme "Light Modern" of VS Code, so a
  diagram has the colors of white paper. A button that a script of the
  preview puts into the content, such as the one of VS Code that copies a
  code block, does not show on the pages.
- The front matter of a paper document does not show on the pages: its
  fields go into the templates of the layout. This holds also when the
  markdown-it plugin of another extension shows the front matter in its own
  way, for example as a table with keys and values: markdown-it reads the
  text of a paper document with a blank line for each line of its front
  matter, as the renderer of the PDF does, so no rule of a plugin finds the
  front matter, and each line keeps its number. (VS Code shows the front
  matter of a notes document as a table, as set in
  `markdown.preview.frontMatter`.)
- The pages have the zoom of the menu "Zoom" ([R-PRV-007](#r-prv-007)); by
  default a page is as wide as the window of the preview.
- The extension keeps each layout that it read, and reads it again after a
  change of one of its files; then it lets the Markdown preview render again.
  While the extension reads a layout for the first time, the preview shows a
  note "Making the pages…" and then the pages.
- Limit: Paged.js 0.4.3 stops at a single paragraph that is longer than about
  two pages ("Layout repeated"); the pages then end before that paragraph. A
  paragraph of a paper is much shorter, so the extension does not split it.

### R-PRV-006

**The functions of plugins on the pages.** Every function that a Markdown
plugin gives the Markdown preview works on the pages as well
([decision 20](#decisions)). For Markdown Notes: the highlights of the notes,
a click on a highlight that selects its note, opens the side view and scrolls
it to the note (decision 86 of Markdown Notes), a click on a thread of its side
view that scrolls the pages to the highlight of its note and shows it
selected, and "Add Note" above a selected passage.

- The pages are copies of the blocks of the text, with their attributes,
  among them `data-line`; a script that listens on the document, not on one
  element, works on them.
- A script that draws into elements of the preview after each update, such as
  the script of Mermaid, does not find the copies on the pages, so it does not
  remove or draw them again: the copy of an element `.mermaid` gets the class
  `nimblescape-paper-mermaid`, and each ID of a drawing (`svg[id]`) gets the
  prefix `nimblescape-paper-`, also in the style sheet of the drawing. The
  script of the pages makes the pages after such a drawing is done; when a
  drawing is still missing after 5 seconds, it makes the pages and tries once
  more after the next pause.
- After each new set of pages, the script of the pages sends the event
  `nimblescape-paper-rendered` to `window`, with the number of the pages, so
  that another script can mark the pages again. The pages stand at their
  place before the event ([R-PRV-002](#r-prv-002)), so a script that scrolls
  to a place on the pages after the event, such as the one of Markdown
  Notes, has the last word.
- Pages that show again without a new layout ([R-PRV-002](#r-prv-002)) keep
  the attributes of a state of before (`data-selected`, `data-reveal`,
  `data-deselect`, `data-hidden`). A script that reads these attributes
  takes them from the content of VS Code, as the script of Markdown Notes
  does.
- The zoom of the pages ([R-PRV-007](#r-prv-007)) is the CSS transform
  `scale` of the element `.pagedjs_pages` of Paged.js, smaller or larger than
  the paper, and `.nimblescape-paper-pages` around it has the size of the
  scaled pages and the factor in its attribute `data-zoom`. The rectangles of
  text and elements in the pages (`getBoundingClientRect`,
  `getClientRects`) are in the coordinates of the window, with the zoom, so a
  script that places an element outside the pages at a text on the pages
  needs no factor. After each change of the zoom, the script of the pages
  sends the event `nimblescape-paper-zoomed` to `window`, with the new
  factor, so that such a script places its elements again; Markdown Notes
  does so for the frame of the selected note and for "Add Note".
- The text on the pages has soft hyphens (U+00AD) where the layout
  hyphenates words ([R-REN-007](#r-ren-007)); a script that compares a
  selected passage with the Markdown text leaves them out. The text of a page
  is in `.pagedjs_page_content`; a highlight is drawn only inside it.
- Markdown Notes adapts its preview script to the pages where it needs to
  ([R-GEN-003](#r-gen-003)).

### R-PRV-007

**The zoom of the pages.** The menu "Zoom" in the title of the Markdown
preview of a paper document sets the zoom of the pages; nothing of the zoom
stands on the pages ([decision 82](#decisions)):

- "Page Width" makes a page as wide as the window of the preview, with a
  small space at each side, also larger than the paper. It is the zoom of a
  new preview, and Ctrl+0 (on macOS Cmd+0) chooses it.
- "Single Page" shows a whole page in the window of the preview, with the
  space above and below it, and scrolls to the page in the middle of the
  window, so that it starts at the top of the window.
- "Zoom In" and "Zoom Out" go to the next larger or smaller factor of 25 %
  to 500 %, and keep the place in the middle of the window; Ctrl and + or −
  (on macOS Cmd) do the same while the preview has the focus, and VS Code
  then does not zoom its whole window. "Actual Size (100 %)" shows the pages
  in the size of the paper.
- The wheel with Ctrl (on macOS Cmd), and the pinch on a touchpad, zoom in
  small steps, and the place under the pointer stays under it. When the
  pages are wider than the window, the window scrolls to the side.
- The zoom scales the pages as a picture ([decision 83](#decisions)): the
  text keeps the lines and the page breaks that Paged.js made at the size of
  the paper, the same as in the PDF, at every zoom, and the pages are not
  made again for a zoom.
- After each change of the zoom with the menu, the keys or the wheel, a
  label at the top of the preview shows the factor for about one second,
  with "Page Width" or "Single Page" in these modes. The pointer goes
  through the label to the pages.
- The menu is a button in the title of the preview of a paper document,
  beside the buttons of the three views and "Export PDF", and its commands
  are in the Command Palette while such a preview is active. The Markdown
  Editor of a paper has no pages and no menu "Zoom", and a notes document
  has none either.
- An extension cannot send a message to the page of the Markdown preview of
  VS Code. So a click in the menu asks for the zoom with the next rendering
  of the file: for 3 seconds, the hidden element of the paper has the
  attribute `data-zoom-request` with the number and the action of the
  request, and VS Code loads the page of the preview again, which shows the
  pages of before at once ([R-PRV-002](#r-prv-002)). Each preview does a
  request once; a preview that opens later does not do it.
- "Page Width" and "Single Page" fit the pages again after each change of
  the size of the preview, for example when it opens in Zen mode of VS Code.
  The preview fills the whole window in Zen mode when the setting
  `zenMode.centerLayout` of VS Code is off; VS Code centers the editor in
  Zen mode by default.
- The zoom stays while the preview is open, also when VS Code loads the page
  of the preview again ([R-PRV-002](#r-prv-002)), and it applies to every
  paper document in that preview. A new preview starts with "Page Width".

## New files

### R-NEW-001

**New document.** "New Document" (in the Command Palette and in the context
menu of a folder in the Explorer) and `mp new document <file>
--layout <name>` write a Markdown file with the front matter of the layout:
the comment line of [R-DOC-001](#r-doc-001), the field `layout`, and each field
with its description as a YAML comment, and the text of the empty paper
document of the layout ([R-LAY-009](#r-lay-009)), with the files that it links
to beside the new document. The values come from options or questions, else
from the empty paper document.

### R-NEW-002

**New layout.** "New Layout" (in the Command Palette and in the context menu
of a folder in the Explorer) and `mp new layout <folder>` copy a
layout, the built-in layout `plain` by default, into a new folder, with the
name and the language of the new layout in `layout.json`.

### R-NEW-003

**New project.** "New Project", `mp new project <folder>` and
`npx -y @nimblescape/markdownpaper create` write the folders of a new paper,
as a scaffold of Vite does ([decision 4](#decisions)):

| Folder or file | Content |
| --- | --- |
| `AGENTS.md` | The instructions for AI agents: the folders, the commands of the rules, of the checks and of the PDF, and the work of `inbox/`. |
| `layouts/<name>/` | The copy of a layout of the workspace or a built-in layout, without its preview PDF; for a layout on GitHub, its clone in `.markdownpaper/repos/<repository>/` instead, which Git ignores. |
| `paper/paper.md` | The document from the empty paper document of the layout ([R-NEW-001](#r-new-001), [R-LAY-009](#r-lay-009)). |
| `images/`, `code/`, … | The files that the empty paper document links to, at the same paths as in the layout folder. |
| `inbox/` | The drop folder for sources that no program can load on its own. |
| `bib/` | The files of the sources, each named after its citation. |
| `images/` | The figures. |

- `inbox/` and `bib/` ([decision 14](#decisions)): a person puts a source into
  `inbox/`, for example a PDF file. An AI agent reads it, finds its authors,
  year and title, and moves it to `bib/` with the ID of its citation as its
  name, for example `bib/hong2024.pdf`. With the citations
  ([R-CITE-001](#r-cite-001)), the agent also adds the metadata of the source
  to the database of the document.
- `create` asks for the name of the folder, the layout (from the list of
  [R-NEW-004](#r-new-004)), the language, the title and the author when its
  options do not give them and a person runs it in a terminal; `--yes` asks
  nothing, for AI agents. `create` needs a layout: without a terminal, or
  with `--yes`, `--layout` must name it ([decision 51](#decisions)).
- With a layout on GitHub, `mp create` and "New Project" write no copy into
  `layouts/`: `mp create` clones the layout into `.markdownpaper/repos/` of
  the project, "New Project" runs `mp get` for the clone
  ([R-NEW-004](#r-new-004)), and the document names its reference
  ([R-CLI-004](#r-cli-004)). When the project cannot be written, the new
  clone goes again.
- No command writes a file over an existing file; then it writes nothing and
  names the files.
- A project can hold more than one document in `paper/`, for example
  `paper/paper.md` for the thesis and `paper/concept.md` for its concept
  paper, which share `bib/`. A project can have more folders than
  the scaffold writes, for example `instructions/` for the documents of the
  school, `research/` for working notes and `archive/`.

### R-NEW-004

**The list of the layouts.** A new project chooses its layout from a list of
all layouts that Markdown Paper can find ([decision 41](#decisions)):

- The list holds the folders of `layouts/` of the current folder (in VS Code,
  of the workspace), the built-in layouts, and the layouts on GitHub: each
  layout folder ([R-LAY-007](#r-lay-007)) of the repositories with the topic
  of [decision 29](#decisions), in the order of the stars of the repositories.
  Archived repositories stay out.
- `mp create` without `--layout` shows the list in a terminal, as
  `npm create vite` does: the arrow keys move, Enter chooses, Esc or Ctrl+C
  stops without writing a file. The chosen entry shows the address of its
  preview PDF ([R-LAY-009](#r-lay-009)) below the list.
- "New Project" in VS Code shows the same list in a Quick Pick: first the
  layouts of the workspace and the built-in layouts, then the layouts on
  GitHub when GitHub answers. The button of a layout on GitHub opens its
  preview PDF.
- `--layout <owner>/<repository>/<folder>@<rev>` names a layout on GitHub
  without the list ([R-LAY-007](#r-lay-007)); the rev is a branch, a tag or a
  commit, and the default branch when it is left out.
- `mp create` clones the chosen layout on GitHub with Git and writes its
  reference with the rev into the field `layout` ([R-CLI-004](#r-cli-004)).
  "New Project" in VS Code writes the same reference, with the empty paper
  document of the layout as the start of the paper, and runs `mp get` in a
  new terminal of VS Code in the project folder, which clones the layout with
  the Git and the access of the author.
- `mp layouts` prints the list, with the name of each layout for `--layout`,
  a layout on GitHub with the default branch as its rev.
- GitHub limits the number of requests without a sign-in. The command uses
  the token of `GITHUB_TOKEN` or `GH_TOKEN`; VS Code uses the GitHub sign-in
  of VS Code when one exists, without asking, so that the private
  repositories of the author count too. When the search fails, the list has
  no layouts of GitHub and says why.

## Command line

### R-CLI-001

**The command `mp`.** The npm package `@nimblescape/markdownpaper` gives the
command `mp` for people and AI agents, with Node.js 22 or later, also through
`npx` without an installation ([decision 4](#decisions),
[decision 51](#decisions)). AI agents and CI call it as `npx -y
@nimblescape/markdownpaper <command>`, which runs the one command of the
package ([decision 53](#decisions)).
Until the release the package is not on npmjs.com, so `npx -y
@nimblescape/markdownpaper` works only after the release; before it, the
command comes from the GitHub repository ([decision 36](#decisions)). npm
cannot install the folder `cli/` of a repository, so a build of the
repository at a commit makes the package file: `npm ci`, `node esbuild.mjs
--production` and `npm pack ./cli`. `npm install --global` installs that
file, and CI calls `npx -y --package <file.tgz> mp <command>`. In VS Code the
extension gives the command (below).

- `build` (the PDF), `check`, `format` ([R-CLI-002](#r-cli-002)), `source`
  ([R-CITE-005](#r-cite-005)), `create`, `get` ([R-CLI-004](#r-cli-004)),
  `new document|layout|project`, `layouts` ([R-NEW-004](#r-new-004)),
  `preview` ([R-LAY-009](#r-lay-009)), `instructions`, and `completion
  bash|zsh|fish`, which prints the Tab completion script of a shell. `pdf`
  and `update` name `build` and `get` and stop.
- `--help` prints the use, `--version` the version and the version of the
  layout format.
- The exit code is 0 for success, 1 for problems of a document, for a file
  that `format --check` would change, for an input of `source` that gave
  no source, or for a clone that `get` leaves as it is because of changes
  that are not committed or commits that are not pushed, and 2 for a wrong
  call or a failure, also of Git.
- The command uses the same renderer, checks and scaffold as the extension.
- The extension ships the command in the terminals of VS Code, as
  nimblescape TypeScript ships `ts` (step 37, [decision 51](#decisions)): the
  package of the extension holds a copy of the files of the npm package in
  its folder `cli/`; a small script `mp` (and `mp.cmd` on Windows) in the
  storage folder of the extension starts `cli/dist/mp.js` with the Node.js of
  the `PATH`; the `PATH` of the terminals of VS Code ends with that folder, so
  that a global installation comes first; and the terminals get the Tab
  completion of the command in bash and zsh. An author who writes in VS Code
  and has Node.js 22 or later installs nothing; outside VS Code, npm installs
  the same command globally. A terminal that was open before the start of
  the extension gets the command after a restart. The command has no second
  name and no setting for one; a shell alias gives it one, for example
  `alias paper=mp`. The package `mp` of
  another author on npmjs.com also has a command `mp`, and npm installs only
  one of the two globally.

### R-CLI-002

**One formatter command.** A paper has one formatter command, although the
notes and the paper are two packages.

- `mp format <file>` is the one formatter of a paper. It calls the
  formatter of Markdown Notes as a library, `formatMarkdown(lines)` of
  `@nimblescape/markdownnotes` ([R-GEN-003](#r-gen-003)), and then the steps of
  the paper: the citations and the reference list ([R-CITE-004](#r-cite-004)),
  the lists of the special sections ([R-REN-004](#r-ren-004)), and the
  numbers of the headings in the links ([R-REN-009](#r-ren-009)).
- `markdownnotes format` stays the formatter of files without a paper.
- In VS Code, the extension registers the steps of the paper as a format step
  of Markdown Notes, so "Format Document" and format on save run all steps in
  one change. The step needs the layout of the file and its citation style,
  which the extension reads when the file opens and when its front matter or
  a file of a layout changes; a format before that leaves out the step of the
  paper once. The steps of the paper run in one order: first the citations
  and the reference list, then the lists, so that a new reference list is in
  the table of contents after one format.
- `mp format` runs the formatter of Markdown Notes first, then the steps of
  the paper. Then it runs the formatter of Markdown Notes and the steps of the
  paper again while the text changes, at most three rounds, as Markdown Notes
  does in VS Code, so that `--check` passes after one format. The steps of the
  paper keep a text that they formatted already as it is. The formatter of
  Markdown Notes writes the code of a listing from its file, by its path
  relative to the folder of the document. A file keeps its line breaks and
  its byte order mark. `mp preview` formats the empty paper document of a
  layout in the same way. `--check` writes nothing and exits with 1 when the
  format would change a file, for a check in CI ([R-GEN-008](#r-gen-008)).
- Until the release of Markdown Notes, the development tools install
  `@nimblescape/markdownnotes` from the GitHub repository
  `nimblescape/markdownnotes-vscode` at a fixed commit
  (`scripts/install-markdownnotes.mjs`): the script builds the repository
  and copies the files of its folder `cli/`, because npm cannot install a
  folder of a Git repository ([decision 36](#decisions)). The bundle of
  `mp` holds the library.
- The step of the lists writes the four lists of
  [R-REN-004](#r-ren-004) from what the renderer reads in the file: the
  numbers of the headings by the rules of the layout, and the labels and
  anchors of the captions. A section without the markers gets them after its
  heading; the rest of the section stays.

### R-CLI-003

**Instructions for AI agents.** `mp instructions [topic]` prints
the rules of a topic as Markdown; without a topic, the list of the topics.
The topics are `document` (writing a document, also its sources and
citations), `layout` (the layout folder, also from a Word template) and
`render` (making the PDF and checking its pages). The
documents in `docs/` are the source of the instructions, and the files and
`layout.json` name the command, so an agent finds it.

### R-CLI-004

**The references of a paper.** The front matter of a paper names each other
repository that the paper uses, and `mp get` gets them
([decision 51](#decisions)):

```yaml
layout: majikmate/markdownpaper-layout-pht/thesis@main
repos:
  server: org/server@v2.1.0
```

- A reference names a repository on GitHub and a rev:
  `<owner>/<repository>@<rev>`. The reference of `layout` also names the
  folder of the layout: `<owner>/<repository>/<folder>@<rev>`. A tag or a
  commit pins the version; a branch takes the head of the branch. The front
  matter always holds the rev after `@`, and no other commit; a paper has no
  lock file. A value of `layout` without a
  slash names a folder of `layouts/` or a built-in layout, as before.
- `get <owner>/<repository>@<rev> [--name <name>]` writes a reference into
  `repos`, or changes the rev of a reference that is there, and clones or
  pulls the repository. The name of a reference is the name of the
  repository, or the name after `--name`. There is no subcommand `add`.
- `get <owner>/<repository>` without `@<rev>` asks in a terminal for the rev
  with a list: the default branch first and marked, so that Enter takes it,
  then the other branches and the tags from the newest release. It writes the
  choice with its `@<rev>` into the front matter, for example
  `server: org/server@main`. Without a terminal, for example in CI or for an
  AI agent, or with `--yes`, it asks nothing and takes the default branch
  ([decision 59](#decisions)).
- `get` without an argument takes each paper of the project, a Markdown file
  whose front matter names a layout; the project is the folder of the Git
  repository of the paper, else the current folder. It clones each repository
  of the references that is missing, at its rev, into
  `.markdownpaper/repos/<name>/`, which a file `.gitignore` in
  `.markdownpaper/` hides from Git, and fetches the head of each reference to
  a branch; a reference to a tag or a commit stays. It changes no reference.
  Two papers that give one name two repositories or two revs are an error,
  because one clone has one rev. A copy of a layout in `layouts/` of the
  project stays as it is ([R-LAY-010](#r-lay-010)); there is no subcommand
  `update`.
- The clone of a reference to a branch has the local branch of the same name,
  which follows the branch on GitHub, so its `.git/HEAD` names the branch
  (`ref: refs/heads/main`). The author adds snippets in the clone and commits
  and pushes them there; `get` takes the new commits of the branch only with a
  fast-forward. The clone of a reference to a tag or a commit has the version
  checked out without a branch (a detached HEAD), so its `.git/HEAD` holds the
  commit; Markdown Notes adds no snippet there (its decision 60). A clone with
  changes of its files that are not committed, or with commits of a local
  branch that are not pushed, stays as it is, with a warning that names the
  work and the next step, and `get` ends with the exit code 1
  ([decision 57](#decisions)).
- A clone is a full Git repository with its `.git` folder
  ([decision 55](#decisions)). The Git repository of the paper ignores it, so
  Source Control of VS Code shows only the paper repository in the window of
  the paper. The files of a clone stay editable, also in the window of the
  paper; the extension sets no read-only default for them. "Open Repository in New Window" in the Command Palette opens the
  clone of a reference of the paper of the active editor in a new window of
  VS Code, where Source Control shows its Git repository: the author chooses
  the reference from `repos` and `layout`, or another extension passes its
  name to the command. Ctrl+click (Cmd+click on macOS) on the value of a
  reference in the front matter, in the text editor and in the clean editing
  view of Markdown Notes, opens its clone in the same way
  ([decision 58](#decisions)). Markdown Notes opens the same folder itself with
  Ctrl+click on the name of the reference of a listing. A missing clone offers `mp get` in a terminal of VS Code,
  and "Get Layouts and Repositories" runs it there at any time
  ([R-LAY-010](#r-lay-010)).
- In the clean editing view of Markdown Notes, the lines of `repos` are
  read-only ([R-DOC-005](#r-doc-005), [decision 72](#decisions)): a change
  there goes back, with a message in the status bar. The commands, such as
  `mp get`, and the text editor with the markup still write the references,
  and the view shows a change of `mp get`.
- `get <owner>/<repository>@<rev>` with more than one paper in the project
  needs the paper: `get <owner>/<repository>@<rev> <file.md>`.
- `get -u` also moves each reference to a tag to the newest tag of its
  repository and writes it into the front matter; a reference to a commit
  stays.
- `get` runs Git with the access of the author, also for private
  repositories; a token in `GITHUB_TOKEN` or `GH_TOKEN` goes to Git as the
  header of its requests to github.com, for CI. In a GitHub Codespace, this
  is the token of the Codespace, which reads only the repository of the
  Codespace unless `customizations.codespaces.repositories` of
  `.devcontainer/devcontainer.json` names the private repositories of `repos`
  (the guide shows it). Without a terminal, Git asks for no password. The paper repository holds no copy of the other
  repositories. The command connects to GitHub only when the author or CI runs
  it, and the extension connects to no other address for it.
- `get` asks GitHub without a sign-in whether each repository of `repos` is
  public, with one request to `https://api.github.com/repos/<owner>/<repository>`,
  and writes the answer into the Git configuration of its clone as
  `markdownpaper.public`: `true`, or `false` when GitHub answers 404. Without
  an answer, for example without a network, the clone keeps its value. The
  renderer reads it for the link of a listing ([R-PDF-005](#r-pdf-005),
  [decision 54](#decisions)); the front matter has no key for it.
- `build` makes the PDF, in place of `pdf`. CI runs `get` before `build`, so
  the PDF shows what the references state: the head of a branch at the time of
  the build, or the pinned tag or commit. CI gets every repository that the
  paper names, not only the layout, because the formatter writes the code of
  the listings at each format; for a private repository, CI needs a token with
  read access to it.
- The renderer reads the layout of a reference from its clone: the first
  `.markdownpaper/repos/<name>/` in the folder of the paper or above it. A
  missing clone is an error of the check, and the pages get the layout
  `plain`; a missing clone of `repos` is a warning. An author who changes a
  layout copies it into `layouts/<name>/`.
- `create` needs a layout: `--layout <owner>/<repository>/<folder>@<rev>`, or
  the choice from the list of [R-NEW-004](#r-new-004) in a terminal; without a
  terminal, for example in CI or for an AI agent, `--layout` is required. It
  clones the layout, writes its reference into `layout`, and copies the empty
  paper document of the layout as the start of the paper
  ([R-LAY-009](#r-lay-009)).
- A listing of Markdown Notes names a reference of `repos` and a path, for
  example `<!-- listing: server:src/api.ts#read -->` (step 68 of Markdown
  Notes). The code block holds the code, so GitHub, the check of a pull
  request and the PDF need only the paper repository. Markdown Notes finds the
  clone itself, also on the command line: the first
  `.markdownpaper/repos/<name>/.git` in the folder of the paper or above it,
  with the commit of its `HEAD`: in `.git/HEAD`, or in the local branch that
  `.git/HEAD` names. The link of the caption goes to the file
  at the commit of the clone when the formatter wrote the code, for example
  `https://github.com/org/server/blob/<commit>/src/api.ts#L12-L30`; a reader
  without access to a private repository gets an error page of GitHub. The
  PDF has the link of a listing from a public repository on its cite, and
  none for a private one ([R-PDF-005](#r-pdf-005)).

## Citations

The citations and the sources go into Markdown Paper
([decision 11](#decisions)). Their form was decided in the work on Markdown
Notes and is kept. The parts that Markdown Notes shows or formats use its
interface ([R-GEN-003](#r-gen-003)).

### R-CITE-001

**The database of the sources.** A document holds the metadata of its sources,
cited or not, in one HTML comment at the end of the file, its database:

```markdown
<!-- nimblescape-sources
{"id":"hong2024","type":"paper-conference","author":[{"family":"Hong","given":"Sirui"}],"issued":{"date-parts":[[2024]]},"title":"MetaGPT"}
-->
```

- Each line is the metadata of one source in CSL JSON on one line, the data
  format of Zotero, Mendeley and Pandoc. Each source has an `id`, for example
  `hong2024`, which its citations and its file in `bib/` name
  ([R-NEW-003](#r-new-003)).
- No line holds `-->`: a `>` in a text is written as `>`.
- An AI agent searches and collects the sources and adds each one there, also
  with the browser of the author in the databases that the author can read,
  such as databases with a paywall; it puts the files of the sources into
  `inbox/`. It takes the metadata of a source with a DOI from doi.org as CSL
  JSON, else from the source itself, for example a PDF in `inbox/`, or from
  the record of the source in the database where it found it
  ([decision 33](#decisions)), with the command `mp source`
  ([R-CITE-005](#r-cite-005)).
  An agent must not write metadata from memory: each field comes from doi.org
  or from the source, and a field that it cannot take from there stays out.
  The ID of the downloaded metadata is replaced by the ID of the next item.
  A web page that can change gets the day of the access (`accessed`).
- The ID of a source is in small letters, without spaces and accents, with
  "ae", "oe" and "ue" for the German umlauts and "ss" for "ß"; the letters of
  other scripts, such as Japanese, stay ([decision 22](#decisions)):
  - a source by persons: the family name of the first author and the year,
    for example `hong2024`; a second work of the same author and year gets
    `a`, `b` (`hong2024a`);
  - an organization: its full name as cited and the year, for example
    `worldeconomicforum2025`;
  - a law or a regulation: its Fundstelle (the place of its publication) with
    hyphens, for example `bgbl-ii-262-2015`, `eu-2024-1689`;
  - a source without a date: no year, for example
    `wirtschaftskammeroesterreich`;
  - a second file of one source: the ID, a hyphen and an addition, for
    example `bib/bgbl-242-1962-fassung-2027-08-01.pdf`.
- The checks report a line that is no JSON object, a source without a valid
  `id`, a second source with the same `id`, and a comment without its end.
- The clean editing view of Markdown Notes leaves the database out (a hidden
  block of [R-GEN-003](#r-gen-003)), wherever it stands, when its comment
  has its end; a comment without its end stays in the view, so that its
  check shows. An edit that the view writes anew moves the database to the
  end of the file.

### R-CITE-002

**Citations.** A citation is a Markdown link to the entry of its source in the
reference list, and the title of the link holds the data of the citation,
because the text of a citation depends on the style and can change:

```markdown
Agents change the work of teams ([Hong et al., 2024, S. 3](#hong2024 "page 3")).
[Hong et al. (2024)](#hong2024 "narrative") describe three ways
([Hong et al., 2024](#hong2024); [Shao, 2025](#shao2025)).
```

- The title holds CSL terms, which do not depend on the style: `narrative`
  for a citation in the sentence, and the place in the source, such as
  `page 3`, `page 13-14`, `chapter 2`. A citation without a title is in
  parentheses, without a place. The parentheses stand outside the link.
- The formatter writes the text of each link from the metadata, the title and
  the style; it reads nothing from the old text. A link in code, in an HTML
  comment or in a fenced code block is no citation.
- The checks warn of a title with words that are no CSL term or value, such
  as `"S. 3"`, and the formatter keeps the text of such a link.
- Two citations in one pair of parentheses stand apart with `; `. A comma
  `, ` joins a work of the same authors to the citation before it in the same
  form, as APA writes "(Levitt, 1972, 1976)" in parentheses and
  "Levitt (1972, 1976)" in the sentence: the formatter writes only the year
  and the place of the joined citation. In parentheses, the parentheses stand
  outside the links, `([Levitt, 1972](#levitt1972), [1976](#levitt1976))`. In
  the sentence, each link has the title `narrative`; the first link holds the
  names and the opening parenthesis, the last link the closing parenthesis,
  `[Levitt (1972](#levitt1972 "narrative"), [1976)](#levitt1976 "narrative")`.
  After a citation of other authors or in the other form, a citation keeps its
  names ([decision 47](#decisions), [decision 80](#decisions)).
- `(RESEARCH)` asks an AI agent to research the evidence for an argument
  ([decision 43](#decisions)). The author selects the argument in the text
  editor and types `/research`, which works only with selected text of a
  paper document. The selection gets the hidden start marker
  `<wbr><!--[research-->` before it, and `(RESEARCH)` at its end, before a
  punctuation mark (`.`, `,`, `;`, `:`, `!`, `?`) at the end of the
  selection, where the citation goes. A selection over more than one
  paragraph, or with a mark of `/research` in it, gets a message and no
  marks:

  ```markdown
  <wbr><!--[research-->Feedback changes learning more than praise does (RESEARCH).
  ```

  The argument is the text from the start marker to `(RESEARCH)`; a
  `(RESEARCH)` without a start marker asks for the sentence before it. The
  agent finds sources that support the argument, adds them to the database
  with `mp source` ([R-CITE-005](#r-cite-005)), removes the start
  marker, and replaces `(RESEARCH)` with the citations. When no source
  supports the argument, the agent keeps both marks and says so. The checks
  warn of each `(RESEARCH)` outside code and of a start marker without a
  `(RESEARCH)` after it in its paragraph. The pages and the PDF show
  `(RESEARCH)` and leave the start marker out.
- The slash commands of the sources ([decision 15](#decisions),
  [decision 42](#decisions)): `/cite` inserts a citation of a source of the
  database, and with Zotero also of an item of Zotero
  ([R-CITE-006](#r-cite-006)). It works only in a paper document. It shows a
  list of the sources, with a search by author, title and year, and inserts
  the chosen source at its place as a citation in parentheses, with the text
  of the citation style of the layout:
  `([Hong et al., 2024](#hong2024))`, with a space before it after a word.
  `/citenarrative` inserts the chosen source in the same way as a citation in
  the sentence, `[Hong et al. (2024)](#hong2024 "narrative")`. A title such as
  `"page 3"` makes it another citation. Right after a citation in the same
  form, the new citation joins it ([decision 80](#decisions)): a work of the
  same authors after a comma with only its year, in parentheses before the
  closing parenthesis, and another source in parentheses after `; `; in the
  sentence, a source of other authors stands alone. The format writes the
  text of the citation before it anew at the next save. Both slash commands
  work the same in the Text Editor and in the Markdown Editor. There is no slash command that only adds a
  source: the database gets its sources from Zotero through `/cite`, or from
  an AI agent through `mp source` ([R-CITE-005](#r-cite-005)).
  Markdown Paper registers `/cite`, `/citenarrative` and `/research` as slash
  commands of Markdown Notes ([R-GEN-003](#r-gen-003)).

### R-CITE-003

**The citation style.** The layout names the citation style with
`citationStyle`, and only the layout: a document does not repeat the style,
not in its front matter and not in the DOCTYPE comment of Markdown Notes.

- A style is a file of the Citation Style Language (CSL), the format of
  Zotero and of more than 10,000 styles of
  <https://github.com/citation-style-language/styles>. citeproc-js applies it
  to the metadata of the sources and writes the text of the citations and of
  the entries as Markdown ([decision 30](#decisions)).
- `citationStyle` names a built-in style or a `.csl` file of the layout
  folder, for example `"citationStyle": "pht-apa7.csl"`. The built-in style
  `apa7` is "APA Style 7th edition" of the CSL styles (`csl/apa.csl`). A
  layout without the field gets `apa7`; a style that does not exist or is no
  CSL style gets `apa7` and a warning ([decision 31](#decisions)).
- The language of the layout chooses the CSL locale, the words of the style
  such as `S.`, `Hrsg.` and the names of the months: the bundle has `de-AT`
  (with "Jänner"), `de-DE`, `en-US` and `en-GB`. Another tag takes the locale
  of its first part (`de-CH` takes `de-DE`), else `en-US`.
- The style of the PHT is `pht-apa7.csl` in the PHT layouts of the repository
  `majikmate/markdownpaper-layout-pht`: a copy of `apa.csl` with
  the rules of the guide of the PHT, "Zitationsrichtlinien für
  Abschlussarbeiten an der PHT, Zitation nach APA 7", version 2.0: `o. D.`,
  the places with their short German labels such as `S. 13 – 14`, `Kap. 2`,
  `Abb. 1`, the day before the month (`2018, 1. Oktober`) and
  `Abgerufen am … von …` whenever a source has the day of the access
  ([decision 32](#decisions)). A no-break space stands in `o. D.`, after a
  short label such as `S.`, `Art.` or `§`, and on both sides of the dash
  between two pages, so that a line does not break there.
- The PHT style writes a law (`legislation`) or an ordinance (`regulation`)
  in the form of the guide of the PHT:
  `Lehrplan der Volksschule. BGBl. Nr. 134/1963 in der Fassung BGBl. II Nr. 303/2012 vom 13. September 2012.`
  The fields are the ones that Zotero writes for a statute: `title`;
  `container-title` and `number`, the gazette and the number of the first
  publication as the gazette writes them (`BGBl.` and `Nr. 134/1963`);
  `references`, the version that the text cites (`BGBl. II Nr. 303/2012`),
  left out for the first version; and `issued`, the day of that version, or
  of the law without a version. Without its day, only the year, `issued`
  leaves out "vom …", because the number holds the year. A citation names the
  title and the year of `issued`: `(Lehrplan der Volksschule, 2012)`.
- The text that the style writes is Markdown: italic parts between `*`, and
  the characters of Markdown in the metadata, such as `*`, `_` and `[`, with a
  backslash. A DOI and an address stay plain text, which GitHub and the pages
  show as links.
- In a citation in the sentence, the last two names are joined by the word
  "and" of the language, as APA writes it: `Festman und Schwieter (2019)`,
  but `(Festman & Schwieter, 2019)` in parentheses. A source whose style
  writes no names in a citation, such as a law, has its title in the place of
  the names: `Schulorganisationsgesetz (1962, § 65)`. Italic parts that only a
  comma separates become one italic part: `*Behavioral Science, 9*`.

### R-CITE-004

**The reference list.** The formatter writes the entries of the cited sources
under the heading of the reference list, the section `BIB` of
[R-REN-004](#r-ren-004); an AI agent does not write the entries:

- Each entry is one paragraph that starts with the anchor of its source:
  `<a id="hong2024"></a>Hong, S., … (2024). *MetaGPT* …`, in the order of the
  style, one for each cited source. An entry of a source that the text no
  longer cites goes.
- A document with citations and without the section gets the section before
  the appendix part, else before the database, as a chapter (`#`) with the
  first heading of `BIB` in the language of the layout, for example
  `# Literaturverzeichnis` ([R-REN-004](#r-ren-004)).
- The formatter changes only text whose edges the markup marks: the text of a
  link to a source and a paragraph that starts with the anchor of a source.
  Other paragraphs of the reference list stay, after the entries, for example
  a note on the day of the access of all links. A hint at the start of the
  reference list, an alert of GitHub such as the hint of a template
  ([R-REN-014](#r-ren-014)), stays before the entries. In a reference list with a sub-heading or with
  a note of Markdown Notes, the formatter writes each entry without a note
  anew in its place and adds, moves or removes none.
- The checks warn of a paragraph of the reference list that is no entry of a
  source of the database, other than a hint and an HTML comment, and of a cited source without an entry before the
  format writes it.

### R-CITE-005

**The metadata of new sources.** `mp source <file.md> <input>...`
adds sources to the database of a document, with the metadata from the place
that publishes it, in the ways that Zotero fills the metadata of a source, so
that no AI agent writes metadata from memory ([decision 35](#decisions)). An
input is an identifier or a file:

| Input | Example | Where the metadata comes from |
| --- | --- | --- |
| DOI | `10.3390/bs9040039` | doi.org as CSL JSON; doi.org asks the registry of the DOI: Crossref, DataCite, mEDRA or JaLC |
| ISBN | `978-3-8252-4753-9` | the catalog of the German National Library (DNB), else the union catalog K10plus, else Open Library |
| PubMed ID | `37189997`, `pmid:37189997` | PubMed of the NCBI; a record with a DOI: doi.org, with the PubMed ID added |
| arXiv ID | `2308.00352`, `arXiv:2308.00352` | doi.org with the DOI that arXiv gives each paper, `10.48550/arXiv.2308.00352`; the command names the DOI of a published version that arXiv knows |
| Web address | `https://…` | the page: its tags `citation_*` of Google Scholar, else Dublin Core, else JSON-LD of schema.org, else its title, author and date as a web page with the day of the access; a page whose tags have a DOI: doi.org |
| RIS, BibTeX or CSL JSON file | `inbox/export.ris`, `.bib`, `.json` | the file, the export of a database or of a reference manager, with all its sources; a source with a DOI: doi.org |
| HTML file | `inbox/page.html` | a page that the agent saved, read as a web address |
| PDF file | `inbox/paper.pdf` | the DOI in the metadata of the PDF, then doi.org |

- An address of doi.org, of arxiv.org or of PubMed counts as its identifier.
- A PDF without a DOI in its metadata adds nothing: the command lists the
  DOIs and arXiv IDs that the file holds elsewhere, because they can be the
  references of the paper, and the agent gives the one of the title page.
- The command keeps only the fields of CSL JSON that describe a source,
  turns the types of Crossref and of MARC records into CSL types, joins a
  title and its subtitle with ": ", leaves out a first edition, the address
  of a source with a DOI and the day of a lookup.
- A record of a catalog is wrong when its year comes before the first year of
  ISBNs of its form: 1970, the year of the standard of the ISBN; 1966 for the
  group 0, whose ISBNs continue the Standard Book Numbers; 2007 for the prefix
  979. The command then asks the next catalog, and adds nothing when no
  catalog has a right record; the agent writes the line from the source
  itself. A source that only Open Library knows gets a note: the agent
  compares its title, authors and year with the source itself.
- `--title <words>` names words of the title of the one source of a call,
  which the agent takes from the source itself, such as the title page of a
  PDF. When the title of the record lacks one of the words, the command adds
  nothing and names the record; case, accents and punctuation do not count
  ([decision 48](#decisions)).
- Each new source gets its ID by [decision 22](#decisions); `--id <id>` gives
  the ID of the one new source of a call, for example of a law. A source
  whose DOI, ISBN, or title and year the database has already is not added
  again. The command makes the database at the end of the file when the file
  has none ([R-CITE-001](#r-cite-001)).
- For each input, the command prints the ID, where the metadata came from,
  and the fields that a source of its type needs and did not get, for
  example `publisher` of a book; the agent takes such a field from the source
  itself, or leaves it out.
- `--offline` asks no service and keeps the metadata of the files.
  `--dry-run` prints the new lines and writes nothing. `--search <words>`
  lists up to ten works of Crossref whose title matches, with their DOIs,
  and adds nothing; the agent then adds the right one by its DOI.
- The exit code is 0 when each input gave a source, 1 when an input gave
  none, and 2 for a wrong call.
- The command connects to these hosts, which the cloud environment of an AI
  agent must allow: `doi.org`, `api.crossref.org`, `data.crosscite.org`,
  `data.medra.org`, `japanlinkcenter.org`, `services.dnb.de`,
  `sru.k10plus.de`, `openlibrary.org`, `api.ncbi.nlm.nih.gov`,
  `export.arxiv.org`, and the host of a web address that the call names. Each
  request names the command and its repository in the header `User-Agent`,
  and goes through the proxy of the environment variables `HTTPS_PROXY` and
  `NO_PROXY` when they name one.
- A source that a service gives without an author or another field that its
  type needs keeps the gap: the command does not guess a field, for example
  from a person whom a library record names without the role of an author.
- The command stays the way of AI agents to add sources; the author adds
  sources from Zotero with `/cite` ([R-CITE-006](#r-cite-006)).

### R-CITE-006

**Sources from Zotero in `/cite`.** In VS Code, `/cite` reads the library of
the Zotero of the author, so that the author cites the sources of Zotero and
writes no metadata ([decision 42](#decisions)).

- `/cite` shows one list of the sources of the database of the document and,
  when Zotero is set up, of the items of Zotero; a source that
  both have shows once. A search box filters the list by author, title and
  year. Without words, the list shows the 25 items of Zotero that changed
  last; after a pause in typing, it shows the items whose title, creators or
  year match the words (the search `titleCreatorYear` of the web API).
- An item finds its line in the database by these rules, in this order: the
  line whose field `zotero` names the item, then the line with the same DOI,
  then the line with the same ISBN (as ISBN-13). Else the item becomes a new
  line. The same title and year do not count, because two works can share
  them.
- A chosen item of Zotero is merged into the database as well as the data
  allows: a field that the line of the database does not have is added; a
  field with another value in Zotero is updated from Zotero only after the
  author confirms the change; nothing is removed from the line; the ID of the
  line never changes, so no citation breaks. An item that the database does
  not have becomes a new line with an ID by [decision 22](#decisions).
- The line of a merged item keeps its library and its item key of Zotero in
  the CSL field `zotero`, for example `"zotero":"users/1234567/ABCD1234"`, or
  `groups/<id>/<key>` for a group library, because an item key is unique only
  in one library. A line gets the field only when it has none. The next merge
  finds the line by this field first. The formatter and the citation style
  ignore it.
- The list of `/cite` shows the items of the personal library of the API key
  and of the group libraries of the setting `zoteroGroups`
  ([R-SET-001](#r-set-001), [decision 50](#decisions)), the personal library
  first; an item of a group library names its group. An item with the DOI or
  the ISBN of an item before it in the list does not show. A group that the
  key may not read shows its message in the list, with the items of the other
  libraries. "Update Sources from Zotero" reads these libraries, and a line
  with the key of another group library from that group.
- The command "Update Sources from Zotero" (in the Command Palette of a paper
  document) merges every line of the database of the open file that matches
  an item of Zotero, by the same rules, and asks once for the changed values
  of all lines before it writes them. It reads the whole personal library and
  the whole group libraries of the setting, 100 items with each request; a
  group that gives no answer is named in a warning.
- The PDF attachment of a chosen item goes to `bib/<ID>.pdf`
  ([R-NEW-003](#r-new-003)) without a question, when the file does not exist:
  the folder `bib/` nearest above the document, else `bib/` beside the nearest
  folder `layouts/`, else in the folder of the workspace. Only a stored file
  counts, not a link to a file on a computer. The author keeps a PDF with a
  paywall out of a public repository, for example with a private repository.
  The web API gives the file only when Zotero syncs the files to the storage
  of zotero.org.
- The extension reads Zotero through the Zotero web API
  (`https://api.zotero.org`), with an API key that the author makes on
  zotero.org and gives to the extension once; the extension keeps the key in
  the secret storage of VS Code: "Connect Zotero" asks for the key, reads the
  user of the key, and keeps both; an empty key removes the connection. The
  key goes only in the header `Authorization` of the requests to
  `api.zotero.org`. The web API reads the library that Zotero
  syncs, also when Zotero does not run and in VS Code on another computer,
  for example over SSH or in Codespaces, and gives the items as CSL JSON
  (`format=csljson`). The extension does not use the local API of Zotero 7:
  the Zotero program on the computer of the author manages the library and
  syncs it with zotero.org.
- AI agents and the command `mp` do not use Zotero; agents add
  sources with `mp source` ([R-CITE-005](#r-cite-005)).

## Editor

### R-EDIT-001

**The plugin of the editor of nimblescape Markdown.** Markdown
Paper adds its parts to the editor of rendered Markdown of nimblescape
Markdown, for example in the editor of a whole file of Markdown Notes
([R-GEN-003](#r-gen-003)). The bundle `dist/editorPlugins.js` holds the
plugin `paper`. The package.json names it in
`contributes["nimblescape.markdown.extensions"].editorScripts`, and the page
of the editor loads it before the editor starts (the plugins of other
extensions of the specification of nimblescape Markdown,
[R-PLUGIN-002](https://github.com/nimblescape/markdown/blob/main/docs/plugins.md#r-plugin-002)
and
[R-VSC-008](https://github.com/nimblescape/markdown/blob/main/docs/platforms.md#r-vsc-008)).
The bundle uses the modules of the page and holds only the code of this
extension. Before the release of nimblescape Markdown,
`scripts/install-markdown.mjs` installs its packages for the build from a
fixed commit of its repository, as Markdown Notes does, with the versions of
the libraries of the lock file of that commit. The repository of
nimblescape Markdown is public, so CI reads it without a token
([decision 61](#decisions)).

- The plugin `paper` has the same functions in the editor and in the clean
  editing view of Markdown Notes, which shows the Markdown text through the
  interface of Markdown Notes ([R-GEN-003](#r-gen-003);
  [R-TEXT-009](https://github.com/nimblescape/markdownnotes-vscode/blob/main/docs/requirements.md#r-text-009) of Markdown Notes). Each new feature
  of the paper in one of the two gets its solution in the other in the same
  step ([decision 66](#decisions)). The clean editing view hides the same
  markup as the editor and keeps the same parts read-only
  ([decision 71](#decisions)): the database of the sources, the anchors of
  the entries, the markers of the lists and the start markers of the
  arguments to research do not show there, and an edit of the text of a
  citation, of an entry of the reference list, of a list or of a link to a
  heading goes back. A tag that the view hides comes only from the slash
  commands, such as `/cite` and `/research`, and the format step: a tag
  that the user types or pastes there goes back
  ([decision 73](#decisions)).
- The database of the sources ([R-CITE-001](#r-cite-001)) and the markers
  of the lists of the special sections ([R-REN-004](#r-ren-004)) are hidden
  blocks. The anchor at the start of an entry of the reference list and the
  start marker of an argument to research ([R-CITE-002](#r-cite-002)) are
  hidden in the line. Each keeps its text byte for byte.
- The parts that the format step writes ([R-GEN-008](#r-gen-008)) are
  read-only: the text of a citation, each entry of the reference list, each
  list of a special section, and the text of each link to a heading whose
  number or label the format step writes, such as `[Anhang B](#daten)`
  ([R-REN-009](#r-ren-009), [decision 73](#decisions)). Ctrl+click (Cmd+click on macOS) on a
  citation goes to the entry of its source, and on a link of a list to its
  heading or its caption; Go Back returns to the citation or the link
  ([decision 79](#decisions); the jumps of the editor of nimblescape
  Markdown,
  [R-EDIT-014](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-edit-014)). The user changes these parts through what they
  come from, and the format step writes them again when the file is saved.
- Each entry of the reference list and each list of a special section is
  locked, in the editor and in the clean editing view
  ([decision 84](#decisions); the locked parts of the editor of nimblescape
  Markdown,
  [R-EDIT-011](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-edit-011)):
  no edit of the user deletes it, also not as a whole, for example a
  selection over several entries and the empty lines between them. The
  edit goes back as a whole, and none of the hidden anchors and markers
  goes. A citation in a sentence goes with the sentence.
- Backspace and Delete jump over the hidden anchors and markers in the line.
  A database of the sources that an edit of the user deletes goes back to
  the end of the document.
- The comments of the format of the tools of nimblescape, for example of
  the course module, are hidden in the editor and in the clean editing view
  and stay as they are ([decision 85](#decisions); the comments of the
  format of nimblescape Markdown,
  [R-SRC-004](https://github.com/nimblescape/markdown/blob/main/docs/source.md#r-src-004)).
- In the pages of the editor, the anchors of the entries stay, so that the
  citations go to their entries, and the other markup has no output.
- The part of the plugin in the extension connects through
  `registerEditorPlugin` of Markdown Notes ([R-GEN-003](#r-gen-003)) and the
  channel of the plugin. It gives the form of the front matter of the editor
  the JSON schema of the layout of the document: `layout`, the fields of the
  layout with their descriptions, defaults, values and the required ones, and
  `lang` with the language of the layout as its default, in the order of the
  layout ([R-DOC-005](#r-doc-005)). It sends the schema again
  after a change of `layout` or of a file of a layout. A document that is no
  paper gets no schema. The keys of this schema stay in both modes of the
  form: the author changes their values, but does not rename or remove them
  ([R-FM-003](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-fm-003)
  of nimblescape Markdown, [decision 69](#decisions)).
- `layout` and `repos` are read-only in the form, because only
  the command `mp` writes them. Ctrl+click (Cmd+click on macOS) on a
  reference to GitHub runs "Open Repository in New Window" for it
  ([R-CLI-004](#r-cli-004)).
- In a paper, `/cite` and `/citenarrative` in the slash commands and in the
  insert menu, and "Cite" in the format bar, show the list of `/cite` in VS
  Code ([R-CITE-006](#r-cite-006)); the editor inserts the citation of the
  chosen source at the cursor or after the selected text, with a space before
  it after a word, and joins it to a citation in the same form right before
  the cursor as the text editor does ([R-CITE-002](#r-cite-002),
  [decision 80](#decisions)). An item of Zotero goes into the database
  first.
- "Research" in the format bar, and `/research` after a slash typed on the
  selected argument, mark the argument as `/research` does in the text
  editor ([R-CITE-002](#r-cite-002)). They show only in a paper and only on
  a selection that is an argument. The slash commands of the editor have
  the same names as in the text editor, also `/cite` and `/citenarrative`, and the text editor
  has the commands of the blocks of the editor
  ([R-EDIT-008](https://github.com/nimblescape/markdownnotes-vscode/blob/main/docs/requirements.md#r-edit-008)
  of Markdown Notes, [decision 74](#decisions)).
- In a paper, `/toc`, `/lof`, `/lot` and `/lol` in the slash commands and in
  the insert menu insert the special section with its list at the cursor,
  as in the text editor ([R-REN-004](#r-ren-004), [decision 76](#decisions)).
  The extension computes the change from the text of the file, and the
  editor applies it as one step of Undo and puts the cursor at the end of
  the heading.

## Settings

### R-SET-001

**Settings.** The settings of the extension, under
`nimblescape.markdownPaper`:

| Setting | Value | Default |
| --- | --- | --- |
| `browserPath` | The program of Chrome, Chromium or Edge for the PDF ([R-PDF-002](#r-pdf-002)); empty: the extension finds it. Only in the settings of the user or of the computer, not of a workspace. | `""` |
| `previewDelay` | The pause in typing in milliseconds before the page preview makes the pages again, 100 to 10000 ([R-PRV-002](#r-prv-002)). | `800` |
| `openPdf` | Open the PDF after "Export PDF" ([R-PDF-001](#r-pdf-001)). | `true` |
| `zoteroGroups` | The group libraries of Zotero that `/cite` and "Update Sources from Zotero" read besides the personal library ([R-CITE-006](#r-cite-006)): the number of each group, or its address on zotero.org; a value that names no group counts as none. Also in the settings of a workspace or a folder, so a project names its groups. | `[]` |

A value of a wrong type counts as the default.

## Decisions

The requirements above follow these decisions, and each decision is a
requirement ([R-GEN-007](#r-gen-007)).

1. **Two packages** ([R-GEN-001](#r-gen-001)): Markdown Paper for the paper
   workflow and Markdown Notes for the notes, with a clean split.
2. **HTML and CSS with Paged.js** ([R-REN-001](#r-ren-001)): the renderer
   makes HTML, Paged.js makes the pages, a browser prints the PDF.
3. **The layout is a folder in the repository of the document**
   ([R-LAY-001](#r-lay-001)), and the renderer also makes the preview.
4. **Instructions and scaffold as npm commands** ([R-CLI-001](#r-cli-001),
   [R-CLI-003](#r-cli-003), [R-NEW-003](#r-new-003)).
5. **Names** ([R-GEN-005](#r-gen-005)): the extension IDs and repositories of
   Markdown Paper and Markdown Notes. The npm package
   `@nimblescape/markdownpaper` follows the IDs, as
   `@nimblescape/markdownnotes` does; Hannes confirmed the name on
   2026-10-31. Its command is `mp`, with no second name
   ([decision 51](#decisions)); it was `markdownpaper` before.
6. **The installed browser prints the PDF** ([R-PDF-002](#r-pdf-002)): an
   installed Chrome, Chromium or Edge first, and a download of Chromium only
   when none is found. The package holds no Chromium.
7. **Lists of the special sections** ([R-REN-004](#r-ren-004)): table of
   contents, list of figures, list of tables, and list of listings
   ([decision 28](#decisions)); English terms in code and documentation
   ([R-GEN-006](#r-gen-006)).
8. **Captions** ([R-REN-005](#r-ren-005)): a table gets its caption from a
   paragraph `Table 1: …` directly before it, which GitHub shows as well; a
   figure the same way ([decision 27](#decisions)).
9. **Appendix** ([R-REN-006](#r-ren-006)): the appendix part `# Anhang` with
   one `##` heading for each appendix.
10. **Special sections without chapter numbers** ([R-REN-004](#r-ren-004)):
    `TOC`, `LOF`, `LOT`, `BIB`, `ADT`, `AST`, `ACC`, `FWD`, `APX-A`, `APX-B`,
    …; the table of contents does not list itself.
11. **Citations and sources in Markdown Paper** ([R-CITE-001](#r-cite-001) to
    [R-CITE-004](#r-cite-004)), not in Markdown Notes.
12. **One specification in the repository** ([R-GEN-007](#r-gen-007)): this
    document, in which each decision is a requirement.
13. **Links to figures and tables** ([R-REN-009](#r-ren-009)): anchors at the
    end of the line of the image or of the caption, and links to them.
14. **`inbox/` and `bib/`** ([R-NEW-003](#r-new-003)): the drop folder and the
    folder of the sources of a project.
15. **Slash commands: entries by noun, references by `/ref` and `/cite`**
    ([R-REN-009](#r-ren-009), [R-CITE-002](#r-cite-002)): `/figure` and
    `/table` add an entry; `/ref` and `/cite` add a reference to an entry.
    `/figure`, `/table` and `/ref` belong to Markdown Notes, `/cite` and
    `/research` to Markdown Paper; `/source` was dropped by
    [decision 42](#decisions). `/toc`, `/lof`, `/lot` and `/lol` of
    [decision 76](#decisions) also belong to Markdown Paper.
16. **Plain Markdown links to headings** ([R-REN-003](#r-ren-003),
    [R-REN-009](#r-ren-009)): the formats stay as close to Markdown as
    possible. A heading has the ID of GitHub, and a link to it is a Markdown
    link such as `[Kapitel 2.1](#methoden)`, without an added HTML anchor.
    The anchors `sec-…` still work.
17. **The page preview is the Markdown preview of a paper**
    ([R-DOC-004](#r-doc-004), [R-PRV-005](#r-prv-005),
    [R-REN-010](#r-ren-010)): a file with the field `layout` is a paper
    document ([decision 62](#decisions)), and its Markdown preview shows its
    pages in its layout, as the PDF prints them, without the front matter,
    with all Markdown plugins of VS Code; every other file is a notes
    document with the Markdown preview of VS Code.
18. **Layouts from other places** ([R-LAY-007](#r-lay-007)): a layout can also
    come from another repository; `layouts/` of the repository counts first.
    [Decision 51](#decisions) names such a layout with a GitHub reference and
    drops the layouts in npm packages.
19. **No logic in a layout** ([R-LAY-008](#r-lay-008)): style sheets,
    templates and fields only, no scripts.
20. **The pages are in the Markdown preview of VS Code**
    ([R-PRV-005](#r-prv-005), [R-PRV-006](#r-prv-006)): every function of a
    Markdown plugin, such as "Add Note" of Markdown Notes, works on the pages
    as in the Markdown preview, because the pages are made there.
21. **Only PDF** ([R-PDF-004](#r-pdf-004)): no Word file.
22. **The IDs of the sources** ([R-CITE-001](#r-cite-001)): small letters,
    with "ae", "oe" and "ue" for the German umlauts; a person is the
    family name of the first author and the year, an organization its full
    name as cited and the year, a law or a regulation its Fundstelle with
    hyphens, a source without a date has no year, and a second file of one
    source is the ID, a hyphen and an addition.
23. **Clean requirements** ([R-GEN-007](#r-gen-007)): the requirements and
    every other file of the repository hold only the clean summary of the
    decisions, without the texts of the discussion.
24. **Numbers of the lines of a listing** ([R-REN-011](#r-ren-011)): an option
    of the layout, `listings.lineNumbers`, off by default; the numbers start
    at 1 in each listing.
25. **The caption of a listing is a link to its source, with the cite in the
    file** ([R-REN-011](#r-ren-011), [R-GEN-008](#r-gen-008)): Markdown Notes
    writes the caption as a link to the file and the lines of the source,
    and after it the cite of the file and the lines, and keeps both current.
    The pages show the text of the caption without the link, and the cite.
26. **Document driven** ([R-GEN-008](#r-gen-008)): the file holds what the
    reader reads as text, and the formatter keeps it current: the numbers of
    the captions and of the links, the lists of the special sections, the
    code of the listings and the reference list. The headings keep no
    numbers in the file. The renderer adds only the look.
27. **The caption of a figure is a paragraph before the image**
    ([R-REN-005](#r-ren-005)): `Figure 1: …`, as for a table, shown above
    the image as APA 7 does; an image without it has no caption and no
    number.
28. **The lists of the special sections are in the file**
    ([R-REN-004](#r-ren-004)): the formatter writes the table of contents,
    the list of figures, the list of tables and the list of listings as lists
    of links between hidden markers, such as `<!-- toc -->` and
    `<!-- /toc -->`, under a heading that the author writes; the renderer
    adds the page numbers.
29. **The mark of a layout repository** ([R-LAY-007](#r-lay-007)): the GitHub
    topic `nimblescape-markdownpaper-layout`, whose name names Markdown Paper.
30. **Citation styles in CSL with citeproc-js** ([R-CITE-003](#r-cite-003),
    [R-GEN-004](#r-gen-004)): a layout can bring its own style as a CSL file;
    citeproc-js (npm `citeproc`, CPAL 1.0 or AGPL) applies it, under the CPAL
    1.0, without changes to its files, with its notice and the place of its
    source in `THIRD-PARTY-NOTICES.md`. Its package names no attribution of
    "Exhibit B", so the extension shows none.
31. **The built-in style `apa7`** ([R-CITE-003](#r-cite-003)): "APA Style 7th
    edition" of the CSL styles and the CSL locales in the bundle, CC BY-SA
    3.0; the default of a layout without `citationStyle`.
32. **The style of the PHT** ([R-CITE-003](#r-cite-003)): `pht-apa7.csl`, a
    copy of `apa.csl` with the rules of the guide of the PHT, in the PHT
    layouts of `majikmate/markdownpaper-layout-pht`, which is
    under CC BY-SA 4.0. A law or an ordinance has the form of the example of
    the guide, from the fields `title`, `container-title`, `number`,
    `references` (the cited version) and `issued` (its day).
33. **AI agents collect the sources without a reference manager**
    ([R-CITE-001](#r-cite-001)): an AI agent searches and collects the
    sources with `mp source`; agents and the command
    `mp` use no Zotero and no other reference manager. For the
    author, [decision 42](#decisions) adds Zotero to `/cite`.
34. **Everything in the requirements** ([R-GEN-007](#r-gen-007)): every
    function that is built and every decision is in this document, as a clean
    summary, in the same commit as the change of the code.
35. **The metadata of new sources** ([R-CITE-005](#r-cite-005)): the command
    `mp source` fills the metadata in the ways that Zotero does:
    identifiers through the services that publish their metadata, the
    metadata in web pages, the exports of databases, and the DOI in a PDF.
36. **Nothing published before the release** ([R-GEN-005](#r-gen-005)): no
    npm package, no extension on the Marketplace and no release tag before
    the release; tests and other repositories install a package or a layout
    from its GitHub repository.
37. **Parameters of a layout** ([R-LAY-002](#r-lay-002)): `layout.json` can
    give any field a list of names to choose from, so one layout holds
    several variants, for example the look of a Word template and an older
    look. The front matter names the variant; how it looks stays inside the
    layout. A JSON schema of `layout.json` describes the format.
38. **A layout as close to its Word template as the browser allows**
    ([R-REN-004](#r-ren-004), [R-REN-007](#r-ren-007), [R-REN-012](#r-ren-012),
    [R-LAY-002](#r-lay-002)):
    a layout made from a Word template keeps its measures, fonts with the
    same metrics, and the spacing of Word, measured on a PDF of Word. Two
    options of `layout.json` serve such templates: `headings.numberedSections`
    numbers a special section, such as a numbered reference list, and
    `references.hyphenate` hyphenates the reference list. A negative
    `word-spacing` shrinks the spaces of justified lines as Word does, and the
    last line of a paragraph keeps its natural spaces
    ([R-REN-012](#r-ren-012)). The browser and Word choose some line breaks
    differently, and the hyphenation patterns of TeX differ from those of
    Word, so a few lines can still break at other places than in Word.
39. **The parts of a document** ([R-REN-013](#r-ren-013)): the renderer puts
    the front part, the body and the appendix part each into an element, so
    that a layout can give each part its own page style, as Word templates do
    with their sections: the PHT thesis template has no page number before the
    first chapter, starts the body with page 1 and numbers the appendix I, II,
    …. A special section of the front part is never numbered, and
    `contents.front: false` leaves the front part out of the table of contents,
    as the PHT template does.
40. **An empty paper document and its preview in each layout**
    ([R-LAY-009](#r-lay-009)): each layout holds an empty paper document with
    the cover texts of its template and chapters that explain how to work with
    the document and its functions, with example texts, and the PDF of this
    document as the preview of the layout. A new document starts from it.
41. **The layouts on GitHub in the list of a new project**
    ([R-NEW-004](#r-new-004), [R-LAY-007](#r-lay-007)): `create` without
    `--layout` and "New Project" list the layouts of all repositories with the
    topic of [decision 29](#decisions) for a choice, as `npm create vite` lists
    its templates. A repository holds one folder for each layout, and a new
    project gets a copy of the chosen layout in `layouts/<folder>/`.
    [Decision 51](#decisions) replaces the copy with the reference of the
    layout in the front matter.
42. **Zotero only through `/cite`, for the author** ([R-CITE-002](#r-cite-002),
    [R-CITE-006](#r-cite-006)): the author cites with `/cite`, which searches
    the database of the document and, when Zotero is set up, the items of
    Zotero, as one list. The extension reads Zotero only through the Zotero
    web API, with an API key of the author; the Zotero program on the
    computer manages the library and syncs it. There is no slash command `/source`. A
    chosen item of Zotero is merged into the database: a missing field is
    added, a field with another value is updated from Zotero only after the
    author confirms, and nothing is removed. The database gets its sources
    from Zotero through `/cite` or from an AI agent through `mp
    source`, which stays. AI agents and the command `mp` do not use
    Zotero. The line of a merged item keeps the library and the item key of
    Zotero (`"zotero":"users/1234567/ABCD1234"`), and the command "Update
    Sources from Zotero" merges all matching lines at once, after one
    confirmation. An item finds its line by its key of Zotero, then by the
    DOI, then by the ISBN; else it becomes a new line.
43. **`/research` on a selected argument** ([R-CITE-002](#r-cite-002),
    [R-GEN-003](#r-gen-003)): `/research` works only with selected text. The
    selection is the argument for which an AI agent researches the evidence;
    a hidden start marker before it and `(RESEARCH)` at its end mark the
    argument in the file.
44. **One layout for each kind of work** ([R-LAY-007](#r-lay-007)): a layout
    repository keeps one folder for each kind of work, without a version in
    its name; the PHT layouts are `thesis/` and `concept/`, and their older
    versions are removed. A project keeps the pages of its copy of a layout. In
    the thesis layout of the PHT, the caption of a figure stands above the
    figure, as in APA 7 and as the captions of tables and listings, although
    the Word template has it below the figure.
45. **The hints of a template as alerts of GitHub** ([R-REN-014](#r-ren-014)):
    a hint of a Word template under a heading, such as the blue boxes of the
    PHT concept template, is an alert of GitHub in the Markdown file,
    `> [!NOTE]` and the hint word for word, which GitHub shows as a box too.
    The layout draws it as the box of the template; an ordinary block quote
    stays a quotation. The empty paper document of the PHT concept layout and
    the concept papers of its authors have the hints of the template under
    their chapter headings.
46. **The newest version of a layout from its repository**
    ([R-LAY-010](#r-lay-010)): a project keeps no copy of a layout on GitHub.
    `mp get`, and the command "Get Layouts and Repositories" in VS Code, which
    runs `mp get` in a terminal, give each layout and repository on a branch
    the newest version of the branch. A copy of a layout in `layouts/` is a
    layout of the project, and no command updates it from another
    repository. There is no command "Update Layout" and no field `origin`.
47. **Works of the same authors in one citation** ([R-CITE-002](#r-cite-002)):
    a comma between two citations in one pair of parentheses joins a work of
    the same authors to the citation before it, as APA 7 writes
    "(Levitt, 1972, 1976)". Each year stays a link to its own entry.
48. **A check of the records of the catalogs** ([R-CITE-005](#r-cite-005)):
    `mp source` adds no record of an ISBN whose year comes before
    ISBNs of its form, notes a source that only Open Library knows, and with
    `--title` adds no record whose title lacks a word of the title of the
    source in hand.
49. **All diagrams in every PDF** ([R-REN-015](#r-ren-015),
    [R-REN-016](#r-ren-016)): every PDF, in VS Code and on the command line,
    draws the diagrams of PlantUML and Mermaid as inline SVG, so that they
    look as in the Markdown preview of VS Code. PlantUML: the npm package
    `@nimblescape/plantuml` of nimblescape PlantUML draws them, with the
    settings and the included files of the extension. nimblescape PlantUML
    publishes the package to npmjs.com with its release; until then the
    package installs from its GitHub repository. Mermaid: "Export PDF" in
    VS Code uses the Mermaid extension of VS Code; the command line has a
    script with the same version of Mermaid and the same theme, without
    ZenUML and the icon packs. The npm packages of the nimblescape extensions have one
    form: a folder `cli/` of the repository of the extension, built by
    `esbuild.mjs`, tested by `npm run test:cli` and published by the release.
50. **The group libraries of Zotero in a setting** ([R-CITE-006](#r-cite-006)):
    `/cite` and "Update Sources from Zotero" read the personal library of the
    API key and the group libraries that the setting `zoteroGroups` names, not
    every group that the key may read.
51. **The references of a paper and the command `mp`**
    ([R-CLI-001](#r-cli-001), [R-CLI-004](#r-cli-004),
    [R-LAY-007](#r-lay-007), [R-LAY-010](#r-lay-010),
    [R-NEW-004](#r-new-004)): the front matter of a paper names each other
    repository that the paper uses, as a GitHub reference with a rev: the key
    `layout` names the layout, `<owner>/<repository>/<folder>@<rev>`, and the
    key `repos` names the repositories of the code of the listings. A tag or a
    commit pins the version, a branch follows its head, and a paper has no
    lock file. The command of the npm package is `mp`, with no second name and
    no setting for one.
    `mp get` clones the missing repositories into a folder that Git ignores
    and pulls the branches; `mp get
    <owner>/<repository>@<rev>` writes or changes a reference, and `mp get -u`
    moves each tag to the newest tag. `get` replaces `update`, `build`
    replaces `pdf`, and `mp create` needs a layout and writes its reference in
    place of a copy. The renderer reads a layout from its clone, and CI runs
    `mp get` for every reference before `mp build`, with a token for each
    private repository. The command runs Git with the access of the
    author, only when the author or CI runs it. The extension ships `mp` in
    the terminals of VS Code, as nimblescape TypeScript ships `ts`; outside
    VS Code, npm installs it. A layout comes from `layouts/`, from the
    built-in layouts or from a GitHub reference, not from an npm package.
52. **The links of the PDF** ([R-PDF-005](#r-pdf-005)): the PDF links every
    reference inside the paper to its target, also each citation to its entry
    in the reference list, in the color of the text without a mark. A link to
    the outside looks the same and stays clickable; the address of a link with
    its own text is in a footnote, so that a printed page shows it. The
    caption of a listing has no link; a listing from a public repository has
    the link on its cite, and one from a private repository none.
53. **AI agents and CI call the command through npx**
    ([R-CLI-001](#r-cli-001), [R-CLI-003](#r-cli-003)): the instructions for
    AI agents, `AGENTS.md` of a new project and the CI of a paper call
    `npx -y @nimblescape/markdownpaper <command>`, for example `get` before
    `build`, not an installed `mp`. The topics of `instructions` hold the
    rules of [decision 51](#decisions) and [decision 52](#decisions).
54. **Public repositories by a request to GitHub** ([R-CLI-004](#r-cli-004),
    [R-PDF-005](#r-pdf-005)): `mp get` learns whether a repository of `repos`
    is public with one request to GitHub without a sign-in, and keeps the
    answer with its clone. The front matter has no key for it.

55. **Full clones, opened in their own window** ([R-CLI-004](#r-cli-004)):
    a clone of a reference keeps its `.git` folder. "Open Repository in New
    Window" opens it in a new window of VS Code, not as a second folder of
    the workspace of the paper. The command stands only in the Command
    Palette, with no menu entry and no button, because Ctrl+click on a
    reference in the front matter opens the clone ([decision 58](#decisions)). The files of a clone stay
    editable in the window of the paper; the extensions set no read-only
    default for them.
56. **The front matter in the page of the editor** ([R-DOC-005](#r-doc-005)):
    the author changes the front matter of a paper in the page of its
    editor: in the form at the top of the editor of rendered Markdown, and as
    text in the clean editing view of Markdown Notes. Markdown Paper has no
    view of its own for the front matter.
57. **The clone of a branch on its branch** ([R-CLI-004](#r-cli-004)): the
    rev of a reference decides what the author may change in its clone. The
    clone of a branch, for example `@main`, has the local branch, so the
    author adds snippets there and commits and pushes them; `mp get` pulls
    the branch only with a fast-forward and leaves work that is not committed
    or not pushed as it is. The clone of a tag or a commit pins the version
    without a branch, and its snippets are the ones that are there.
58. **Ctrl+click on a reference opens its clone** ([R-CLI-004](#r-cli-004)):
    the value of each reference of the front matter, in `layout` and in
    `repos`, is a link in the text editor and in the clean editing view of
    Markdown Notes, which opens the clone of the reference in a new window of
    VS Code. Markdown Paper gives the link, and Markdown Notes adds none there.
59. **The rev of a new reference from a list** ([R-CLI-004](#r-cli-004)):
    `mp get <owner>/<repository>` without `@<rev>` asks in a terminal for the
    rev, with the default branch first and marked; without a terminal it takes
    the default branch. The front matter always holds the rev.
60. **Unknown keys in the front matter** ([R-DOC-005](#r-doc-005)): a key
    that the layout does not know stays in the file, after the keys of the
    layout, because other extensions keep their keys in the front matter too.
    The author renames or removes it in the mode "Edit keys" of the form of
    the editor, or in the text of the clean editing view.
61. **nimblescape Markdown is public** ([R-EDIT-001](#r-edit-001)): the
    repository of nimblescape Markdown is public before its release, so that
    CI reads it without a token. CI installs the packages of nimblescape
    Markdown with `node scripts/install-markdown.mjs` after
    `npm ci --ignore-scripts`, as Markdown Notes does.
62. **Only the field `layout` makes a paper document**
    ([R-DOC-004](#r-doc-004)): a file is a paper document only when its front
    matter has the field `layout`. Citations and a database of sources do not
    make a file a paper document, so the pages, the checks and `/cite` need
    that field, and every other file keeps the Markdown preview of VS Code.
63. **TypeScript 6.0.3 and ESLint as in the other extensions**
    ([R-GEN-009](#r-gen-009)): the extension stays on TypeScript 6.0.3,
    because typescript-eslint supports TypeScript only up to 6.0, and
    Dependabot proposes no other version of TypeScript. The sources are
    checked with the shared ESLint setup of the nimblescape extensions.
64. **The renderer, the pages and the PDF from nimblescape Markdown**
    ([R-GEN-010](#r-gen-010)): `mp build`, "Export PDF" and the page preview
    use the packages `@nimblescape/markdownrender` and
    `@nimblescape/markdownlayout` of nimblescape Markdown, and the code of the
    extension holds no copy of them.
65. **One plan for all products** ([R-GEN-007](#r-gen-007)): the decisions
    on Markdown Paper that wait for Hannes are in the Claude document
    [One plan of all products](https://claude.ai/artifact/SatbygA2FkJiW3ob623NEy), the one plan of the libraries and of
    all products that build on them, and the section [Plan](#plan) of this
    document links to it. No repository holds a plan. The plan lists only
    the decisions that wait for Hannes, each with a short description, a
    recommendation and links to the requirements, and names in short the
    open work that needs no decision; the requirements stay the normative
    text. A decision goes into the requirements and leaves the plan.
66. **The same functions in both editors** ([R-EDIT-001](#r-edit-001)):
    the paper has the same functions in the editor of nimblescape Markdown,
    which shows the text rendered, and in the clean editing view of
    Markdown Notes, the text-only editor that keeps the format of the file
    ([R-TEXT-009](https://github.com/nimblescape/markdownnotes-vscode/blob/main/docs/requirements.md#r-text-009) of Markdown Notes). Each new
    feature of the paper in one of the two gets its solution in the other in
    the same step.
67. **The schema of a layout as a file** ([R-LAY-002](#r-lay-002)): a layout
    may hold the JSON schema of the front matter of its documents as a file,
    which the field `frontMatterSchema` of `layout.json` names (format
    1.1.0); the layout gets its fields from the schema when `layout.json`
    gives none.
68. **Only what holds now** ([R-GEN-007](#r-gen-007)): the requirements
    state each decision as it holds now, not how it came about. They link
    no discussion document and no outline of an earlier design.
69. **The keys of the layout stay in the form** ([R-DOC-005](#r-doc-005),
    [R-EDIT-001](#r-edit-001)): the form of the front matter in the editor
    of nimblescape Markdown renames no key of the layout and has no button
    that removes one, and the clean editing view keeps these keys too; the
    author changes only their values. Only a key that the layout does not
    know gets a new name or goes.
70. **The three views of a paper document** ([R-DOC-004](#r-doc-004)): a
    paper document has the three views of a Markdown file of Markdown Notes:
    "Text Editor", the clean editing view; "Markdown Preview", the pages of
    its layout; and "Markdown Editor", the editor of rendered Markdown of
    Markdown Notes with the parts of the paper. The editor of a paper and of
    a notes document is the same editor, and the format of the file decides
    which parts it shows. The other choice was a fourth view of Markdown
    Notes beside the visual editor of VS Code, which VS Code names "Markdown
    Editor".
71. **The clean editing view hides the markup of the paper and keeps its
    generated parts read-only** ([R-EDIT-001](#r-edit-001),
    [R-GEN-003](#r-gen-003), [R-CITE-001](#r-cite-001)): as in the editor of
    nimblescape Markdown, the clean editing view of Markdown Notes hides the
    database of the sources wherever it stands, the anchor at the start of
    each entry of the reference list, the markers of the lists of the
    special sections and the start markers of the arguments to research.
    The text of each citation, each entry of the reference list and each
    list of a special section are read-only there; an edit of them goes
    back. The other choice was to show the anchors and the markers in the
    view, to hide the database only at the end of the file, and to keep the
    parts editable until the format step writes them again.
72. **The clean editing view keeps the structure of the front matter**
    ([R-DOC-005](#r-doc-005)): the clean editing view of Markdown Notes stays
    a text editor, and it controls how an edit changes the front matter of a
    paper: the keys of the schema of the layout are read-only and only the
    text after a key changes, `layout` and `repos` stay as they are, the
    problems of the schema show as warnings with quick fixes, and the
    completion offers the keys and the values of the schema. An empty value
    keeps its key in both editors. Markdown Paper gives Markdown Notes the
    schema through `registerFrontMatterSchema`. The other choices were the
    whole front matter read-only in the clean editing view, and a form of
    the front matter in the side bar.
73. **All generated parts are read-only, and the hidden tags come only from
    slash commands** ([R-EDIT-001](#r-edit-001), [R-GEN-003](#r-gen-003),
    [R-REN-009](#r-ren-009)): in the editor and in the clean editing view of
    Markdown Notes, each part that the format step writes is read-only, also
    the text of each link to a heading with its number or label, such as
    `[Anhang B](#daten)`; each tag in a comment that the paper writes is
    hidden; and the user adds the tags only with the slash commands, such
    as `/cite` and `/research`, or the format step writes them (decision 78
    of Markdown Notes). The other choice was to keep the links to headings
    editable and to take typed tags into the file.
74. **`/cite` and `/research` work in both editors** ([R-EDIT-001](#r-edit-001),
    [R-CITE-002](#r-cite-002)): the editor of a whole file of Markdown Notes
    has `/cite` and `/research` of the paper with the same names and the
    same results as the text editor; `/research` follows a slash typed on
    the selected argument, as in the text editor (decision 79 of Markdown
    Notes). The other choice was "Research" in the format bar of the editor
    only.
75. **"Export PDF" in the three views** ([R-DOC-004](#r-doc-004),
    [R-PDF-001](#r-pdf-001)): the button "Export PDF" is in the menu "Run"
    of the title of the three views of a paper document, Text Editor,
    Markdown Preview and Markdown Editor (decision 82 of Markdown Notes).
    "Show Page Preview" leaves the title and stays in the Command Palette,
    because "Open Preview to the Side" of VS Code does the same and VS Code
    shows at most eight buttons in the title. The other choice was "Export
    PDF" only in the text editor and the preview to the side.
76. **Slash commands insert the table of contents and the lists**
    ([R-REN-004](#r-ren-004), [R-EDIT-001](#r-edit-001)): `/toc`, `/lof`,
    `/lot` and `/lol` insert the heading of the special section in the
    language of the layout and its list between the markers, in both
    editors; the format step keeps the list current at each save. A paper
    has each of these sections at most once. The other choice was to type
    the heading and let the format step write the list at the next save.
77. **The pages of the preview take the inputs of the PDF**
    ([R-PRV-005](#r-prv-005), [R-REN-015](#r-ren-015)): the pages in the
    Markdown preview depend only on the text, the layout and the installed
    Markdown extensions, as the PDF does. They show the text of the renderer
    of the PDF with the markdown-it plugins of the PDF, and exactly the style
    sheets of the page of the PDF; the other style sheets of the preview are
    off while a paper shows, except those of Paper and Markdown Notes. The
    PlantUML diagrams show also without the extension nimblescape PlantUML.
    The pages stay in the preview itself, so the lines, the scrolling and the
    functions of Markdown Notes work as before. The other choices were the
    page of the PDF in a frame of the preview, which the rules of safety of
    the preview allow only with all its files, fonts and engines inside the
    HTML of each update, and filters for the HTML and the style sheets of
    other extensions, which a new extension can get around.
78. **The zoom of the pages** ([R-PRV-007](#r-prv-007)): the preview of a
    paper zooms its pages with "Page Width" (a page as wide as the window of
    the preview), "Single Page" (a whole page in the window), "Zoom Out",
    "Zoom In" and the size of the paper, and Ctrl or Cmd with the keys and
    the wheel zoom too. "Page Width" is the zoom of a new preview,
    also when it makes a page larger than the paper; before, the pages got
    only smaller. In Zen mode, the pages fill the whole window when the
    setting `zenMode.centerLayout` of VS Code is off.
79. **The way back after a jump in all three views**
    ([R-PRV-004](#r-prv-004), [R-EDIT-001](#r-edit-001)): a citation, an
    entry of a list of a special section, a cross reference and a footnote
    go to their target in the Text Editor, the Markdown Preview and the
    Markdown Editor, and Go Back returns to the link (decision 85 of
    Markdown Notes). The pages of the preview and the editor keep their
    places themselves, because the history of VS Code holds no place inside
    them, and go back with the keys that the user binds to Go Back and Go
    Forward of VS Code (decision 87 of Markdown Notes), the buttons of the
    mouse and their own buttons. A key without a place goes on to VS Code.
80. **Works of the same authors in one citation in the sentence**
    ([R-CITE-002](#r-cite-002)): a comma between two citations in the
    sentence joins a work of the same authors to the citation before it, as
    APA 7 writes "Levitt (1972, 1976)". The first link holds the names and
    the opening parenthesis, the last link the closing parenthesis, and each
    year stays a link to its own entry. A citation keeps its names after a
    citation of other authors or in the other form. `/cite` and the new
    slash command `/citenarrative`, a citation in the sentence, join the new
    citation to a citation in the same form right before the cursor, in the
    Text Editor and in the Markdown Editor.
81. **No text lost or shown twice at a page break** ([R-REN-017](#r-ren-017)):
    at a page break inside a word with soft hyphens, the browser gave the
    first glyph after the line break the place of the line before, so
    Paged.js measured one line too few and the last lines of the page went
    into a column that does not show. The layout breaks such a word at its
    soft hyphen, measures each page again and moves text that still lies
    outside the page to the next page. The next page starts at the copy of
    the text where the page broke, not at an earlier text with the same
    characters. A reference to a place in a source and a range of numbers
    with a dash stay on one line in an element whose text does not wrap,
    because a character that joins words would change the text for search
    and copy in the PDF.
82. **The zoom in the title of the preview** ([R-PRV-007](#r-prv-007)): the
    zoom of the pages is the menu "Zoom", a button in the title of the
    Markdown preview of a paper, with "Zoom In", "Zoom Out", "Actual Size
    (100 %)", "Page Width" and "Single Page"; the bar of the zoom at the top
    right of the pages covered the text. A click in the menu loads the
    preview again, as the selection of a note does, and the pages of before
    show at once. A label shows the factor for a moment after each change of
    the zoom. The other choices were the bar only under the pointer, and a
    strip above the pages that takes height from them.
83. **The zoom scales the pages as a picture** ([R-PRV-007](#r-prv-007),
    [R-PRV-006](#r-prv-006)): the pages keep the lines and the page breaks
    of the PDF at every zoom. The CSS property `zoom` laid the text out again
    in the zoomed size: in the browser of VS Code, which has no standardized
    zoom, the line height that a layout sets on the body kept its pixels
    while the letters grew or shrank, so a larger zoom left a growing gap at
    the foot of a page and a smaller zoom moved the last lines of a page
    into the column of Paged.js that does not show. The CSS transform
    `scale` changes only the picture of the pages, not their layout.
84. **The reference list and the generated lists are locked**
    ([R-EDIT-001](#r-edit-001), [R-GEN-003](#r-gen-003)): no edit of the
    user in the Markdown Editor or in the Text Editor deletes an entry of
    the reference list or a list of a special section, also not as a whole
    with the text and the empty lines around it; the edit goes back as a
    whole, so that no entry loses its text or its hidden anchor. The format
    step writes them from the citations, the headings and the captions at
    each save. The other choice was to delete such a part as a whole, with
    its hidden anchor or markers, until the next save writes it again.
85. **The comments of the format of the tools are hidden**
    ([R-EDIT-001](#r-edit-001)): the Markdown Editor of a paper hides the
    comment of the format of each tool of nimblescape, for example of the
    course module, and keeps it at its place, as the Text Editor of
    Markdown Notes does (decision 89 of Markdown Notes). The library
    nimblescape Markdown finds these comments. The other choice was to
    show them gray and read-only.

## Open questions

The open questions of all products, among them those of Markdown Paper, are
decisions in the [one plan of all products](https://claude.ai/artifact/SatbygA2FkJiW3ob623NEy), each with a
recommendation ([decision 65](#decisions)).
