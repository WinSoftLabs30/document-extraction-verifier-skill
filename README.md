# Document Extraction Verifier — manual edition

[![skills.sh](https://skills.sh/b/WinSoftLabs30/document-extraction-verifier-skill)](https://skills.sh/WinSoftLabs30/document-extraction-verifier-skill)

Free agent skill. Check how accurately a PDF-to-CSV or PDF-to-JSON extraction pipeline
copied your source records, field by field, against reference rows you already trust.

You hand an OCR or LLM extractor a stack of invoices and get a CSV back. Looks fine at a
glance. Then an accountant finds a wrong amount, a date that shifted a month, a whole
invoice that never made it into the file. This skill turns your agent into the reviewer
that catches those before anyone else does.

It does not read PDFs and does not run your extractor. It compares what came out against
what the documents actually say.

## What it does

1. Gets the extracted file and a reference file (or helps you build a hand-checked sample
   of 10-20 records across every layout when there is no reference yet).
2. Checks the shape first: columns, key column, missing or extra columns, duplicate keys,
   missing rows, extra rows.
3. Scores every cell with a fixed order of rules:
   - both blank = match; reference has a value and extracted is blank = missing value;
   - text equal after whitespace cleanup = exact;
   - booleans (`yes`/`true`/`1`, `no`/`false`/`0`);
   - numbers with currency symbols, thousands separators, `(12.00)` negatives and trailing
     `%` handled, compared with absolute or relative tolerance (default 0.01);
   - dates normalized to `YYYY-MM-DD` (ISO and timestamps, slash dates, `DD Mon YYYY`,
     `Mon DD, YYYY`), with ambiguous slash dates assumed day-first and flagged;
   - text similarity via normalized Levenshtein, with a fuzzy threshold (default 0.9).
4. Computes three accuracies: overall including missing rows, exact with no fuzzy credit,
   and field accuracy on matched rows. Also counts exact, fuzzy, mismatch, missing value,
   missing row, and tracks extra rows separately.
5. Sorts the per-field table worst first, then opens the worst rows to see whether the
   problem is formatting, a skipped layout, a renamed column or a bad reference.
6. Writes a corrected CSV: reference rows in reference column order, reference values
   filled in for mismatches, missing values, missing rows and fuzzy spellings, extra rows
   dropped and reported, corrections counted.
7. Reports verdict first (`Excellent` 99%+, `Good` 95%+, `Needs work` 85%+, `Poor` below
   85%), then numbers, worst fields, example errors, fix order and honest limits.

## Fix order built in

Missing rows first, then missing columns, then the worst fields by accuracy, then number
and date fields, then fuzzy text fields, then extra rows.

## Install

```
npx skills add WinSoftLabs30/document-extraction-verifier-skill
```

Or copy `SKILL.md` into your agent's skills folder.

## Honest limits

- It is a manual method: your agent reads the files and scores them, so the quality of
  the arithmetic depends on the agent following the rules. For repeatable numbers on
  large files, use the paid CLI edition.
- Accuracy can only be as good as the reference file.
- Fuzzy matching is a threshold choice: too low hides real typos, too high flags harmless
  wording differences.
- Ambiguous slash dates are assumed day-first (DD/MM); US month-first data must be
  normalized first.
- Cell-level comparison, not a semantic check.

## Paid edition

The paid **Document Extraction Verifier** by the same creator, WinSoftLabs ([Agensi listing](https://www.agensi.io/r/WINSOFTLABS30?to=/skills/pdf-to-csv-accuracy-check-find-every-wrong-cell)), adds the
one-command CLI: CSV, JSON array and JSONL input, row matching by key or index, Markdown
and JSON reports, corrected CSV export, an accuracy threshold for CI gates, and a test
suite. Zero runtime dependencies, no API keys. Available on Agensi from the same creator.

## License

MIT No Attribution — see `LICENSE`. Copyright 2026 WinSoftLabs.
