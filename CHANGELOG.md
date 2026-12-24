# Changelog

All notable changes to `d365fo-er-cli` (the `d365fo-er` tool and its Claude plugin) are
in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project uses [semantic versioning](https://semver.org/).

## Unreleased

## [0.11.0] - 2026-12-24

### Added

- `skills install` writes the skills for Claude Code, GitHub Copilot or Codex into a project, or into
  your user profile (`--personal on`).
- `--help` after a command shows that command (`d365fo-er modify --help`).

### Changed

- The skills are for any AI agent, not only for Claude.

## [0.10.1] - 2026-12-24

### Changed

- `version`, the README and the license point to the page about paid licenses:
  <https://waywo.co.uk/d365fo-er/licence/>.

## [0.10.0] - 2026-12-23

### Added

- A layout file for `scaffold format --layout` can have:
  - `firstHeader` and `firstFooter`: another page header and footer on the first page.
  - Rows for a list inside a list (`"list": "Lines.Serials"`), under the rows of the outer list.
  - Bar codes and QR codes (`"barcode"`, with a `type` and a size), made by ER's bar code data source.
- `preview` makes the picture of a bar code data source and of the function `QRCODE`. The issue
  `BAR_CODE` tells that a text cannot be a code of that type.
- `preview` evaluates `NUMERALSTOTEXT` (a number in words) for English, Swedish, Danish, Norwegian,
  German, Finnish, French and Italian.
- `scaffold format --type pdf`: a format that fills in the fields of a PDF form, your own form
  (`--template`, fields bound by name) or a generated one (`--rows` lines for each list). `modify` adds
  form fields (`field`, `fieldList`, `names`) and replaces the form; `template` saves it.
- `scaffold format --import on` for Excel and text files. Excel: with a workbook to fill in, that has
  named cells and a table for each list. Text: a record for each line (`--list`, `--delimiter`, `--header`,
  `--line-end`).
- `modify` changes the type of a model field (`"changeType": true`). When a mapping or format moves to
  that model version, its formulas on the field are compiled again, and the ones that do not fit
  the new type are reported.
- `modify`: `valueType` for the cells of an Excel import, and `optional` for values in a text import.

### Changed

- **License:** from this version, `d365fo-er-cli` is free for personal use and for a trial of less
  than 32 days, and use by an organization needs a paid license from WAYWO Ltd ([LICENSE.md](LICENSE.md)).
  The free licenses do not let you share or change the tool.
  The Claude plugin stays under the MIT License.
- The plugin and the documentation for users are in a new repository, `paulnoakes/d365fo-er`. Install the
  plugin from there.
- `version` shows the license.

## [0.9.0] - 2026-12-23

### Added

- `mockup` reads a PDF as a mockup of a document: its texts, lines, boxes and pictures, with
  places, sizes, fonts and colours. `--compare` tells how far another PDF is from it, such as
  the one that `preview --pdf on` or ER gives.
- `scaffold format --type word --layout <layout.json>` builds the Word template from a layout
  file: page, header, footer, tables with exact places, fonts, borders, pictures, fixed texts,
  fields with formats, and formulas.
- The topic skill `er-mockup`: the steps from a mockup (a PDF of the wanted document) to a data
  model, a model mapping and a Word format with the same look.
- `scaffold mapping` and `modify` know the types of the records that relate to a table
  (`'<Relations'.CustInvoiceTrans`), of relations that a table extension adds, and of the fields
  and relations that a table inherits (`CompanyInfo`).

### Changed

- `scaffold mapping` does not list the paths that are unknown only because their data source has
  an error, but counts them (`followingErrors`).
- `scaffold mapping` reads tables faster.

## [0.8.0] - 2026-12-23

### Added

- `modify` moves a derived format or model mapping to a new version of its data model, and
  replaces the Word or Excel template of a derived format. Both changes go into the delta, so
  that they stay when ER rebases the configuration.
- `rebase` moves a derived configuration to a newer version of its base, as Rebase in the ER
  designer does. It reports conflicts, changes that have no place in the new base, and
  differences that the delta does not hold.
- `preview` divides the `Page` elements of an Excel format into pages, with the page header and
  footer on each page and totals for each page. `pages` in the result tells how many.
- `preview` copies an Excel sheet for each record when the sheet is bound to a list.
- `preview` fills in PDF forms, and makes one file of them for a PDF Merger.
- `preview --pdf on` also converts the Word and Excel files to PDF, with Microsoft Office or
  LibreOffice.

### Fixed

- `preview` makes up values for a mapping that does not name the root record of its data model.
  Before, fields behind a filter or a split list stayed empty.
- `modify` and `template --set` give a new template a new `AttachmentGuid`, as ER does.
  Before, the new template kept the GUID of the old one.
- `template --set` on a derived format changed the content but not the delta.
- `modify` wrote a second delta when a derived component had an empty one.
- `modify` refused a new model version when a formula or binding names a model field in
  another case than the model does. ER ignores case.

## [0.7.0] - 2026-12-23

### Added

- `preview` writes Excel files: ranges that go down or to the right, sheets, cells with their
  types, text boxes, pictures, headers and footers, and page breaks. Formulas, names, merged
  cells and tables of the template move with the new rows.
- `preview` evaluates collected data: `SUMIF`, `SUMIFS`, `COUNTIF`, `COUNTIFS`,
  `COLLECTEDLIST`, data sources of the type "Data collection", and elements with deferred
  execution. It reports `NOT_COLLECTED` when a file uses these functions but does not collect
  its output.

### Fixed

- `preview` used the visibility formula of a user parameter as its value. Now the value comes
  from the data file, or from the default of the parameter.

## [0.6.0] - 2026-12-22

### Added

- `preview <file>` writes the files that a format makes (Word, XML, JSON, text) from test
  data, without D365. The first run makes up the data and saves it as a JSON file; edit the
  file and give it with `--data` to test other cases. It reports formulas that fail, empty
  lists, and Word content controls that get no value. New topic skill `er-preview`.
- Formulas can use `NUMERALSTOTEXT`, `BASE64STRINGTOCONTAINER`, `MOD_97`, `ISOCredRef`,
  `CURCredRef`, `IsValidCharacterISO7064`, `CH_BANK_MOD_10` and
  `CN_GBT_AdditionalDimensionID`.
- `formula check` reports `INLINED` when ER wrote the formula of a calculated field in the
  tree in place of its path. Before, it reported `UNKNOWN_PATH`.

### Fixed

- Formulas with names that ER reads without quotes (`Boxes.26-EUSales`,
  `Header.>Relations.Country`), or with a `/` between the steps in one pair of quotes
  (`'#Common/$Rate'`), were refused.
- `INTVALUE`, `INT64VALUE`, `VALUE` and other functions with more than one form took a
  number or enum that is known only at run time (`INTVALUE(FIRSTORNULL(list).Amount)`)
  as a text.
- Days added to a date that an `IF` gives (`IF(c, date1, date2) + 5`) were refused.
- Small real constants were written with an exponent (`1E-06` for `0.000001`).
- The tree was not as ER writes it for a run-time record in `LIST`, a whole number next to
  an Int64 value in `IF`, `RecId` of a record that a method gives, and `ROUNDAMOUNT` or
  `TABLENAME2ID` in `INTVALUE`.

## [0.5.0] - 2026-12-22

### Added

- `validate --model <file>`: gives the data model version that a mapping uses, when the
  index does not have it.
- More data sources in a mapping spec (`scaffold mapping` and `modify`): `join`,
  `userParameter`, `modelEnum` and `modelEnumParameter`, `query` for a join or group-by
  that runs in the database, and `label` and `help` on every data source.
- `modify` adds, replaces and removes the data sources of a format (`datasources`),
  also `formatEnum` and `formatEnumParameter`.
- `modify` adds elements to text formats (`sequence` and values) and Excel formats
  (`cell`, `range`, `listRange`, `sheet`, `header`, `footer`), with options for length,
  alignment, delimiter and number or date format. A new Excel cell must have a name in the
  workbook. `fileName` sets the formula of the output file's name.
- `modify` works on a file with more than one kind of component: a data model with its
  mappings, or a format with a mapping. `"component"` in the spec tells which one changes.
  Mappings next to a changed model move to its new version.
- Validation rules (`validations`) in mapping specs (`scaffold mapping` and `modify`) and in
  `modify` for formats: a condition, a message, the action (error, warning, deferred
  error) and the log. `remove.validations` removes them.
- `scaffold format --type excel` makes an Excel format with a generated `.xlsx` template, and
  `--type json` now gives a JSON property for each model field (it was an empty file).
- `scaffold format --pdf on` puts a Word or Excel file in a PDF converter.
- `scaffold format --import on` makes an XML or JSON format that reads a file, with the model
  mapping that fills the data model from it.
- Mappings that write to tables: `destinations` in `scaffold mapping` and `modify`, with the
  action (insert, insert or update, update, delete). Bindings of these mappings can change.
- `modify` adds elements to JSON formats, and `"optional": true` marks an element that can be
  missing from an imported file.
- d365fo gives the types of data entity fields and of fields from table extensions.
- `modify` on an import mapping knows the paths and types of its format's elements, and an
  element that the mapping reads cannot be removed from the format.

### Fixed

- Date elements had the wrong type code: a `date` was written as a date and time, and a
  `datetime` as a date, by `scaffold format` and `modify`. In formats made with 0.4.0 or
  earlier, check the type of these elements in the ER designer.
- A formula with an `IF` or a method call at its top got a type adapter that ER does not
  write there. ER reads both.
- `modify` could not bind a formula again that it removed in the same spec, when only that
  formula told the types of its paths.
- `modify` works on an import format, which has no data model.
- `modify` treated an Excel format as a Word format, so it refused every new cell.
- `modify` refused a new Word cell when the content control had another tag than the cell,
  also when its data binding named the cell. Microsoft's templates have such controls.
- `modify` works on a format that does not name its root record: it uses the root whose
  fields the format uses.
- `modify` on a derived data model wrote the record or enum of a new field without the
  brackets that a delta uses (`Balance`, not `[Balance]`). If you changed a derived data
  model with 0.4.0, make the change again from the version before it.
- `modify` on a derived format wrote a new element in the wrong place when its parent was
  an element that the delta had moved, and lost the removal of such an element.
- `modify` on a derived component: a label that was removed in a second change stayed in
  the delta, and a base record that was removed, added and removed again came back.
- `modify` on a derived mapping did not put a replaced data source (removed and added
  again with the same name) in the delta.
- A path under a calculated field with `IF(…, list, other list)` now gets its type.
- `modify` finds a format element when the file component has the name of its first
  element (`Invoice/Number` in the file `Invoice`).
- `validate` reported a missing model field as an error when it had only another version
  of the model. It is now a warning.

## [0.4.0] - 2026-12-22

### Added

- `modify <file> --spec <changes.json>`: changes an existing data model configuration
  and writes it as the next version (same GUIDs, version n+1, completed). It adds
  records, fields, enums and enum values, sets labels (one language, several, or an
  application label) and removes fields, records, enums and values. It checks the result
  as `validate` does and writes nothing if that finds a new error. `--dry-run on` writes
  nothing. With the index, it refuses a version that is not the newest and lists the
  mappings and formats whose bindings use what was removed. Derived models, mappings and
  formats are not supported yet (docs/design/modify.md).
  `--version <n>` sets a higher version number. Use it when ER already has version n+1:
  completing version n in ER makes draft n+1, and ER does not overwrite a version.
- `modify` changes model mappings: it adds, replaces and removes data sources and
  bindings, and moves a mapping to a new model version (`"model"` in the spec, with the
  parent configuration and public version). Formulas are compiled for the model field's
  type; a data source that is still used cannot be removed. `--model` gives the data
  model file when the index does not have it.
- `modify` refuses a version that a file in the output folder already has
  (`MODIFY_VERSION_EXISTS`), so two runs on one input cannot make two different files
  with the same version.
- `modify` changes formats: it adds and removes XML elements and attributes and Word
  cells and ranges, sets and removes Value bindings and Enabled conditions, puts an
  edited Word template in (`"template"`) and moves a format to a new model version. A
  new Word cell must have a content control with its tag in the template. Only a changed
  format gets a new format version; a change of bindings only moves the format mapping.
- `modify` changes derived data models, model mappings and formats. The change also
  goes into the component's delta, as the ER designer writes it: Insert, Delete and
  Modify operations, and a change to what the delta added changes the delta itself.
  A new model version and a new Word template stay refused on a derived component.
- Topic skill `er-modify`: how to change models, mappings and formats, and the version rules for
  import. The `modify` section moved there from `er-scaffolding`.

## [0.3.0] - 2026-12-16

### Added

- `scaffold flatten --spec <file.json>`: copies a data model, one of its model mappings
  and the formats that use them into new configurations that are not derived. The model
  keeps only the records, fields and enums that the formats use; the mapping keeps only
  the bindings and data sources that they need. Options: label languages
  (`labels.languages`), no model captions (`labels.model: false`), embedded fonts and
  sample values.
- `template <file>`: writes the template files (.docx, .xlsx) of a format to disk.
  `--placeholders on` puts sample values in Word content controls; `--set <file>` puts
  an edited template back in the format file.
- Model specs: a `label` can be an application label (`@SYS123`, `@Module:LabelId`).
  It stays a reference, and no ER label is written for it.
- `scaffold format --type word`: `--placeholders on|off` (default `on`) and
  `--embedded-fonts remove|keep` (default `remove`).
- The skill is now an entry skill (`d365fo-er`) and five topic skills: `er-reading`,
  `er-scaffolding`, `er-word-formats`, `er-formulas` and `er-flatten`.

### Changed

- Word templates that the CLI writes have no embedded fonts, unless you keep them.
- Content controls of a generated Word template show sample values (`[Label]`,
  `1,234.56`, `2026-12-31`) in Word. ER replaces them at run time.

### Fixed

- Sample values go only into controls that ER always writes: a cell with a value
  binding and no Enabled condition. Before, a sample value could be printed.
- Formula compiler: the arguments of `FORMAT` are strings, so an `IF` inside `FORMAT`
  gets a `StringAdapter`, as ER stores it. 28 more of Microsoft's formulas now compile
  as stored.

## [0.2.0] - 2026-12-15

The first release on NuGet.

### Added

- Read configurations: `info`, `decompile`, `validate` (with AOT names checked through
  d365fo-cli) and `doctor`.
- The configuration index: `index`, `search`, `show` and `find`.
- Write configurations: `scaffold model`, `mapping` (data sources and bindings from a
  JSON spec), `format` (XML, text, JSON and Word, with a generated template),
  `derive`, and an output folder (`.d365fo-er.json`, `D365FO_ER_OUT`).
- `--document-type`: a print management tag, so that Print management lists the format.
- A formula compiler: `formula compile` and `formula check`.
- The Claude Code plugin with the `d365fo-er` skill, and EXAMPLE.md (a Word sales order
  confirmation from two JSON specs to Print management).

### Fixed

- Word content controls allow carriage returns, so multi-line values such as addresses
  keep their lines.

[0.11.0]: https://www.nuget.org/packages/d365fo-er-cli/0.11.0
[0.10.1]: https://www.nuget.org/packages/d365fo-er-cli/0.10.1
[0.10.0]: https://www.nuget.org/packages/d365fo-er-cli/0.10.0
[0.9.0]: https://www.nuget.org/packages/d365fo-er-cli/0.9.0
[0.8.0]: https://www.nuget.org/packages/d365fo-er-cli/0.8.0
[0.7.0]: https://www.nuget.org/packages/d365fo-er-cli/0.7.0
[0.6.0]: https://www.nuget.org/packages/d365fo-er-cli/0.6.0
[0.5.0]: https://www.nuget.org/packages/d365fo-er-cli/0.5.0
[0.4.0]: https://www.nuget.org/packages/d365fo-er-cli/0.4.0
[0.3.0]: https://www.nuget.org/packages/d365fo-er-cli/0.3.0
[0.2.0]: https://www.nuget.org/packages/d365fo-er-cli/0.2.0
