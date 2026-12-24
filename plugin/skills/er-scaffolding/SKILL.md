---
name: er-scaffolding
description: "Create new ER configurations with d365fo-er scaffold (data models and model mappings from JSON specs, XML, JSON, Excel, PDF and text formats, import formats that read a file, mappings that write to tables, derived configurations). Covers the provider, the output folder, model and mapping specs, data sources, bindings and the import steps. Use when the user wants a new ER data model, model mapping or format, or a configuration derived from another one. To change an existing configuration, use er-modify."
metadata:
  applies_when: "User intent mentions creating, generating or scaffolding an ER data model, model mapping, format, data source, binding, mapping spec or model spec, deriving an ER configuration, the ER configuration provider, or importing a new configuration or version into ER, reading an XML, JSON, Excel, CSV or text file into D365 (import format), filling in a PDF form, or writing to tables (to destination)."
---

# Creating ER configurations with `scaffold`

> **Load the `d365fo-er` skill first** (setup, rules, command table). Never hand-edit
> ER XML: every change goes through a `d365fo-er` command.

Related topics: Word formats and templates are in **er-word-formats**; simplifying a
derived hierarchy (`scaffold flatten`) is in **er-flatten**; how formulas are typed is
in **er-formulas**.

`scaffold` writes a **new** configuration file (version 1) for the user to import with
**Exchange > Load from XML file** in the ER configurations page. It never changes an
existing file. Every subcommand needs `--name` and `--provider`. Ask the user for the
name **and the Internet address** of their **active ER configuration provider**, and give
both (`--provider`, `--provider-url`) exactly as ER shows them: they can edit only
configurations of that provider, and ER matches the provider by name and address. A
difference (also in case) makes the import fail with "Cannot create a record in
Configuration provider table (ERVendorTable) ... The record already exists". For a whole
configuration (model, mapping, Word format), follow [EXAMPLE.md](https://github.com/paulnoakes/d365fo-er/blob/main/EXAMPLE.md). Options for all subcommands: `--provider-url`, `--description`,
`--country <codes>`, `--status completed|draft` (default `completed`), `--out <file|folder>`
(default: the output folder, see below; file name `<name> <GUID>,1.xml`; an existing
file is never overwritten), `--language` (of labels, default `en-us`).

**Output folder.** Without `--out`, `scaffold` writes to the first of these: the
`D365FO_ER_OUT` environment variable; the `output` of the workspace file
`.d365fo-er.json`, found in the current folder or the nearest parent folder (a relative
path is relative to the file's folder); the current folder. The folder is created if it
does not exist. Each workspace (for example each customer's repository) can have its own
file, `{ "output": "er" }`, so run `scaffold` from inside the workspace. `doctor` shows
the folder and where it comes from in its `output` check; a broken workspace file gives
`INVALID_WORKSPACE`.

| Subcommand | What it writes |
|---|---|
| `model [--spec <file.json>] [--root <name>]` | A data model. Without `--spec`, one empty root record (`--root`, default `Root`). |
| `mapping --model <m> [--root <record>] [--spec <file.json>] [--aot on\|off]` | A model mapping for the data model: to model, or to destination when the spec has `destinations`. With `--spec`, its data sources and bindings (see below); without, none. |
| `format --model <m> [--root <record>] [--type xml\|text\|json\|word\|excel\|pdf] [--import on\|off] [--list <field>] [--delimiter <text>] [--header on\|off] [--line-end crlf\|lf] [--pdf on\|off] [--template <form.pdf>] [--rows <n>] [--file-name <name>] [--footer <field>] [--document-type <type>]` | A format and its format mapping, with the data model as the `model` data source. |
| `derive --from <c>` | A configuration under `<c>`, with each of its components derived (`Base`), all content kept, and no changes yet. |
| `flatten --spec <file.json>` | New configurations, not derived from anything, for a data model, one of its model mappings and the formats that use it. See "Flatten" below. `--name` is not used. |

- `--model` and `--from` take a file, or a configuration GUID or name in the index
  (its newest indexed version).
- `--root` names the model record to use. It is needed when the model has more than one
  root record (`ROOT_REQUIRED` lists them). Any record of the model is accepted: some of
  Microsoft's formats use records that are not marked as roots.
- **A model spec** is JSON:

  ```json
  { "records": [
      { "name": "Invoice", "root": true, "fields": [
        { "name": "Number", "type": "string", "label": "Invoice number" },
        { "name": "Lines", "type": "list", "of": "Line" },
        { "name": "Status", "type": "enum", "of": "InvoiceStatus" } ] },
      { "name": "Line", "fields": [ { "name": "Amount", "type": "real" } ] } ],
    "enums": [ { "name": "InvoiceStatus", "values": [ "Open", "Closed" ] } ] }
  ```

  Types: `string`, `integer`, `int64`, `real`, `boolean`, `date`, `datetime`, `time`,
  `guid`, `container`, `enum`, `record`, `list` (a record list). `enum`, `record` and
  `list` need `of`. A `label` becomes an ER label in `--language`; an application label
  (`@SYS4376`, `@Module:LabelId`) stays a reference that ER looks up at run time in the
  user's language, with no ER label written. It must exist in a deployed model. Names cannot hold
  `/ \ . ' "`.
- **A mapping spec** gives the data sources and the bindings of `scaffold mapping`:

  ```json
  { "datasources": [
      { "name": "ReportDataProvider", "object": "SalesConfirmDP", "rdp": true },
      { "name": "Enums", "container": true },
      { "name": "NoYes", "parent": "Enums", "enum": "NoYes" },
      { "name": "CompanyInfo", "table": "CompanyInfo" },
      { "name": "$Header", "formula": "FIRSTORNULL(ReportDataProvider.getSalesConfirmHeaderTmp)" },
      { "name": "$ByItem", "groupBy": "$Lines", "fields": [ "ItemId" ],
        "aggregations": [ { "name": "Amount", "function": "sum", "field": "LineAmount" } ] } ],
    "bindings": {
      "Document/SalesId": "'$Header'.SalesId",
      "Lines": "'$Lines'",
      "Lines/ItemId": "'$Lines'.ItemId" },
    "types": { "ReportDataProvider/getSalesConfirmHeaderTmp": "list" } }
  ```

  - A data source has a `name`, an optional `parent` (the path of the data source that
    holds it, `/` between names) and **one** of: `container: true`, `object` (an X++
    object; `rdp: true` for a report data provider, `SRSAttributeSupport`), `class`
    (static methods), `table` (ER's "Table": the table's static methods, such as
    `'find()'`), `tableRecords` (ER's "Table records": a list of records;
    `crossCompany`, `askForQuery`), `enum` (an application
    enum), `formula` (a calculated field), `groupBy` (a list path, with `fields` and
    `aggregations` of `sum`, `min`, `max` or `count`), `join`, `userParameter`,
    `modelEnum` or `modelEnumParameter`. `label` and `help` are possible on each.
  - **`join`** makes one list of two or more lists. Each joined record has one record per
    list, with the list's `name` (`'$Joined'.Line.Amount`). `outer: true` keeps the
    records that have no match in that list. ER joins on the conditions in the lists, so
    make each list after the first a calculated field with `FILTER` that names the fields
    of the list before it. `query: true` runs the join (or a `groupBy`) in the database.

    ```json
    { "name": "$Joined", "query": true, "join": [
        { "name": "Header", "list": "$Headers" },
        { "name": "Line", "list": "$Lines", "outer": true } ] }
    ```
  - **`userParameter`** asks the user for a value when the report runs. Its value is an
    EDT or enum name (`"userParameter": "TransDate"`). `default` and `visible` are
    formulas (`"default": "\"sv\""`, `"visible": "'$Advanced' = NoYes.Yes"`).
    With `multiSelect: true` the parameter is a list with a `Value` field.
    `modelEnumParameter` does the same for an enumeration of the data model.
  - **`modelEnum`** is an enumeration of the data model, for its values in formulas.
  - `bindings` maps model paths (from the root record, `/` between names) to formulas.
    A list field is bound to a list; its fields are bound with the same list path
    (`'$Lines'.ItemId`), as in Microsoft's mappings.
  - Every formula is compiled (`formula compile`): ER needs the typed tree next to the
    text. The **types of paths** come from d365fo: table fields, table and class
    methods (`'find()'`), relations (`'>Relations'.Name`), records of a table that relates to
    this one (`'<Relations'.CustInvoiceTrans`, or `'<Relations'.'Table.Relation'` when it has more than one), enum values. A method of an
    `rdp` object that gives a table record is a record list (`getSalesConfirmDetailsTmp`).
    A path under a calculated field goes on from the path its formula gives
    (`'$Header'.SalesId` → `getSalesConfirmHeaderTmp/SalesId`). A group-by is a
    record list (one record for each group, so bind it to a list) with
    `grouped.<field>`, `aggregated.<name>` and `lines`. `types` gives a type for an exact
    path that d365fo cannot type; with `--aot off` (or no d365fo) all AOT paths need it.
  - All errors are listed in `data.errors` (`at`, `code`, `message`, `formula`,
    `position`) with the code `MAPPING_ERRORS`, and nothing is written. Fix the spec and
    run it again. Paths that fail only because their data source has an error are not listed, but
    counted (`followingErrors`). `details.unbound` lists the model fields that have no binding.
  - d365fo reads each table and class once (about 3 s a call), so a first run can take
    a minute.
- **An XML format** gets one XML element for each field of the root record, nested for
  record fields, repeating (`Zero or many`) for list fields. String, number and date
  fields get a value element bound to the field (`model.Lines.Amount`). Boolean, enum,
  GUID, time and container fields get an element **without** a binding: they are listed
  in `details.unbound`, for the user to bind in the ER format designer. A record field
  inside a record of the same type is left out (`details.skipped`). A `text` format gets an
  empty file element, to fill with `modify`.
- **A JSON format** (`--type json`) is the same with JSON properties: a record field is an
  object, a list field an array of objects.
- **An Excel format** (`--type excel`) comes with a generated `.xlsx` template, stored in
  the format and written next to it. The sheet `Report` has a label and a cell for each
  field, a heading for each record, and a row that repeats for each list. ER finds a cell by
  its **defined name**, so the user can change the layout in Excel as long as the names
  stay. A list inside a list is left out (`details.skipped`). Put an edited workbook back
  with `template <file> --set <xlsx>`. A name that Excel reads as a cell (`TAX2024`) gets a
  `_` at its end.
- **A PDF form** (`--type pdf`): ER writes the values in the fields of a PDF. A field takes only
  text or yes/no, so the CLI adds the conversion to text to the bindings.
  - `--template <form.pdf>` uses the user's own form (an authority's form, for example). A field is
    bound when its name is the name or path of a model field; `details.unbound` lists the
    others with the name to bind (`modify`, type `field`). Save the form for Acrobat 5 (PDF
    1.4): ER can refuse later ones ("Cannot handle iref streams"), and `warnings` says so.
  - Without it, the CLI makes a plain A4 form with a field for each model field. A form has a
    fixed number of lines: `--rows <n>` (default 10) for each list. Tell the user that lines
    after the last one have no field. Not tested in ER: what it does with them.
- **PDF from Word or Excel:** `--pdf on` (with `--type excel` or `word`) puts the file in a PDF converter, so
  ER gives a PDF. (Without it, the user can also choose PDF in the format's destination.)
- For a **Word format** (`--type word`), load **er-word-formats**; to make it look like a mockup or
  a PDF (`--layout`), **er-mockup**.

## Import: read a file into D365

An import has two parts, as in Microsoft's configurations:

1. **`scaffold format --import on`** (`--type xml`, `json`, `excel` or `text`): a format that reads a file, and
   in the same file a model mapping that fills the data model from it. There is an element
   for each model field. A value can be missing from the file (the binding tests
   `IsMatched`); a record cannot. Real files have other names and levels: change the elements and
   the bindings with `modify` (`"component": "format"`, then `"component": "mapping"`;
   see **er-modify**).
   - **Excel:** the CLI also writes a workbook to fill in: the sheet `Data` with a named cell for
     each field, and a sheet with an Excel table for each list. ER finds cells by these names,
     which grow with the table. To read another workbook, define the names in it and put
     it in with `modify` (`template`). Each cell has a type (`valueType` in `modify`).
   - **Text** (CSV): one line for each record of the list `--list <field>`. `--delimiter`
     (default `;`, `tab` for a tab), `--header off` when there is no line with column names,
     `--line-end lf` for Unix files. The header must have exactly the names of the fields: change
     them with `modify`, or the file is refused. Dates are read as `yyyy-MM-dd`, numbers with a decimal
     point: change the formulas for other files.
   - Values in quotation marks (`"a;b"`) need a setting that no Microsoft file has, so the CLI does
     not write it: the user sets it on the sequence in the ER designer.
   - Not tested in ER: the Excel and text imports. Advise a test with a small file first.
2. **`scaffold mapping` with `destinations`**: a mapping that writes the data model to tables
   or data entities ("To destination"). The data model is the data source `model`:

   ```json
   { "destinations": [
       { "name": "Header", "table": "VendorInvoiceHeaderEntity", "action": "insertOrUpdate", "integrationPoint": true },
       { "name": "Lines", "table": "VendorInvoiceLineEntity" } ],
     "bindings": {
       "Header": "model.Invoices",
       "Header/InvoiceNumber": "model.Invoices.Number",
       "Lines": "model.Invoices.Lines",
       "Lines/ItemNumber": "model.Invoices.Lines.ItemId" } }
   ```

   - A binding path is the destination's name, then its field. The destination itself is
     bound to the records to write; without that ER writes nothing (`details.notWritten`).
   - `action`: `insert` (default), `insertOrUpdate`, `update` or `delete`. `infolog` records
     each written record in the infolog, `skipValidation` skips the validation of the
     record action, `integrationPoint` marks where the user can give parameters.
   - `<Relations/<table>` and `@Parameters/ErrorHandling` under a destination are possible.
     d365fo gives the types of the fields, also for data entities and table extensions.
   - An `update` or `delete` changes data. Tell the user to test it in a test environment.

## After `scaffold`

- `derive` gives the new components new GUIDs and keeps the GUIDs of format elements,
  so the bindings still apply. Formats, format mappings and data models take the new
  name; model mappings keep theirs. The parent's delta is not copied.
- For **`flatten`**, load **er-flatten**.
- Run `validate` on the new file, then tell the user to import it. Do not edit the new
  file by hand. To change a configuration later, use `modify`: load **er-modify**.
- A new file is a `completed` version by default. Keep it so: ER does not import a
  `draft` version ("It is not possible to import configuration in state Draft"), and none of Microsoft's
  2,698 files is a draft (they are `completed` or `shared`). Do not use
  `--status draft` for a file to import. To change a configuration after import, the
  user makes a new draft version of it in ER.
- Error codes: `MISSING_ARGUMENT`, `INVALID_ARGUMENT`, `INVALID_SPEC`, `FILE_NOT_FOUND`,
  `FILE_EXISTS`, `FOLDER_NOT_FOUND`, `INVALID_WORKSPACE`, `NOT_A_DATA_MODEL`, `NOT_ER_CONFIGURATION`,
  `NOT_SUPPORTED`, `ROOT_REQUIRED`, `ROOT_NOT_FOUND`, `NOT_FOUND`, `AMBIGUOUS`, `MAPPING_ERRORS`.
