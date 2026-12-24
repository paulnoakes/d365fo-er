---
name: er-mockup
description: "Make an Electronic Reporting document from a mockup: read a PDF of the wanted document with d365fo-er mockup, write a layout file, generate the data model, model mapping and Word format with the same look (scaffold format --type word --layout), and compare the result with the mockup. Covers the steps, the layout file (page, header, footer, tables, repeating rows, fields, formulas, pictures, bar codes and QR codes, another header on the first page, a list inside a list) and its error codes. Use when the user gives a mockup, sample, old report or PDF and wants an ER format that looks like it, or wants to change the layout of such a format."
metadata:
  applies_when: "User intent mentions a mockup, sample document, example PDF or existing report to recreate as an ER format, a pixel-exact or branded ER document layout, a logo or fixed page header and footer in an ER Word format, or a layout file for scaffold format."
---

# From a mockup to an ER format

> **Load the `d365fo-er` skill first** (setup, rules, command table), and
> **er-scaffolding** for the model and the mapping. Never hand-edit ER XML: every change
> goes through a `d365fo-er` command.

The result is three files to import: a data model, a model mapping and a Word format (that
gives a PDF). The look comes from a **layout file**, so it can be made again and changed.

## Steps

1. **Ask what the mockup cannot tell**, all in one go: which document it is in D365 (it
   decides the data and the print management document type), the ER provider's name and
   Internet address, and where the files go if the output folder is not set.
2. **Look at the page and read it.** Open the PDF as a picture, then run
   `d365fo-er mockup <file.pdf> --out <folder>`: it gives the texts, lines, boxes and
   fonts with their places in points, and saves the logo. For a scan (`NO_TEXT`), work from
   the picture.
3. **Sort each text**: a fixed text, a value from D365, or a label that depends on data
   ("Invoice" or "Credit note", a currency code). Tell the user what you guessed. Things that
   the mockup shows as fixed but that belong to the company (address, bank account, VAT number)
   are better as fields.
4. **Data model** (`scaffold model`): a small one, with only the fields of the document: a
   record for the header, a list for the lines, a record for the totals.
5. **Model mapping** (`scaffold mapping`): for a document that D365 prints with a report, use its report data
   provider (`"object": ..., "rdp": true`) as Microsoft's mapping for that document does (`find
   datasource`). It is slow to type (a few seconds for each table), so run it in the background and go on
   with the layout.
6. **Layout file** (below), then the format:

   ```
   d365fo-er scaffold format --type word --layout <layout.json> --model <model file> --pdf on
             --document-type <type> --name <name> --provider <p> --provider-url <url> --placeholders off
   ```
7. **Compare.** `preview <format file> --data <data.json> --pdf on`, then
   `mockup <mockup.pdf> --compare <preview.pdf>`. Change the layout and make the format again until
   only the sample texts are left in `notFound`. Look at the picture too. Preview also: many
   lines (several pages), long texts, and empty optional fields (a label must not stand alone).
   Give each new try its own `--out` folder: each one has new IDs, and only the last one is to import.
8. **`validate`** the three files, and tell the user to import the model, the mapping, then
   the format, and to print real documents: one with VAT, one of several pages, a credit note.

**After the first import**, do not import a newly scaffolded format: it has other IDs. Make the
format again from the changed layout only for its .docx, and put that in the imported format
with `modify` (`"template"`, and `elements`, `bindings` and `remove` for the cells that are new or gone): **er-modify**.

## The layout file

All sizes are in **points** (1/72 inch), as `mockup` gives them.

```json
{ "page": { "size": "A4", "margins": { "top": 150, "bottom": 90, "left": 34, "right": 34, "header": 28, "footer": 28 } },
  "font": "Arial", "size": 10.5,
  "styles": { "small": { "size": 8, "color": "3A5066", "line": 9.5 } },
  "formulas": { "NetLabel": "\"Net total (\" & model.Totals.Currency & \")\"",
                "OrPhone": "IF(model.Company.Phone <> \"\", \" or \" & model.Company.Phone, \"\")" },
  "header": [
    { "columns": [ 260, 90, 80, 97 ], "padding": 5, "rows": [
      { "height": 30, "exact": true, "valign": "bottom", "cells": [
        { "rows": 3, "valign": "top", "borders": { "bottom": 1.5 }, "paragraphs": [ { "text": "{Header.Customer}", "bold": true }, "{Header.Address}" ] },
        "Page", "{page} of {pages}",
        { "rows": 3, "valign": "top", "borders": { "bottom": 1.5 }, "picture": "logo.png", "width": 87, "height": 60 } ] },
      { "height": 16, "cells": [ "Invoice date", "{Header.Date:dd/MM/yyyy}" ] },
      { "height": 30, "borders": { "bottom": 1.5 }, "cells": [ "Invoice number", "{Header.Number}" ] } ] } ],
  "body": [
    { "columns": [ 367, 60, 100 ], "padding": 5, "rows": [
      { "header": true, "bold": true, "cells": [ "Description", "Qty", { "text": "Amount", "align": "right" } ] },
      { "list": "Lines", "cells": [ "{Lines.Text}", "{Lines.Qty:0}", { "text": "{Lines.Amount}", "align": "right" } ] },
      { "borders": { "top": 0.5 }, "cells": [ { "text": "{NetLabel}", "columns": 2 }, { "text": "{Totals.Net}", "align": "right" } ] } ] } ],
  "footer": [
    { "text": [ "Questions? ", { "text": "accounts@contoso.com", "color": "0A5C50" }, "{OrPhone}" ], "before": 4 },
    { "text": "Bank:\t{Company.Bank}\nIBAN:\t{Company.IBAN}", "tabs": [ 60 ], "style": "small" } ] }
```

- **`page`**: `size` is `A4`, `Letter` or `[width, height]`; `landscape: true`. The margins `top` and
  `bottom` are where the body starts and ends; `header` and `footer` are the distance of the page header
  and footer from the edge of the page.
- **`header`, `body`, `footer`** are lists of blocks: a table (`columns` and `rows`), a paragraph (a
  text, or an object with `text` or `picture`), or `{ "space": 12 }`. The header and footer are on each page.
- **`firstHeader`, `firstFooter`**: what the first page has in place of `header` and `footer`; `[]` for nothing. With only
  one of them, the first page has the other one of all pages. The body starts under the header when that is higher than `top`.
- **Fields** are `{path}` from the root record, for example `{Header.Number}`. A date or number can have a
  format: `{Header.Date:dd/MM/yyyy}`, `{Lines.Amount:#,##0.00}`. Give a date a format: without it, it
  prints in the format of the language that runs. `{page}` and `{pages}` are the page numbers. `{{` and `}}`
  are the characters. `\t` goes to the next tab stop, and `\n` starts a new line.
- **`formulas`** are ER formulas with a name, used as `{Name}`: labels that depend on data, text that is
  only there when a field has a value, booleans and enums (`NEEDS_FORMULA`).
- **Table**: `columns` are the widths, and `indent` the distance from the left margin. `padding` is the space inside the
  cells, left and right (or `{ "top": .., "left": .. }`), 5.4 if not given.
- **Row**: `cells`, `height` (at least; `exact: true` cuts what does not fit), `header: true` (again on each page),
  `list` (once for each record of a list, only in the body; rows next to each other with the same
  list repeat together). **A list inside a list**: put rows with `"list": "Lines.Serials"` between or under the rows with
  `"list": "Lines"`. They repeat for each record of the inner list, and can also show fields of the outer one (`{Lines.Item}`).
  They are a table inside the row, so a cell with `rows` cannot go from one list into the other. With no inner records there are no inner rows. Missing cells at the end are one empty cell.
- **Cell**: a text, `null`, a list of text parts, or an object with `text`, `picture` (with `width` and
  `height`; the path is from the layout file) or `paragraphs`; `columns` and `rows` (how many it takes: leave it out of the
  rows below), `valign` (`top`, `center`, `bottom`), `fill`, `padding`.
- **Bar code**: `{ "barcode": "{Header.Number}", "type": "code128", "width": 150, "height": 30 }`, as a block, a cell or in
  `paragraphs`. `barcode` is one field or formula that gives text; put a payment text for a QR code together in `formulas`. `type`: `qr`,
  `code128`, `code39`, `code93`, `ean13`, `ean8`, `upca`, `upce`, `itf`, `codabar`, `datamatrix`, `pdf417`, `aztec`, `msi`, `plessey`,
  `gs1-128`, `gs1-datamatrix`, `gs1-qr`. The size includes the white space around the code that scanners need. An empty text
  gives no code. A text that the type cannot hold (letters in `ean13`) stops the report in ER: the preview shows it as `BAR_CODE`.
  Tell the user to scan a printed one.
- **`borders`** (table, row or cell): `top`, `left`, `bottom`, `right`, `all`: a width, or `{ "width": 0.5, "color": "A6A6A6" }`.
- **Style** keys, on the layout, a style, table, row, cell or paragraph: `font`, `size`, `bold`, `italic`, `color`, `align`
  (`left`, `center`, `right`, `both`), `line` (exact height of a line), `before`, `after`, `tabs` (from the
  left of the paragraph), `style` (a name from `styles`). What is inside takes them over, and can change them.
  A text part can have the first five and `style`.

### Get the places right

- Build the page as in Word: a table for each area, with the same column edges as the mockup. The left side of
  a text is margin + `indent` + the columns before it + `padding`. For a right-aligned column, the right side of the text is
  the column's right edge - `padding`.
- The base line of a text is about 0.9 x `size` under the top of its line. Set `line` to the distance
  between two base lines in the mockup when lines must be exact.
- Put what stays at the bottom of the page (totals, bank details) in the footer, as many
  invoices have it. It is then on each page: ask if the totals may be there too, or put them
  after the lines in the body.
- `mockup --compare` gives `dx` and `dy` for each text: subtract them from the widths and heights in the layout.

## Result and errors

- `details.notInLayout` lists the model fields that nothing shows, and the formulas that no text uses.
- A field that is there two times gets two cells (`Header_Number`, `Header_Number_2`).
- `INVALID_LAYOUT` tells where the file is wrong (`body[0].rows[1]: ...`). `LAYOUT_ERRORS` lists all wrong
  texts in `data.errors`: `UNKNOWN_FIELD`, `FIELD_IN_LIST` (a list field outside a row with that `list`),
  `NEEDS_FORMULA`, `INVALID_FORMAT`, `NOT_A_LIST`, `LIST_TWICE`, `LIST_NOT_IN_BODY`, `TYPE_MISMATCH`, and formula errors.
  Nothing is written then.
- Not possible in a layout: text boxes and pictures behind text. Add them in Word after, and put the file back with `template --set`.
