---
name: thai-office-files
description: What a Word, PowerPoint, or Excel file carrying Thai text needs, and the rendered check that finishes it. Use when producing or editing one (ไฟล์ Word/สไลด์/Excel ภาษาไทย), or when another skill delivers one.
---

# Thai Office Files

What Thai text needs from an Office file, and the check that decides when such a file is finished. This file is reference only — it carries no steps of its own. The skill or tool that builds the file keeps its own process; this one adds the Thai rules and the check that closes the work.

## A Thai file is finished when its rendered check passes

**Read the file as its reader will see it.** Reading the markup checks only the causes already known. Word's failure is an absence — a flag and a setting that are simply not there — which reads as nothing until the rule is known, and the lines it splits reach the margin exactly as well-broken ones do. Neither the markup nor line length shows it; the page does.

1. **Render** the file in the program its reader will open it in, by exporting a PDF from that program. The commands are in each format's file.
2. **Read the line breaks.** Write down, as an evidence table, the last few characters of a line and the first few of the next, for one wrapped line in every paragraph style and every table that holds Thai text, and at least twenty breaks in all, or every break where the file has fewer — a working figure, not a researched one. Beside each, the reading: *between words* or *inside a word*. A table that holds no breaks did not check anything.
3. **One break inside a word fails the file.** Trace it to its cause with the format's rules, fix the cause rather than the line, and render again. The one exception is a compound that Excel splits in an on-screen working file, under the rule in [XLSX.md](./XLSX.md).

Some breaks are inside a word by their characters alone: a line that ends on a leading vowel (`เ แ โ ใ ไ`) or on `ั`, and a next line that starts with a following vowel, a tone mark, or `ๆ`. Every other break is read — `สื่|อสาร` and `เด็|ดขาด` pass the character test and are still split.

**Look at the pages in this order, cheapest first.** A page image read in the building run stays in its context for every later turn, so the cost is the images read, paid again on each turn after each pass: a deck rebuilt twenty times and read back page by page cost over a hundred million tokens, and the same loop sent to sub-agents cost under half that. One sheet in place of an image per page keeps the first passes cheap; once the loop repeats, a sub-agent takes the images out of the building run's context. A **pass** is one render whose images are read. Rerunning the script checks, or rendering again only to rerun them, is not a pass: no image is read.

1. **Script checks first**, on the exported PDF and the file, with no page opened as an image. The format's file lists them (PPTX.md does; DOCX.md and XLSX.md list none, so for those there is nothing to run here and the first look is the contact sheet). Fix what they report and render again before looking at any page.
2. **One contact sheet per 8 to 12 pages**, about 1600 px wide, not one image per page; a taller sheet is shrunk on its way in until the pages are unreadable. It answers whether the layout holds: overflow, a blank or crowded page, a wrong font, a misplaced element. `pdf` is the exported PDF, `out` a path stem, and `cols` and `rows` are 3 and 4 for slides, 4 and 2 for portrait pages:

   ```python
   import fitz                                  # PyMuPDF
   from PIL import Image, ImageDraw

   cols, rows, width = 3, 4, 1600
   doc = fitz.open(pdf)
   if doc.page_count == 0:
       raise SystemExit("the PDF has no pages: the render did not run")
   cell = width // cols
   tiles = []
   for n, page in enumerate(doc, 1):
       z = cell / page.rect.width
       pix = page.get_pixmap(matrix=fitz.Matrix(z, z))
       tile = Image.frombytes("RGB", (pix.width, pix.height), pix.samples)
       ImageDraw.Draw(tile).text((6, 4), str(n), fill="red")
       tiles.append(tile)
   per = cols * rows
   for s in range(0, len(tiles), per):
       chunk = tiles[s:s + per]
       h = max(t.height for t in chunk)
       sheet = Image.new("RGB", (width, -(-len(chunk) // cols) * h), "white")
       for i, t in enumerate(chunk):
           sheet.paste(t, (i % cols * cell, i // cols * h))
       sheet.save(f"{out}-{s // per + 1}.png")
   ```

   Fill the evidence table of the line-break check above from the PDF's text, not from images: for each wrapped line, the last few characters and the next line's first few, read from consecutive lines of one block in `page.get_text("dict")`. A break that looks wrong, and any break beside `ำ`, is judged on the page itself, at full resolution or on a crop of the line; at the sheet's size `สื่|อสาร` cannot be told from `สื่อ|สาร`. `line` is that line's entry in `get_text("dict")`, and its `bbox` gives the crop:

   ```python
   rect = (fitz.Rect(line["bbox"]) + (-30, -12, 30, 12)) & page.rect
   page.get_pixmap(matrix=fitz.Matrix(3, 3), clip=rect).save(f"{out}-crop.png")
   ```

3. **From about the fourth pass, a sub-agent with a fresh context does the looking, where the agent can start one**; where it cannot, the building run goes on in the order above. The sub-agent is given this skill and a checklist: the format's script checks, the contact-sheet questions of step 2, and the evidence table. It writes the contact sheets, any full-resolution crops of suspect breaks, and the evidence table beside the file, and reports pass or fail per checklist item, each failure with its page. Each item's report carries its evidence: the measurement list for the script checks, the contact-sheet path for the look items, the evidence table for the breaks. The run that built the file opens the evidence table before it accepts a report: a table short of the line-break check's count is a check that did not run, whatever the report says. The first three passes run in the building run.

**Extracted text can misreport `ำ`.** PyMuPDF, reading a PDF that Word exported, gives `ค าชี้แจง` for `คำชี้แจง`. That space is the extractor's, not the page's: judge a suspect break from the page image.

**Where the machine has no Office program, the check has not run.** Record it as an unticked item in the run's own closing check, naming this skill, and tell the user what to look at once the file is open in the program: line ends of long paragraphs, for a word broken in two; and any line of a Thai-distributed paragraph — often the first — whose letters are stretched far apart. A rendering from another program — LibreOffice, Google Docs, a browser preview — lays Thai out with its own engine, so it says nothing about what the reader's program will show.

## A rule enters with a rendered test behind it

Every rule in the format files names the test that established it: what was varied, and what the page showed. Something believed about Thai in Office files and not yet tested is listed under **Untested** in its format's file, as a question rather than a rule — a remembered rule is how a half-true fix gets passed on as a lesson. When a run meets a Thai problem the files do not cover, tell the user, with the file it was seen in, so it can be tested and added here.

## Paragraph alignment

In Word documents, continuous Thai body text — instructions, stems, passages — is set **Thai distributed** (`thaiDistribute`). Options, table cells, headings, and short lines are set **left**. The host project's template, or the institution's form, governs over both.

Thai distributed shows the Word failure most visibly: the paragraph's first line, cut short at its last space, is stretched letter by letter to the margin. Where that appears, the line-breaking rule in [DOCX.md](./DOCX.md) is the cause, not the alignment.

## Which file to read

| File | Applies to |
|---|---|
| [DOCX.md](./DOCX.md) | Word documents — the line-breaking rule, and how to render |
| [PPTX.md](./PPTX.md) | PowerPoint presentations — how to render, script checks; no rules yet |
| [XLSX.md](./XLSX.md) | Excel workbooks — the compounds Excel splits, and how to render |
