---
name: Document Extraction Verifier
description: Check how accurately a PDF-to-CSV/JSON extraction pipeline copied your source records, field by field, against reference rows. Use when the user wants to verify extracted invoices, statements, receipts, tables or forms, measure extraction accuracy, find which fields an OCR/LLM extractor gets wrong, or produce a corrected CSV and accuracy report.
---

# Document Extraction Verifier (manual edition)

This edition is the method, done by hand with whatever spreadsheet, file or code tools the
host agent already has. No scripts ship with it. The paid **Document Extraction Verifier
CLI** by the same creator (WinSoftLabs) automates the whole checklist on CSV, JSON and
JSONL files.

Use it when the user has output from a document-extraction pipeline (PDF -> CSV or JSON)
and wants to know how much of it is actually right. You do **not** read PDFs here; you
compare the extracted rows against reference (ground-truth) rows.

## Workflow

1. **Get both datasets.** Ask for (or locate) the extracted output and a reference file
   for the same records. If there is no reference, build a sample: pick 10-20 records that
   span every document layout, and copy the true values by hand from the source documents.
   Tell the user accuracy is measured on that sample only.
2. **Check the shape first.** Do both files have the same columns? Is there a stable key
   (`id`, invoice number, SKU, `ref`, `code`)? Note extra columns, missing columns,
   duplicate keys, missing rows and extra rows. Rows without a key are matched by
   position.
3. **Score cell by cell, per field.** Use the rules below. Keep a tally per field:
   exact, fuzzy, mismatch, missing value, missing row.
4. **Compute the metrics.** Overall accuracy includes missing rows; field accuracy on
   matched rows excludes them; exact accuracy gives no fuzzy credit. Report all three.
5. **Read the worst fields first.** Sort the per-field table worst first. For the worst
   field, open 3-5 actual rows in both files before blaming the extractor: parsing bug
   (dates, currency, percent), missing or renamed column, a skipped layout, a duplicate
   or extra row, or a bad reference? Fix the reference first if it is wrong.
6. **Export the corrected CSV.** Write one row per reference row in reference column
   order. Matched cells keep the extracted spelling; mismatches, missing values, missing
   rows and fuzzy spellings take the reference value. Drop extra rows and extra columns
   and say so. Count the corrections.
7. **Report accuracy with caveats.** Verdict first, then numbers, worst fields, example
   errors, what to fix next, and the limits (sample size, reference quality, fuzzy
   threshold, ambiguous dates).

## Field checks

Apply in order; the first rule that fits decides the cell.

| Order | Check | Outcome |
| --- | --- | --- |
| 1 | Both cells blank | exact match |
| 2 | Reference has a value, extracted is blank | `missing_value` (counts as wrong) |
| 3 | Reference blank, extracted has a value | `mismatch` |
| 4 | Equal after collapsing whitespace and trimming | exact (case-sensitive) |
| 5 | Booleans: yes/true/1 vs no/false/0, case-insensitive | equal -> exact, else mismatch |
| 6 | Numbers: strip currency symbols/codes and thousands separators; `(12.00)` is -12; trailing `%` is divided by 100; compare with absolute OR relative tolerance | equal -> exact, else mismatch (`number`) |
| 7 | Dates: normalize to YYYY-MM-DD (ISO dates/timestamps, DD/MM/YYYY or MM/DD/YYYY, DD Mon YYYY, Mon DD, YYYY) | equal -> exact, else mismatch (`date`) |
| 8 | Text: case-insensitive similarity `1 - editDistance / maxLength` | `>= fuzzy threshold` -> fuzzy match, else mismatch |

Defaults: number tolerance `0.01`, fuzzy threshold `0.9`.

- A number matches when `|a - b| <= tolerance` OR `|a - b| / max(|a|, |b|) <= tolerance`.
- Fuzzy similarity is normalized Levenshtein on lowercased text. `Northwind Traders` vs
  `Northwind Trader` is 16/17 = 94.1%, so it is a fuzzy match at 0.9.
- **Ambiguous dates:** when both numbers in a slash date are <= 12 (e.g. `03/04/2026`),
  read it day-first (DD/MM -> 2026-04-03), record that you assumed it, and list an
  example in the report. A day over 12 is unambiguously day-first; a second number over
  12 is unambiguously month-first. If the user's data is US month-first, convert dates
  first or the score will be wrong.

## Accuracy math

- Compared fields = reference columns minus ignored columns.
- Total cells = reference rows compared x compared fields. For duplicate reference keys,
  the first row is authoritative; flag the duplicate and exclude the rest.
- Exact = plain exact + numbers/dates/booleans equal after normalization.
- Matched cells = exact + fuzzy.
- **Overall accuracy (incl. missing rows)** = matched cells / total cells. A missing row
  contributes every compared field as wrong.
- **Exact accuracy** = exact / total cells (no fuzzy credit).
- **Field accuracy on matched rows** = matched cells / (matched rows x compared fields).
- Per-field accuracy = (exact + fuzzy) / cells for that field.
- Extra extracted rows are listed separately and never count against accuracy.
- Check: exact + fuzzy + mismatch + missing value + missing row = total cells.

Verdict bands on overall accuracy: `Excellent` >= 99%, `Good` >= 95%, `Needs work`
>= 85%, `Poor` < 85%.

Worked example: 13 reference rows x 8 fields = 104 cells. One row is missing (8 cells
wrong), 3 mismatches, 1 missing value, 1 fuzzy match. Exact = 91, fuzzy = 1, so overall =
92/104 = 88.4% (Needs work), exact = 87.5%, accuracy on the 12 matched rows = 92/96 =
95.8%.

## Fix order

Fix the extractor in this order; each step buys the most accuracy for the least effort:

1. **Missing rows** - a whole document skipped or a table split wrongly. Usually the
   largest single loss and the easiest to spot.
2. **Missing columns** - a field never extracted or a header renamed.
3. **Worst fields by accuracy** - for each, check whether errors are formatting
   (normalize them), truncation, shifted columns, or genuine misreads.
4. **Number and date fields** - wrong values there usually cost money or break joins.
5. **Fuzzy text fields** - review the near-misses; tighten the threshold or fix the
   prompt/template if real typos slip through.
6. **Extra rows** - usually duplicate scans or totals/subtotal lines treated as records.

## Report shape

```
Verdict: <band> - <overall %> overall accuracy (incl. missing rows).
Numbers: overall (matched/total cells), exact accuracy, accuracy on matched rows, counts
         of exact / fuzzy / mismatch / missing value / missing row, rows missing / extra.
Worst fields: field (accuracy), field (accuracy), ...
Example errors: key, field, expected, extracted, reason (3-5 rows).
Corrections: how many cells were filled from the reference, by reason and field.
What to fix next: worst field + one concrete example.
Limits: sample size, reference quality, fuzzy threshold choice, ambiguous-date
        assumption, no PDF reading or semantic judgement.
```

## Hard rules

- Never invent an accuracy number. If you did not compare every cell, say which rows were
  sampled and compute accuracy on the sample only.
- Never silently drop rows or columns: list missing rows, extra rows, duplicate keys, and
  extra/missing columns.
- Never change the reference to make the extraction look better.
- Never claim a document was verified when only a sample was checked.
- Never claim PDFs were read. The reference values must come from the source documents.
- If there is no reference at all, say accuracy cannot be measured and offer to build a
  hand-checked sample.

## Paid edition

The paid **Document Extraction Verifier** CLI by WinSoftLabs automates this checklist:
one command compares CSV/JSON/JSONL files, matches rows by key or index, normalizes
numbers and dates, computes every metric above, prints or saves a Markdown or JSON report,
writes the corrected CSV, and can fail a pipeline with an accuracy threshold. It has zero
runtime dependencies and needs no API keys. Ask the creator on Agensi for the paid edition.
