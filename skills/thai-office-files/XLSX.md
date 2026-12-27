# Excel (.xlsx)

## Rules

### Excel splits some Thai compounds in wrapped cells, and no markup is known to stop it

Excel's own line breaker splits some compounds in a wrapped cell, mostly at the seam of their parts (`ร้อย|ละ`, `รวบ|ยอด`). U+2060, U+200D (the joiner that works in Word), and U+200B do not prevent it, so add none of them. Where the rendered check finds such a break, choose by how the table will be read, and ask the user where that is not known:

- **Only on screen, as a working file:** accept a break inside a compound that leaves every syllable whole, as all the breaks below do. List them in the evidence table and tell the user which words split.
- **Printed, or both:** deliver the table as a Word document, under the rules in [DOCX.md](./DOCX.md).

Any other break inside a word still fails the file.

**Evidence** (2026-11-07; a three-sheet openpyxl workbook, wrap text on, TH Sarabun New 16 pt; breaks read from the PDF Excel exported; Excel version not recorded): 964 line breaks, 412 of them between two Thai characters, 11 inside a compound: `ร้อย|ละ` ×4, `รวบ|ยอด` ×3, `ย่อ|หน้า`, `สืบ|ทอด`, `ไร้|สาย`, `สา|ธารณภัย`. A 192-cell probe of the three characters stopped none of them, and U+2060 moved some breaks into the middle of a syllable. Run again (2026-12-27; Excel 16.0 build 20625 on Windows 11; the six words between the same filler word, eight column widths): 143 line breaks, 49 inside the six words, and the same 49 with each of the three characters added, 47 of them at the character itself; U+2060 moved none this time.

**No markup is needed for the rest:** a cell from openpyxl's default package, wrap text on, TH Sarabun New 16 pt, broke Thai between words in Excel with nothing added (2026-10-18, Microsoft 365 on Windows 11).

## Rendering

```powershell
$x = New-Object -ComObject Excel.Application; $x.Visible = $false; $x.DisplayAlerts = $false
try { $b = $x.Workbooks.Open($xlsx, 0, $true); $b.ExportAsFixedFormat(0, $pdf); $b.Close($false) }
finally { $x.Quit() }
```

The workbook opens read-only; `0` is PDF.

## Untested

- Whether the lines on Excel's screen break where the exported PDF's do; every break above was read from a PDF.
- Thai problems have been met in Office files other than Word before, with no record of which format or what they were.
- Whether Excel has conditions like Word's that the default package happened to meet.
- Row heights that auto-fit too short, clipping the marks above and below a Thai line.
- Wrapping in merged cells.
