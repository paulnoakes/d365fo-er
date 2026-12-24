---
name: er-modify
description: "Change existing ER configurations with d365fo-er modify: add, remove or relabel fields, records and enum values in a data model; add, replace or remove data sources and bindings in a model mapping; add or remove elements of XML, text, Excel and Word formats, data sources (calculated fields, group-by, joins, user parameters), bindings, Enabled conditions and validation rules, the file name, and the Word or Excel template in a format; move a mapping or format to a new model version; move a derived configuration to a newer version of its base (rebase). The change is written as the next version, checked as validate does. Covers the change specs, the version number to import, dependents and error codes. Use when the user wants to change an ER data model, model mapping or format that already exists."
metadata:
  applies_when: "User intent mentions changing, modifying, extending or fixing an existing ER data model, model mapping or format: adding or removing fields, records, enums, labels, data sources, bindings, XML elements, Word cells or Enabled conditions, binding a new field, putting an edited Word template back, moving a mapping or format to a new model version, rebasing a derived configuration on a new Microsoft or base version, or the version number of a changed configuration."
---

# Changing ER configurations: `modify`

> **Load the `d365fo-er` skill first** (setup, rules, command table). Never hand-edit
> ER XML: every change goes through a `d365fo-er` command.

`modify <file> --spec <changes.json>` reads an exported configuration and a JSON spec of
changes, and writes the **next version**: the same configuration and component GUIDs,
configuration version n+1 (or `--version <n>`), each changed component's version m+1,
completed. The input file is not changed. The kind of component in the file (data model,
model mapping or format) picks the shape of the spec. A derived component is changed the
same way, and the change also goes into its delta (see "Derived components").

```
d365fo-er modify <file> --spec <changes.json> [--model <file>] [--aot on|off] [--language <id>]
                 [--description <text>] [--version <n>] [--dry-run on|off] [--out <file|folder>]
```

## Steps

1. Ask the user for the highest version of the configuration in ER, drafts included
   ("The version number", below). Give `--version` one higher when n+1 is taken.
2. Run with `--dry-run on`: it applies and checks everything and writes nothing.
3. Run it for real, then `validate` the new file.
4. A change goes down the chain: model → mapping → format. After a model change, change
   the mappings and formats in `dependents`, each with its own `modify`. The user
   imports the model first.

## A file with more than one kind of component

A Microsoft file can hold a data model and its mappings, or a format and a mapping (an
import format, ISO20022 payments). Give the kind to change in the spec: `"component"`:
`"model"`, `"mapping"` or `"format"`. It can be left out when a key tells it (`records`,
`mapping`, `elements`, `template` …), else `AMBIGUOUS`. One run changes one kind.

- A change of the data model moves the mappings in its file to the new model version, as
  ER keeps them. A field that such a mapping binds cannot be removed (`MODIFY_INVALID`):
  remove the binding first, with a `"component": "mapping"` run.
- A mapping in the file of its data model always uses that model: no `--model`.
- An import mapping reads the elements of its format as a data source
  (`format.File.Invoice.Number`), so its bindings can use new elements. An element that it
  reads cannot be removed from the format (`MODIFY_IN_USE`).
- An element that can be missing from the file has two parts: `IsMatched`, and `Data` with
  the value or the elements under it.

## Data model

The spec uses the model spec's shapes. What exists is left alone; what is new is added:

```json
{ "records": [
    { "name": "Invoice", "fields": [
      { "name": "DeliveryTerms", "type": "string", "label": { "en-us": "Delivery terms", "sv": "Leveransvillkor" } },
      { "name": "Charges", "type": "list", "of": "Charge" } ] },
    { "name": "Charge", "fields": [ { "name": "Value", "type": "real", "label": "@SYS1234" } ] } ],
  "enums": [ { "name": "Status", "values": [ "Cancelled" ] } ],
  "labels": { "Invoice/Amount": "Total amount" },
  "remove": { "fields": [ "Invoice/OldField" ], "records": [ "OldRecord" ],
              "enumValues": [ "Status/Old" ], "enums": [ "OldEnum" ] } }
```

- Records and enums are found by ID (as `decompile` shows it), or by name when only one
  has it. A record that does not exist is added; `"root": true` marks it as a root.
- A label is a text in `--language` (default `en-us`), an object of language → text, or
  an application label (`@SYS123`), which stays a reference. Give every language that
  the configuration's labels have: `warnings` names the missing ones.
- New fields go in name order when the record's fields are in name order. A new enum
  value goes last, because ER numbers values by position.
- **Another type for a field:** `{ "name": "Qty", "type": "real", "changeType": true }`. Without
  `changeType`, a field with another type stops the run (`MODIFY_TYPE_CHANGE`). `dependents` lists the
  mappings and formats that use the field. Move each of them to the new version (`"model"`), with the
  **old** model file in `--model` when it is not in the index. `modify` then compiles their formulas on
  the field again (`retype` in `changes`), and a formula that does not fit the new type is an error
  (`TYPE_MISMATCH`): give a new formula in the same spec. A mapping or format in the same file
  that uses the field stops the run (`MODIFY_IN_USE`).
- `remove` takes paths `<record or enum>/<field or value>`. A record that a removed field
  hosted (made for that field in the designer) goes with it. A record or enum that a
  field still uses cannot be removed (`MODIFY_IN_USE`).
- Not possible: changing a field's type (`MODIFY_TYPE_CHANGE`; remove the field and add
  it again, then fix its bindings) and renaming.
- With an index, `dependents` lists the mappings and formats whose bindings use a
  removed field or record, with the binding and formula. `modelUsers` is the number of
  components that use the model. Formats are found through the configuration tree (the
  formats under the model). The match is by name, so check each one.

## Model mapping

The spec uses the mapping spec's shapes (**er-scaffolding**, "A mapping spec"), plus
`remove`, `mapping` and `model`:

```json
{ "datasources": [ { "name": "DlvTerm", "parent": "Tables", "table": "DlvTerm" } ],
  "bindings": { "InvoiceBase/DeliveryTerms": "Tables.DlvTerm.find('$Header'.DlvTerm).Txt" },
  "remove": { "bindings": [ "InvoiceBase/OldField" ], "datasources": [ "OldSource" ] },
  "types": { "Source/getLines/Qty": "integer" },
  "mapping": "Invoice mapping",
  "model": "C:/er/out/Invoice model {GUID},3.xml" }
```

- `datasources` adds data sources. A `parent` can be a data source that the mapping
  already has. A data source with a path that exists fails (`MODIFY_EXISTS`): remove it
  in the same spec to replace it.
- `bindings` adds a binding, or replaces the binding of the same model path. The formula
  is compiled for the model field's type, as in `scaffold mapping`.
- Types of paths come from the mapping's data sources, d365fo (`--aot on`, the
  default), and the types stored in the mapping's own formulas. A path that none of
  them gives (a field of an RDP table that no formula uses yet, without d365fo) needs
  `types`.
- `remove.datasources` removes a data source with everything under it. One that a
  binding or another data source still uses fails (`MODIFY_IN_USE`, with the users).
- `mapping` names the mapping (or its GUID) when the file holds more than one
  (`AMBIGUOUS` lists them).
- The model: `--model <file>`, else the model version the mapping uses, from the index.
  Bindings need it (`MODEL_NOT_FOUND`).
- `model` moves the mapping to a new version of its data model: the file that `modify`
  wrote for the model. Every binding must still have its field (`MAPPING_ERRORS` names
  the others; remove them in the same spec). The mapping's configuration also moves to
  the new model configuration version (its parent), and its public version starts with
  the model's (`2.4` is version 4 under model version 2). The user imports the model
  version first.
- `unbound` lists the model fields that have no binding (`unboundCount` is the number).
- **A mapping that writes to tables** ("To destination"): `destinations` adds tables, with the
  shape in **er-scaffolding** ("Import"), and `remove.destinations` removes them with their
  bindings and rules. Binding paths start with the destination's name (`Header/InvoiceNumber`).
  The destinations of a derived mapping cannot change (`MODIFY_DERIVED`); its bindings can.

## Format

A format file holds the format and its format mapping. Element paths are the element
names from the file component, as `find` and `decompile` show them
(`Invoice/Header/Number`); the file component's own name can be left out. A Word sheet
has no place in the path when it has no name of its own (the index uses its sheet name).

```json
{ "elements": [
    { "parent": "Invoice/Header", "name": "DeliveryTerms", "type": "string" },
    { "parent": "Invoice", "name": "Version", "type": "attribute", "value": "1.0" } ],
  "bindings": { "Invoice/Header/DeliveryTerms": "model.InvoiceBase.DeliveryTerms" },
  "enabled": { "Invoice/Header/DeliveryTerms": "model.InvoiceBase.DeliveryTerms <> \"\"" },
  "datasources": [ { "name": "$Big", "parent": "model", "formula": "WHERE(model.Lines, model.Lines.Amount > 1000)" } ],
  "remove": { "elements": [ "Invoice/Header/Old" ], "bindings": [ "Invoice/Header/Fax" ],
              "enabled": [ "Invoice/Lines" ] },
  "fileName": "model.InvoiceBase.Id & \".xml\"",
  "template": "C:/er/Sales invoice.docx",
  "types": { "$Lines/Qty": "integer" },
  "model": "C:/er/out/Invoice model {GUID},3.xml" }
```

- Element types. XML: `element` (an XML element), `list` (an XML element for each
  record of a list), `attribute` (with `value` for a fixed text, or bound), and
  `string`, `integer`, `int64`, `real`, `date`, `datetime` (an XML element with a value
  of that type, as `scaffold format` makes them). Word and Excel: `cell`, `range`,
  `listRange` (a range for each record of a list). Text and Excel have more, below. JSON:
  `element` (a property with an object), `list` (a property with an array of objects) and the
  value types; an element's path is the names of the properties.
- `"optional": true` on an `element` or a value (XML, JSON): it can be missing from a file
  that the format reads. In an import mapping its path then has two parts: `X.IsMatched` and
  `X.Data`. A `list` that is added to a JSON import has the path `<name>/Item`.
- Options of a value element: `maxLength`, `minLength` or `length` (fixed); for a string
  also `value` (a fixed text), `align` (`left`, `right`) and `fill` (one character, to
  fill up to the length); `format` for a number (`F2`) or date (`yyyyMMdd`).
- `fileName` is the formula of the output file's name.
- **Text formats.** `scaffold format --type text` makes an empty file; `modify` fills it.
  A `sequence` holds sequences and values, with a `delimiter` between its parts (`";"`,
  `"\r\n"` for lines) and `maxLength`. Bind a sequence to a list to repeat it. So a file
  with a line for each record is a sequence `Lines` with `"delimiter": "\r\n"`, and in it a
  sequence `Line` bound to the list, with the fields:

  ```json
  { "elements": [
      { "name": "Lines", "type": "sequence", "delimiter": "\r\n" },
      { "parent": "Lines", "name": "Line", "type": "sequence" },
      { "parent": "Lines/Line", "name": "Code", "type": "string", "value": "D" },
      { "parent": "Lines/Line", "name": "Account", "type": "string", "length": 10, "align": "right", "fill": "0" },
      { "parent": "Lines/Line", "name": "Day", "type": "date", "format": "yyyyMMdd" } ],
    "bindings": { "Lines/Line": "model.Lines", "Lines/Line/Account": "model.Lines.Account" } }
  ```
- **PDF forms.** `field` (its name is the full name of the form field, `Form[0].Name[0]`; bind it to a
  text or yes/no) and `fieldList` (fields for each record of a list). A field in a list needs a
  name for each record: a formula in `names`, `{ "names": { "Lines/Qty": "CONCATENATE(\"Qty_\", TEXT('$Line'.Number))" } }`.
  `template` takes another form; warnings tell which fields it does not have.
- **Import formats.** `optional` is also for values of a text format. A cell that is read has a
  `valueType` (`string`, `integer`, `int64`, `real`, `date`, `datetime`).
- **Excel formats.** `excelRange` (default: the name) must be a defined name in the
  workbook, or the name of a table, picture or shape (`MODIFY_TEMPLATE`). `listRange` repeats
  down, or to the right with `"horizontal": true`. `sheet` (its name is the sheet's name)
  holds cells and ranges. `header` and `footer` go under the file or a sheet and hold
  values. To add a cell: export the workbook (`template`), define the name in Excel, and
  give the workbook in `template` in the same spec. For a new Excel format, use
  `scaffold format --type excel`.
- `bindings` sets the Value binding of an element: for an XML element with one value
  element, the value element. `enabled` sets its Enabled condition (a yes/no formula).
  Both replace what the element has. The formula is compiled with the model's types; a
  formula of the wrong type fails (`TYPE_MISMATCH`).
- `datasources` adds data sources to the format, with the shapes of a mapping spec
  (**er-scaffolding**): most often a `formula` or `groupBy`, also under the model
  (`"parent": "model"`). In a format, `formatEnum` and `formatEnumParameter` use an
  enumeration that the format has, by name. `remove.datasources` removes them; remove
  and add one in the same spec to replace it. d365fo gives the types of tables and EDTs.
- `remove.elements` removes an element with everything under it and their bindings.
- **Word cells.** A cell or range is shown through the content control whose tag is its
  ExcelRange (default: the name; `excelRange` sets it), or whose data binding names it. A
  name that is only in the custom XML part gives a warning. A new cell without either in
  the template fails (`MODIFY_TEMPLATE`). So: export the template (`template`), add the
  content control in Word (Developer > Properties > Tag), and give the edited .docx in
  `template`, in the same spec as the cell. `template` alone puts an edited template in
  a new version (as `template --set`, but as the next version). Controls without a cell,
  and cells without a control, are warnings.
- Only a changed format (elements, template) gets a new format version, and the format
  mapping then binds that version. A change of bindings only gives a new format mapping
  version.
- `model` moves the format to a new model version (its model and model enum data
  sources), with its parent and public version, as for a mapping. Every binding must
  still find its model field (`FORMAT_ERRORS` names the others).

## Validation rules (mapping and format)

`validations` gives the rules of a model path (in a mapping) or an element (in a format).
ER gives the message when the condition is **not true**, so write what must be true:

```json
{ "validations": {
    "Invoice/Header/Number": [
      { "condition": "model.InvoiceBase.Id <> \"\"", "message": "\"The invoice has no number.\"" },
      { "condition": "LEN(model.InvoiceBase.Id) < 21", "message": "\"Number too long: \" & model.InvoiceBase.Id",
        "action": "warning", "log": "both" } ] },
  "remove": { "validations": [ "Invoice/Header/Old" ] } }
```

- `message` is a formula too: a fixed text has its own quotes; a label is `@"GER_LABEL:Id"`.
- `action`: `error` (default, stops the run), `warning` (goes on) or `deferredError` (stops
  after all rules ran). `log`: `infolog` (default), `table`, `both` or `none`.
- The rules replace the ones that the path has. Give all of them.
- `scaffold mapping` takes `validations` in its spec too.

## Rules for every kind

- The new file is `<name> <GUID>,<version>.xml` in `--out`, else the output folder
  (`D365FO_ER_OUT` or `.d365fo-er.json`), else the input file's folder.
- The result is checked as `validate` does. A new validation error stops it, and nothing
  is written (`MODIFY_INVALID`, with the issues). With `model`, the new model file counts
  as known.
- With an index, `modify` refuses a file that is not the newest indexed version
  (`MODIFY_NOT_NEWEST`, with the newest file).
- A file in the output folder with the same configuration and the same or a higher
  version stops it (`MODIFY_VERSION_EXISTS`): two runs on one input must not make two
  different files with one version. Change that file instead, or give `--version`.
- **Derived components.** A derived component holds its whole content and a delta: the
  operations that make that content from its base. ER uses the delta when the
  configuration is rebased on a new base version. `modify` changes the content and puts
  each change in the delta too: an Insert for a new element, field, data source or
  binding, a Delete for something of the base that was removed, a Modify for a changed
  binding or label. Something the delta added is changed or removed in the delta itself,
  so that adding and removing it again leaves nothing. A new model version (`"model"`)
  and a new Word or Excel template go into the delta too. The configuration then stays under
  the same version of its base: `modify` does not rebase. To take the changes of a newer
  version of the base, use `rebase` (below).
- **The version number.** ER refuses to import a version that the system already has,
  draft or completed ("Can not overwrite a version"), and a draft cannot be deleted. When
  the user completes version n in ER, or imports a completed version n, ER makes draft
  n+1 at once. So version n+1 is usually taken. Before you run `modify`, ask the user for
  the highest version of the configuration in ER, drafts included, and give `--version`
  one higher. Use the environment where the configuration is changed (the one that
  owns it); other environments usually have fewer versions. A gap in the numbers does no
  harm. `--version` must be higher than the file's version (`INVALID_VERSION`). Never
  change the number by hand.
- On import, ER may warn that an older configuration version holds a component of the
  same version with other content. This is expected: the component number is m+1, and a
  higher component number is refused while a draft exists. The import still works.
- Error codes: `MISSING_ARGUMENT`, `INVALID_ARGUMENT`, `INVALID_SPEC`, `FILE_NOT_FOUND`,
  `FILE_EXISTS`, `FOLDER_NOT_FOUND`, `INVALID_WORKSPACE`, `NOT_ER_CONFIGURATION`,
  `NOT_A_DATA_MODEL`, `MODIFY_NOT_SUPPORTED`, `MODIFY_DERIVED`, `MODIFY_NOT_NEWEST`,
  `MODIFY_VERSION_EXISTS`, `MODIFY_NOT_FOUND`, `MODIFY_EXISTS`, `MODIFY_WRONG_KIND`,
  `MODIFY_TYPE_CHANGE`, `MODIFY_IN_USE`, `MODIFY_EMPTY_ENUM`, `MODIFY_WRONG_MODEL`,
  `MODEL_NOT_FOUND`, `ROOT_REQUIRED`, `MAPPING_ERRORS`, `FORMAT_ERRORS` (with `MODIFY_TEMPLATE`,
  `TYPE_MISMATCH`, `PATH_NOT_FOUND`, `ENUM_NOT_FOUND`, `NOT_A_LIST` in its errors), `INVALID_TEMPLATE`, `MODIFY_INVALID`,
  `INVALID_VERSION`, `AMBIGUOUS`, `NO_CHANGES`.

## Taking the changes of a newer base: `rebase`

```
d365fo-er rebase "<derived.xml>" --version <n> --dry-run on
```

`rebase` moves a derived configuration to a newer version of its base, for example when
Microsoft has a new version of a format that the user derived from. It does what Rebase in
the ER designer does: it takes the new base and applies the changes in the delta.

1. Put the new version of the base in an indexed folder and run `index refresh`, or give
   its file with `--base`. Without `--base`, the newest indexed version is used. Keep the
   version that the configuration is on now in the index too: without it, conflicts and
   changes that are not in the delta cannot be found (there is a warning).
2. Run it with `--dry-run on` and show the user, for each component:
   - `conflicts`: the user's change and the new base set one value differently. The user's
     value is **kept**. Ask whether the new base value (`newBase`) must be used instead;
     then make that change with `modify`. A changed formula of the base is often a fix.
   - `dropped`: changes on something that the new base no longer has. They are left out.
     Ask whether they must be made in another place.
   - `replaced`: the new base got an object with the same name as one of the user's. The
     user's one is kept.
   - `removed`: data sources and bindings that lost the data source or element they belong to.
   - `notInDelta`: differences from the old base that the delta does not hold. They are
     **not** in the new version. Make the ones that the user needs again with `modify`.
   - `FORMULA_NAME_NOT_FOUND` in `warnings`: a formula uses something that the new base removed.
3. Run it without `--dry-run`. Ask for the version number first, as for `modify`.
4. `preview` the format, import the new version of the base, then import the result.

A chain of derived configurations is rebased from the top: first the one next to the new
base, then the one derived from it.

Not tested yet: the import of a rebased file into D365. Say so to the user, and advise a
test environment first.

Error codes: `REBASE_NOT_DERIVED` (no derived component; to move to a new data model, use
`modify` with `"model"`), `BASE_NOT_FOUND`, `REBASE_WRONG_BASE` (another configuration),
`REBASE_NOT_SUPPORTED`, `NO_CHANGES` (already on that version), and those of `modify` for the
version, the file and the check.
