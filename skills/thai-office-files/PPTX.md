# PowerPoint (.pptx)

## Rules

None yet. A file is finished on its rendered check alone.

**Tested, and needing nothing:** a text box from python-pptx's default package, word wrap on, TH Sarabun New 28 pt, broke Thai between words in PowerPoint with no added markup (2026-10-18, Microsoft 365 on Windows 11).

## Rendering

```powershell
$p = New-Object -ComObject PowerPoint.Application
try { $x = $p.Presentations.Open($pptx, $true, $false, $false); $x.SaveAs($pdf, 32); $x.Close() }
finally { $p.Quit() }
```

The arguments open it read-only and without a window; `32` is PDF.

## Script checks

These are the first look of the rendered check, run before any page is opened as an image. They are measurements to take, not rules: none has been run against a Thai deck here, so no threshold is set.

- **Text overflow.** Read each shape's box from python-pptx (`left`, `top`, `width`, `height`, in EMU; 12700 EMU is one point) and each text line's box from the PDF (`page.get_text("dict")`, in points). A line whose box ends below its shape's bottom, or outside the page, overflows. For each shape whose body properties carry `normAutofit`, report its `fontScale` and `lnSpcReduction` where it has them, and the `size` the PDF gives its spans: that size is what PowerPoint chose, and the PDF is where it is measured.
- **Font.** For each span of the PDF that holds Thai characters (U+0E00 to U+0E7F), report its `font` from `get_text("dict")`, with the subset prefix an embedded font carries (`ABCDEF+`) removed, beside the font the deck was built in. Latin spans are left out: they use the Latin typeface on purpose. Report a Thai span whose name differs and look at that page; that the difference means a replaced font is untested (below).
- **An English term left on a Thai slide.** Extract each slide's text and list every Latin-letter word, with its slide, against the terms the deck means to keep in English. Anything else is a translation left undone. Compare words only: extracted Thai text misreports `ำ`.

## Untested

- Thai problems have been met in Office files other than Word before, with no record of which format or what they were.
- Whether PowerPoint has conditions like Word's that the default package happened to meet.
- Text that overflows a fixed box, or is shrunk by autofit, given the extra height Thai's stacked marks take.
- A Thai font missing on the machine that presents the file, and what replaces it.
- Whether the name PowerPoint's PDF gives a Thai font matches the name the deck was built in, or is written another way (`THSarabunNew` for `TH Sarabun New`), and whether a replaced font shows as a different name there.
- Whether PowerPoint writes `fontScale` and `lnSpcReduction` on `normAutofit` only when it saves, so that a file built by python-pptx has none until it is saved in PowerPoint. The export above opens the file read-only and saves nothing.
