# Excel (.xlsx)

## Rules

### Excel splits some Thai compounds in wrapped cells, and no markup is known to stop it

Excel's own line breaker splits some compounds in a wrapped cell, mostly at the seam of their parts (`ร้อย|ละ`, `รวบ|ยอด`). The joiner that holds a word whole in Word does not work here, so choose by how the table will be read:

- **On screen, as a working file:** accept these breaks. List them in the evidence table and tell the user which words split.
- **Printed:** deliver the table as a Word document, under the rules in [DOCX.md](./DOCX.md).

Any other break inside a word still fails the file. Add no U+2060, U+200D, or U+200B to the cells: none of them prevents the break.

**Evidence** (2026-11-07; a three-sheet openpyxl workbook, wrap text on, TH Sarabun New 16 pt; breaks read from the PDF Excel exported; Excel version not recorded): 964 line breaks, 412 of them between two Thai characters, 11 inside a compound: `ร้อย|ละ` ×4, `รวบ|ยอด` ×3, `ย่อ|หน้า`, `สืบ|ทอด`, `ไร้|สาย`, `สา|ธารณภัย`. A 192-cell probe of the three characters stopped none of them, and U+2060 moved some breaks into the middle of a syllable. Run again (2026-12-27; Excel 16.0 build 20625 on Windows 11; the six words between the same filler word, eight column widths): 143 line breaks, 49 inside the six words, and the same 49 with each of the three characters at the seam; U+2060 moved none this time.

**No markup is needed for the rest:** a cell from openpyxl's default package, wrap text on, TH Sarabun New 16 pt, broke Thai between words in Excel with nothing added (2026-10-18, Microsoft 365 on Windows 11).

## Rendering

```powershell
$x = New-Object -ComObject Excel.Application; $x.Visible = $false; $x.DisplayAlerts = $false
try { $b = $x.Workbooks.Open($xlsx, 0, $true); $b.ExportAsFixedFormat(0, $pdf); $b.Close($false) }
finally { $x.Quit() }
```

The workbook opens read-only; `0` is PDF.

## Untested

- Thai problems have been met in Office files other than Word before, with no record of which format or what they were.
- Whether Excel has conditions like Word's that the default package happened to meet.
- Row heights that auto-fit too short, clipping the marks above and below a Thai line.
- Wrapping in merged cells.
