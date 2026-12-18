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
3. **One break inside a word fails the file.** Trace it to its cause with the format's rules, fix the cause rather than the line, and render again.

Some breaks are inside a word by their characters alone: a line that ends on a leading vowel (`เ แ โ ใ ไ`) or on `ั`, and a next line that starts with a following vowel, a tone mark, or `ๆ`. Every other break is read — `สื่|อสาร` and `เด็|ดขาด` pass the character test and are still split.

**Look at the pages in this order, cheapest first.** A deck rebuilt twenty times and read back page by page each time cost over a hundred million tokens; the same loop sent to sub-agents cost under half that.

1. **Script checks first**, on the exported PDF and the file, with no page opened as an image. Where the format's file lists script checks, those are the ones; where it lists none, the checks are the overflow, font and stray-English questions applied to what the file holds. Fix what they report and render again before looking at any page.
2. **One contact sheet of all pages**, about 1600 px wide, not one image per page. It answers whether the layout holds: overflow, a blank or crowded page, a wrong font, a misplaced element. Build it from the PDF, with `cols` 3 for slides and 4 for portrait pages:

   ```python
   import fitz
   from PIL import Image, ImageDraw
   cols, width = 3, 1600
   doc = fitz.open(pdf)
   cell = width // cols
   tiles = []
   for n, page in enumerate(doc, 1):
       z = cell / page.rect.width
       pix = page.get_pixmap(matrix=fitz.Matrix(z, z))
       tile = Image.frombytes("RGB", (pix.width, pix.height), pix.samples)
       ImageDraw.Draw(tile).text((6, 4), str(n), fill="red")
       tiles.append(tile)
   h = max(t.height for t in tiles)
   sheet = Image.new("RGB", (width, -(-len(tiles) // cols) * h), "white")
   for i, t in enumerate(tiles):
       sheet.paste(t, (i % cols * cell, i // cols * h))
   sheet.save(out)
   ```

3. **A suspect break is judged on that one page, at full resolution, or on a crop of it** — not by reopening every page. At 1600 px a contact sheet is too coarse to show whether `สื่|อสาร` is split. Write step 2's evidence table from the line ends the PDF's text gives, and open an image only for a break that looks wrong: `page.get_pixmap(matrix=fitz.Matrix(2, 2), clip=rect)` renders the crop.

**From about the fourth render–look–fix pass, the looking moves to a sub-agent with a fresh context, where the agent can start one**, with this skill loaded and a checklist: the format's script checks, the contact-sheet questions above, and step 2's evidence table. It writes the page images and the evidence table beside the file and reports pass or fail per checklist item, each failure with its page. The first three passes run in the building run, in the order above. The run that built the file opens the evidence table before it accepts a report: a table short of step 2's count is a check that did not run, whatever the report says. Page images read in the building run would stay in its context for every turn after.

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
| [XLSX.md](./XLSX.md) | Excel workbooks — how to render; no rules yet |
