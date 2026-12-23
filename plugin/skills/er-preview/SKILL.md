---
name: er-preview
description: "Test an Electronic Reporting format without D365 with d365fo-er preview: evaluate its bindings over made-up or given test data and write the output file (Word document, Excel workbook, PDF, XML, JSON or text). Covers the test data file, what the result reports (issues, empty lists, controls not written) and where it can differ from ER. Use when the user wants to see, try or check the output or layout of an ER format, Word template or Excel template before importing it, or to test a format's formulas with values."
applies_when: "User intent mentions a preview, test output, sample output, test data or trial run of an ER format, checking an ER Word or Excel layout or template without D365, or what a format writes for given values."
---

# Test output of a format: `preview`

> **Load the `d365fo-er` skill first** (setup, rules, command table). Never hand-edit
> ER XML: every change goes through a `d365fo-er` command.

```
d365fo-er preview <file> [--data <data.json>] [--rows <n>] [--model <file|id|name>]
                         [--language <id>] [--pdf on|off] [--max-issues <n>] [--out <folder>]
```

It evaluates the bindings of an export format and writes the files that the format
makes. It needs no D365 and changes nothing in the configuration.

## Steps

1. Run `preview <file>`. It makes up a value for each field that the format reads, writes
   the output, and saves the values as `<configuration>.data.json` next to it.
2. Open the output, and read `issues`, `emptyLists` and `controlsNotWritten` (below).
3. Edit the data file for the cases that matter (a long name, no lines, a credit note, a
   zero amount), and run again with `--data <data.json>`. Output files are replaced; an
   existing data file is not (`FILE_EXISTS`: use it with `--data`, or move it).

- `--model`: the data model's file. Without it, the index gives the model that the format
  names. With neither, types come from the format's formulas, and `warnings` says so.
- `--rows` (default 3, at most 1000): records in a made-up list. A list in a list has at most 2.
- `--language` (default `en-us`): language of labels, numbers and dates, when the format does
  not set the language or culture of the file itself.
- `--pdf on`: also converts the Word and Excel files to PDF, with the Microsoft Office of the
  computer (Windows), or with LibreOffice. PDF forms do not need it: they are always written.
- `--out`: the folder. Default: the output folder of the workspace, else the format's folder.

## The data file

One JSON object with the data sources that the format gets from outside: the data model,
user parameters, and tables or classes. (A user parameter with a default formula is not
written there; add it to give another value.) Calculated fields, group-bys, joins, containers and
enums are not in it: `preview` evaluates them.

```json
{ "model": { "Id": "INV-1", "Date": "2026-01-15", "Kind": "Credit", "Total": 1234.56,
             "Lines": [ { "Item": "Bolt", "Amount": 10 }, { "Item": "Nut", "Amount": 5 } ] },
  "ReportLanguage": "sv" }
```

- An enum is the name of its value; a picture or other container is base64 text. A field
  that is left out is empty. A value that does not fit its type is refused (`INVALID_DATA`).
- Made-up values: a field that a formula compares with a constant (`Group = "X"`) gets that
  constant, so filters find records. Other texts are the field's name. Booleans are true.
- Do not put real customer data in a data file that goes into a repository.

## The result

| Field | Meaning |
|---|---|
| `outputs` | The files written. For Word also `controlsFilled`, `controlsNotWritten` and `emptySections`; for Excel `sheets`, `cellsFilled` and the three below |
| `pages` | Excel: how many pages each `Page` element has |
| `fieldsFilled`, `fieldsInTemplate`, `filesMerged`, `pageCount` | PDF forms: how much is filled in, and how many files a PDF Merger made into one |
| `longerThanField` | PDF forms: texts with more characters than the field takes. The end is not shown |
| `convertedBy`, `from` | A PDF made with `--pdf on`: the program, and the Word or Excel file. `pdf` on a Word or Excel file says that ER converts it, and `--pdf on` was not given |
| `notInTemplate` | Ranges and cells of the format for which the Excel template has no name, text box or picture, and fields that the PDF form does not have: **their values are lost** |
| `emptyRanges`, `rangesNotEnabled` | Excel ranges whose list has no records, or whose Enabled is false: their rows are hidden |
| `controlsNotWritten` | Content controls whose element the format does not write: it has no such cell, or the cell has no binding or is not enabled. **They print the text of the template**, so look for sample text in them |
| `issues` | Formulas that failed, with the element and the formula. The value is left empty and the file is still written |
| `notEnabled` | Elements whose Enabled is false with this data |
| `emptyLists` | Lists with no records: check the filter, or add records to the data |
| `firstRecordUsed` | Lists that a formula reads outside a repeat of the list; the first record was used. Often intended (header fields), else a wrong binding |

Issue codes: `DIVISION_BY_ZERO`, `NO_CASE`, `INDEX_OUT_OF_RANGE`, `NOT_A_DATE`, `BAD_FORMAT`,
`BAD_PATTERN`, `OVERFLOW` (ER also stops or fails on these, with such data);
`UNKNOWN_PATH`, `SYNTAX_ERROR`, `UNKNOWN_FUNCTION`, `TOO_DEEP` (a fault in the format);
`NOT_COLLECTED` (`SUMIF`, `COUNTIF` or `COLLECTEDLIST` in a file that does not collect its
output: ER gives 0); `NOT_SUPPORTED` (the preview cannot do it), `NO_FILE` (nothing was enabled),
`BAR_CODE` (the text cannot be a bar code of that type), `NO_SHEET` (no sheet of the workbook is enabled), `NOT_A_PICTURE` (the data of a picture is not an image),
`TOO_MANY_SHEETS` (a sheet repeats more than 50 times: the first 50 are written), `LONGER_THAN_PAGE`
(one record of a `Page` element does not fit on a page), `NOT_CONVERTED` (`--pdf on`: Office is
missing or failed; the Word or Excel file is there), `NO_FIELD_NAME` (a PDF field with no name: ER stops).
Error codes: `NOT_A_FORMAT`, `NO_FORMAT_MAPPING`, `NOT_SUPPORTED`, `NO_TEMPLATE`,
`INVALID_TEMPLATE`, `INVALID_DATA`, `NOT_A_DATA_MODEL`, `FILE_EXISTS`, `TOO_LARGE`.

## Limits: say these to the user

- **It is not the ER engine.** It follows Microsoft's documentation of the functions; where
  that is silent, it makes a choice (listed in `docs/er-xml/preview.md` of the repository).
  A good preview does not replace a test in D365.
- Import formats are refused. Validation rules are not run.
- PDF: the program that shows a form draws its texts, so fonts can differ from ER's file. The
  converter of ER is another one than Office, and the ER destination can set another page
  orientation. Check fonts and page breaks in D365. A template with
  features of PDF 1.5 or later can fail in ER ("Cannot handle iref streams") and work here: save
  it for an earlier Acrobat version. Not written: pictures in PDF fields, and
  check box groups.
- Excel: open the file in Excel, which calculates the formulas; other viewers can show them
  empty. What ER does with a range that has no records is not documented, so check that case
  in D365.
- Excel pages: where a `Page` element ends its pages is computed from the paper, margins and row
  heights, and can be a row off. To test page totals, use `--rows` with enough records.
- Excel sheets that repeat for a list are named `Sheet (2)`, `Sheet (3)`. That is a guess: check
  the names in D365 before a formula or another system depends on them.
- The model mapping is not used: the data is what the mapping would give.
- Formulas are read from their text. If the stored tree says something else, ER runs the
  tree: run `formula check` too.
