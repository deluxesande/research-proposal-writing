# Word and PDF output

Applies whenever the student asks for a PDF or Word file. Also follow `references/prose-style.md`.

## Where files go
Build in a temporary directory, not the repo. Copy the finished PDF next to the earlier chapters only when asked. Do not commit generated PDFs. If the PDFs must stay out of Git, add a `.gitignore` pattern only when asked to touch the repo (for example `docs/chapter-*.pdf`). Keep a source script so a chapter can be rebuilt. If the source is lost, rebuild from `pdftotext -layout` and extract the crest with `pdfimages -png`.

## Build recipe
1. `python3 -m venv /tmp/v && /tmp/v/bin/pip install python-docx`.
2. Build a docx with python-docx, then `soffice --headless --convert-to pdf file.docx`.
3. Set the page size explicitly. Chuka chapters are **A4** (8.27 x 11.69 in); python-docx defaults to Letter. Check with `pdfinfo`, and match the size of earlier chapters so the files combine.
4. Normal style: Times New Roman 12, 1.15 spacing, 1-inch margins, justified body, centered bold headings, centered page number in the footer (a PAGE field), a page break before References.
5. Tables: Table Grid, 10 pt text, bold caption above ("Table 2.1: ..."), keep rows together (set keep-with-next on every cell paragraph) so a table does not split across pages. Cite every table and figure in the text.
6. References: sort alphabetically letter by letter, hanging indent, italics via markup in your builder.
7. Render at least the first page and any table page to PNG and look at them before reporting.
8. Lint the prose part for non-ASCII characters and dashes, and for filler words. Hits inside the reference list (en dashes, diacritics) are expected.

## Cover page (Chuka order)
1. University crest (supplied by the student), then CHUKA UNIVERSITY
2. FACULTY OF SCIENCE AND TECHNOLOGY
3. DEPARTMENT OF COMPUTER SCIENCE
4. Student name, in capitals
5. Registration number
6. Unit code: unit name (for example COSC 482: COMPUTER SYSTEMS PROJECT 1)
7. Project topic
8. Supervisor, in capitals

All bold, centered, no labels, readable from a distance (university name about 20 pt, faculty, department and unit about 15 pt, name, number, title and supervisor about 16 pt). Keep the title one natural paragraph; use non-breaking hyphens in compounds such as Android-Based and Past-Paper. Do not add a "PROJECT PROPOSAL" line or labels unless asked. Ask for the student's name, registration number, unit, title, supervisor (with title) and crest. Do not guess a name, a title or its wording. If a supervisor line looks like a typo, ask.

## Pages and merging
- The cover has no page number and is its own section; numbering restarts at 1 on Chapter 1.
- A standalone chapter file has no cover and numbering restarts at 1. Tell the student to renumber when merging so pages run continuously. When merging, remove the per-chapter reference lists and combine them into one list at the end, and add the front matter (Table of Contents, List of Tables including every captioned table, List of Figures including the Gantt chart).
- Each chapter starts on a new page. References start on a new page.

## Characters
- Prose is ASCII. APA page ranges use a real en dash (U+2013). Italicise journal names, volume numbers and proceedings titles.
- A hyphen missing in `pdftotext` output is usually a line-break artefact. Check with `pdftotext -layout`, the link annotations and the source before changing anything, and say so if the student reports it.
- Check that every URL in the list resolves. A 403 from doi.org is usually a bot block.
- If the student compares files, compare the saved file with the one just built.
