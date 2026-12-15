# Word and PDF output

Applies whenever the student asks for a PDF or Word file. Also follow `references/prose-style.md`.

## Build
- Write the document as Word (docx) with Times New Roman, then convert with LibreOffice (`soffice --headless --convert-to pdf`). Render page 1 to PNG and look at it before reporting.
- Save the PDF where the student asked, and compare the saved file with the one just built when they ask whether it was updated.
- Do not commit generated PDFs unless asked.

## Cover page (Chuka guideline order)
1. University crest (image the student supplies), then CHUKA UNIVERSITY
2. FACULTY OF SCIENCE AND TECHNOLOGY
3. DEPARTMENT OF COMPUTER SCIENCE
4. Student name, in capitals
5. Registration number
6. Unit code: unit name (for example COSC 482: COMPUTER SYSTEMS PROJECT 1)
7. Project topic (title)
8. Supervisor, in capitals

Style: all bold, centered, no labels, large enough to read from a distance (university name about 20 pt, faculty and department, unit about 15 pt, name, number and supervisor about 16 pt, title about 16 pt). Keep the title as one natural paragraph. Use non-breaking hyphens inside compounds such as Android-Based and Past-Paper so the title does not split at a hyphen. Do not add a "PROJECT PROPOSAL" line or field labels unless asked. Ask for the student's name, registration number, unit, title, supervisor (with title) and logo. Do not guess the title wording: if the student removes a word, remove it everywhere on the cover.

## Pages
- Cover has no page number. Put it in its own section and restart numbering at 1 on Chapter 1.
- The References page starts on a new page.
- Centered page numbers at the bottom, 1-inch margins, justified body, centered headings.

## Characters
- Prose is ASCII only: straight quotes, hyphens, no em dashes, no en dashes.
- Exception: APA page ranges in the reference list use a real en dash (137-142 written with U+2013).
- Italicize journal names, volume numbers and proceedings titles in references.
- If a review copy shows "pastpaper" or "notetaking", check whether it is only a line-break artefact before changing the source.

## Build notes from practice
- python-docx (install in a temp venv: `python3 -m venv /tmp/v && /tmp/v/bin/pip install python-docx`) plus `soffice --headless --convert-to pdf` works. Set Normal to Times New Roman 12, 1.15 spacing, 1-inch margins, justified body, centered bold headings, a PAGE field in the footer, and a page break before References.
- Keep the build script and docx in /tmp or outside the repo. Copy only the PDF next to the earlier chapter when the student asks. If the PDFs should stay out of Git, add `docs/chapter-*.pdf` to `.gitignore` (only when asked to touch the repo at all).
- A chapter-only file has no cover page and its numbering restarts at 1; tell the student to renumber on binding. Give each chapter its own References list if Chapter 1 does.
- Tables: Table Grid, 10 pt text, bold caption above ("Table 2.1: ..."), cite it in the text.
- Reference lists: sort alphabetically by author, italicise titles of books, proceedings and journals plus volume, en dash in page ranges. Diacritics in author names are fine in references.
- Hyphens lost in `pdftotext` output are usually line-break artefacts. Check with `pdftotext -layout` and the source text before changing anything, and say so when the student reports them.
- Lint the prose part for non-ASCII characters, em dashes and filler words after each build.
- Use A4 (8.27 x 11.69 in) for Chuka chapters. python-docx defaults to Letter, so set the section page size explicitly. If a chapter's source is lost, rebuild it from `pdftotext` and extract the crest with `pdfimages -png`.
