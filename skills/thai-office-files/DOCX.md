# Word (.docx)

## Rules

### Word breaks Thai into words only when two conditions both hold

1. **The Thai text carries the complex-script flag `<w:cs/>`.** Set it once in the document defaults — `<w:docDefaults><w:rPrDefault><w:rPr>` in `styles.xml` — or in the `Normal` style, and every run inherits it; setting it on each Thai run works the same. Text that is not Thai then needs the flag taken off again: see the next rule.
2. **`settings.xml` carries a `<w:compat>` element** holding a compatibility mode of 14 or 15, or `<w:applyBreakingRules/>`. As Word writes it:

   ```xml
   <w:compat><w:compatSetting w:name="compatibilityMode" w:uri="http://schemas.microsoft.com/office/word" w:val="15"/></w:compat>
   ```

   A package with no `settings.xml`, or with no `<w:compat>` in it, opens in compatibility mode 12.

With either missing, Word reads a stretch of Thai with no spaces as one long word. It ends the line at the last space it found — leaving that line short — and then breaks the long "word" wherever the right margin falls, inside a word: `สื่|อสาร`, `การวั|ด`. The forced lines reach the margin like well-broken ones, so line length cannot tell them apart; the line ends can. Under Thai distributed alignment the short line is then stretched to the margin, which is the symptom people see first.

**What the usual tools give by default:**

| Built with | `<w:cs/>` | `<w:compat>` | Thai breaks |
|---|---|---|---|
| Word itself | on Thai runs only, with `w:bidi="th-TH"` in the defaults | mode 15 | between words |
| python-docx | absent | mode 14 | inside words — add `<w:cs/>` and `w:bidi="th-TH"` to the document defaults, and `<w:cs w:val="0"/>` to every run that is not Thai |
| docx-js 9.15 | absent | mode 15 | inside words — add the same as for python-docx; docx-js has no option for `<w:cs/>`, so patch `styles.xml` and `document.xml` after packing |
| Hand-written OOXML | whatever was written | whatever was written | between words only with both |

**Evidence** (2026-10-18; Microsoft 365 Word on Windows 11; TH Sarabun New 16 pt; one long paragraph; breaks read from the exported PDF):

- Twelve packages without `settings.xml` — runs bare, with fonts, or with `<w:cs/>`; language set East-Asian or bidi; left or Thai distributed — all broke inside words. Word reported them, and one with only `<w:applyBreakingRules/>`, as compatibility mode 12 (`Document.CompatibilityMode`).
- `<w:cs/>` alone, and `<w:compat>` alone (mode 15, `applyBreakingRules`, or both), broke inside words; both together broke between words in all six combinations tried.
- From a document Word made itself, each of its 14 `settings.xml` elements was removed in turn: only removing `<w:compat>` broke inside words. Keeping one child of `<w:compat>` at a time: `compatibilityMode` alone and `applyBreakingRules` alone each sufficed; none of the other five did.
- `<w:cs/>` in `docDefaults`, or in the `Normal` style, with bare runs, broke between words like `<w:cs/>` on each run.
- python-docx's default package (mode 14): inside words without `<w:cs/>`, between words with it.
- docx-js 9.15 (2026-10-28), one unspaced paragraph, default font set to TH Sarabun New, which docx-js writes into the complex-script slot too: as packed, seven of nine line ends fell inside a word (`โดยใ|ช้`, `อาจา|รย์`, `ศึ|กษา`); with only `<w:cs/>` appended to the `docDefaults` run properties, all nine fell between words (`โดย|ใช้`, `กับ|อาจารย์`).

Why this is checked on the page rather than in the markup: [ADR 0021](../../docs/adr/0021-a-thai-file-is-checked-on-the-page.md).

### Text that is not Thai takes the flag off with `<w:cs w:val="0"/>`

`<w:cs/>` tells Word a run is complex script, and Word then takes that run's language from the `w:bidi` attribute of `<w:lang>`, not from `w:val` — as it takes its font from `w:rFonts w:cs` and its size from `w:szCs`. Inherited from the defaults, the flag covers the English in the file as well, so every English word is spell-checked in the bidi language. Under `th-TH`, Word's Thai checker puts the red underline under every English word, spelled right or wrong. Under `ar-SA`, which python-docx writes, a machine without Arabic proofing checks no English at all.

So, beside condition 1:

- The document defaults carry `<w:lang w:val="en-US" w:bidi="th-TH"/>` next to `<w:cs/>`.
- Each paragraph is split into runs by script — a run of Thai characters (U+0E00–U+0E7F), a run of everything else — and every run that is not Thai carries `<w:cs w:val="0"/>`:

  ```xml
  <w:r><w:t>การทบทวนด้วย</w:t></w:r>
  <w:r><w:rPr><w:cs w:val="0"/></w:rPr><w:t xml:space="preserve">spaced repetition </w:t></w:r>
  ```

A run with the flag off takes its font from `w:ascii` and `w:hAnsi`, and its size and bold from `<w:sz/>` and `<w:b/>`; set both slots where the English should match the Thai.

Word's own files do the inverse: `<w:cs/>` on the Thai runs only, none in the defaults. That breaks and proofs the same, but there a Thai run that misses its flag breaks inside words, which only the page check catches; with the flag in the defaults, a missed split costs only the English spell check.

**Evidence** (2026-12-05; Microsoft 365 Word 16.0.20625 on Windows 11; python-docx files in TH Sarabun New 16 pt — four Thai paragraphs with English inside, at four right indents, and one English paragraph; language read as `Range.LanguageID` and flags as `Range.SpellingErrors` through Word COM, the file opened read-write with `SpellingChecked` reset, since opened read-only Word reported no errors even in a control file of misspelled English; breaks read from the exported PDF):

- A control paragraph of English with five misspelled words: in `en-US` without the flag, 5 of 5 flagged; with `<w:cs/>` in the defaults and `w:bidi="th-TH"`, 7 of 7 words flagged, `spaced` and `on` among them; with python-docx's `ar-SA`, none — this machine has no Arabic dictionary.
- `<w:cs/>` in the defaults with python-docx's language: every word 1025 (Arabic). Adding `<w:cs w:val="0"/>` on the runs that are not Thai: English 1033, Thai still 1025; with `w:bidi="th-TH"` as well, Thai 1054 and no flags.
- `<w:cs/>` on the Thai runs only, `w:bidi="th-TH"` in the defaults: the same languages, no flags.
- Every file with `<w:cs/>` reaching the Thai — in the defaults, with or without `w:val="0"` on the other runs, or on the Thai runs only — put its 21 Thai line ends at the same places, all between words (`ด้วย|อัลกอริทึม`, `ภายใน|บุคคล`, `ผู้วิจัย|คาดว่า`). Without `<w:cs/>`, the same text broke inside words (`อัลก|อริทึม`, `สามา|รถ`, `สาธารณ|สุข`).
- A Thai–English–Thai paragraph typed into Word through COM and saved by Word: `<w:cs/>` on the two Thai runs, none on the English one, `w:bidi="th-TH"` in the defaults.
- `w:bidi="en-US"` with `<w:cs/>` in the defaults and no split: also no flags, but Word then tags the Thai text as English (1033) — not adopted.

### Word's own word list splits some words; U+200D inside the word holds it whole

With both conditions above met, Word still breaks where its Thai word list puts a boundary inside a word: names and Pali–Sanskrit compounds (`กาญจนา|ภิเษก`, `ทุติย|ภูมิ`), and compounds at the seam of their parts (`ความพึง|พอใจ`, `แต่|ละ`, `หัว|เรื่อง`). Every other line end in the same file falls between words, so this is the word list, not the file's settings. Put U+200D (zero width joiner) between the parts of each word that split — in the source the file is rendered from, at every occurrence of that word — and render again, since a line end moved off one word can land on another.

**Evidence** (2026-10-29; Microsoft 365 Word on Windows 11; TH Sarabun New; a nine-page docx-js file with `<w:cs/>` in the document defaults and mode 15; breaks read from the exported PDF): 41 line ends read, 5 inside a word, all at a word-list seam in the words above. With U+200D in those five words (14 occurrences), 41 line ends all fell between words; each of the five moved whole to the next line, and at 200 dpi the joiner showed no glyph, box, or gap.

## Rendering

```powershell
$w = New-Object -ComObject Word.Application; $w.Visible = $false; $w.DisplayAlerts = 0
try { $d = $w.Documents.Open($docx, $false, $true); $d.ExportAsFixedFormat($pdf, 17); $d.Close($false) }
finally { $w.Quit() }
```

`17` is PDF. The document opens read-only, so the export never alters the file being checked.

## Untested

- The Thai font has to sit in the complex-script slot, `<w:rFonts w:cs="…"/>` — python-docx's `font.name` sets only `ascii` and `hAnsi`.
- Bold and size need their complex-script twins, `<w:bCs/>` and `<w:szCs/>`, to reach Thai text.
- Exact line spacing clips the marks above and below a Thai line.
- Word for Mac, and Word versions other than the one above.
- Word's Find matches a word that carries U+200D when the search is typed without it.
- A long unspaced Thai cell in a fixed-width table pushes the table past the margin — seen in a docx-js file without `<w:cs/>`; not tested with it.
- On a machine with Arabic proofing, English under `<w:cs/>` and python-docx's `ar-SA` is flagged word by word, as under `th-TH`.
- The red underline on screen matches the `SpellingErrors` count of the evidence above — counted through COM, not looked at.
