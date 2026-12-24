# d365fo-er-cli

> An AI-ready command-line toolkit for **Electronic Reporting (ER)** in Dynamics 365 Finance & Supply Chain Management.

The CLI reads, searches and checks exported ER configurations, and writes new ones to import: data
models, model mappings, formats (Word, Excel, PDF, XML, JSON, text), imports and derived
configurations. It is free for personal use and for a trial. Use by an organization needs a
paid [license](#license).

## Why

ER configurations (data models, model mappings and formats) are built in the ER designer
and exported as dense XML full of GUIDs and version references. That XML is hard for
people to review and hard for AI agents to read or edit safely.

`d365fo-er-cli` makes ER configurations:

- **Readable:** decompile an exported configuration into a clear tree of models, mappings, formats, bindings and formulas.
- **Searchable:** find where a field is bound, or every formula that touches a data source.
- **Checkable:** validate references, versions, bindings and formulas *before* you import into an environment.
- **Writable:** generate new configurations from short JSON specs, so nobody hand-edits ER XML.
- **Agent-friendly:** every command returns a stable JSON envelope, so tools such as GitHub Copilot, Claude Code and Copilot Studio (via MCP) can drive it.

It uses the [d365fo-cli](https://github.com/dynamics365ninja/d365fo-cli),
which does the same job for X++ and AOT metadata, and it follows the same project shape.

## How it works

```mermaid
flowchart LR
    subgraph CREATE["Create a configuration"]
        direction LR
        SPEC["JSON specs<br/>model, mapping"] --> WRITE["d365fo-er scaffold<br/>model, mapping,<br/>format, derive,<br/>flatten"]
        WRITE --> NEW["Configuration XML<br/>+ .docx template"]
        NEW --> VAL["d365fo-er validate,<br/>preview"]
    end

    AOT[("d365fo-cli<br/>AOT index:<br/>tables, classes,<br/>enums, EDTs")]

    subgraph STUDY["Study and check existing ones"]
        direction LR
        EXP["ER exports<br/>yours and Microsoft's"] --> IDX[("d365fo-er index")]
        IDX --> READ["d365fo-er<br/>search, show, find,<br/>info, decompile,<br/>validate"]
        READ --> JSON["JSON envelope<br/>for people and agents"]
    end

    VAL --> ER["D365 FSCM<br/>ER import, then<br/>Print management"]
    AOT -. "types of fields<br/>and methods" .-> WRITE
    AOT -. "AOT names" .-> READ
    IDX -. "references to<br/>models and bases" .-> VAL
```

"Create a configuration" makes a new configuration to import. "Study and check
existing ones" works on configurations that already exist, such as your exports and
Microsoft's published configurations.

- **Index.** `index add` reads a folder of ER exports once. Then `search`, `show` and
  `find` work across files: a format's data model and base are resolved to the file that
  holds them.
- **Read.** `info` and `decompile` show one file; `find` looks for examples (a field, a
  format element, a data source, a formula function) in all indexed configurations.
- **Check.** `validate` checks references, versions, bindings, formulas and AOT names
  before import.
- **Write.** `scaffold` turns a JSON spec into a configuration file (version 1, completed).
  For a model mapping it asks `d365fo` for the type of each table field and method, and
  compiles each formula to the typed tree that ER stores. An error stops the write and
  says where it is.
- **d365fo-cli.** ER data sources refer to AOT objects, and d365fo-cli already keeps an
  index of them. So `d365fo-er` asks `d365fo` and keeps no second AOT index.

For the full flow, from two JSON specs to a Word sales order confirmation in Print
management, see [EXAMPLE.md](EXAMPLE.md).

## Install

You need:

1. [d365fo-cli](https://github.com/dynamics365ninja/d365fo-cli), installed and indexed
   (`d365fo doctor` reports no errors). See its setup guide.
2. The [.NET 10 SDK](https://dotnet.microsoft.com/download).

Then install `d365fo-er` as a .NET tool from [NuGet](https://www.nuget.org/packages/d365fo-er-cli):

```sh
dotnet tool install --global d365fo-er-cli
d365fo-er doctor
```

To update it, run `dotnet tool update --global d365fo-er-cli`.

`d365fo-er doctor` checks the CLI, d365fo-cli and the configuration index. It reports
`"healthy": true` when the setup is complete. Each failed check has a `fix` that says
what to do.

## Commands

| Command | What it does |
|---|---|
| `d365fo-er info <file>` | Read one exported ER configuration (the XML file from the ER workspace) and report its name, kind, version, status, parent configuration and components. |
| `d365fo-er decompile <file> [--component <kind\|name>] [--path <path>] [--depth <n>] [--max-nodes <n>] [--language <id>]` | Show one exported ER configuration as a readable tree: data model records and fields with label texts, data sources, format elements with their properties and bindings (values, file names, enabled conditions, validation rules), model mapping bindings, import destinations, and the delta of a derived component. |
| `d365fo-er template <file> [--out <folder>] [--placeholders on\|off] [--set <template file>]` | Write the template files (.docx, .xlsx, .pdf) of a format configuration to disk, named after the configuration, to edit in Word, Excel or a PDF editor. Existing files are not overwritten. `--placeholders on` fills bound Word controls with sample values; `--set` puts a template back in the format file. |
| `d365fo-er preview <file> [--data <data.json>] [--rows <n>] [--model <file\|id\|name>] [--language <id>] [--pdf on\|off] [--max-issues <n>] [--out <folder>]` | Write the files that a format makes (Word, Excel, PDF forms, XML, JSON, text) from test data, without D365. The first run makes up a value for each field that the format reads and saves them as `<name>.data.json`; edit that file and give it with `--data` to test other cases. Reports formulas that fail, empty lists, and Word content controls that get no value. It is a check of the layout and formulas, not the ER engine. |
| `d365fo-er validate <file> [--model <file>] [--aot on\|off] [--max-issues <n>]` | Check one exported ER configuration before import: references to other configurations and their versions (in the index), model mapping bindings against the data model, format mapping bindings against the format, data source parents, the data source names that formulas use, and the AOT names (tables, classes, enums, EDTs) in data sources, through `d365fo`. Reports errors, warnings and notes. |
| `d365fo-er scaffold model\|mapping\|format\|derive\|flatten --name <name> --provider <provider> ...` | Write a new configuration file (version 1, completed) to import into ER: a data model from a JSON spec, a model mapping (with data sources and bindings from a JSON spec, typed through d365fo-cli; also one that writes to tables) or a format for a data model (an XML format gets one element for each model field, a JSON format one property, a Word or Excel format one content control or cell for each field in a generated template, bound to it; `--layout` builds the Word template from a layout file, to look like a mockup; `--pdf on` converts it to PDF; `--type pdf` fills in the fields of a PDF form, your own (`--template`) or a generated one; `--import on` makes a format that reads an XML, JSON, Excel or text file, with the mapping that fills the model), or a configuration derived from another one, with each component derived. `flatten` copies a model, a model mapping and its formats into new configurations that are not derived and keep only what the formats use; it can also remove fonts embedded in Word templates. See the skill for all options. |
| `d365fo-er mockup <file.pdf> [--out <folder>] [--compare <other.pdf>] [--tolerance <points>]` | Read a PDF as a mockup of a document: its texts, lines, boxes and pictures, with places, sizes, fonts and colours, to write the layout of a Word format from. `--out` saves the pictures. `--compare` tells how far another PDF, such as the one that `preview` or ER gives, is from the mockup. |
| `d365fo-er modify <file> --spec <changes.json> [--model <file>] [--version <n>] [--dry-run on\|off] ...` | Change an existing configuration from a JSON spec of changes: in a data model, add or remove records, fields, enums and enum values, change the type of a field, and set labels; in a model mapping, add, replace or remove data sources and bindings, and move it to a new model version; in a format, add or remove elements (XML, JSON, text, Excel, Word, PDF forms) and data sources, set bindings, Enabled conditions and the file name, put an edited Word or Excel template in, and move it to a new model version (formulas on fields with another type are compiled again). The result is checked as `validate` does and written as the next version (same GUIDs, version n+1 or `--version`, completed); the input file is not changed. With an index, it lists the mappings and formats that use what was removed or got another type in a model. A derived component gets the change in its delta too. |
| `d365fo-er rebase <file> [--base <file\|id\|name>] [--version <n>] [--dry-run on\|off] ...` | Move a derived configuration to a newer version of its base, as Rebase in the ER designer: apply its own changes to the new base, and report conflicts and changes that no longer fit. The result is a new file, one version higher; the input is not changed. |
| `d365fo-er formula compile <text> \| check <file>` | Compile a formula into the typed expression tree that ER stores next to its text, or list the formulas in a file whose text and tree do not agree. The compiler gives Microsoft's stored tree for 99.8% of the 4.2 million formulas in their configurations. |
| `d365fo-er index add <folder>` | Add a folder of ER exports (searched recursively) to the configuration index. `index refresh` reads new and changed files again, `index status` lists the folders and counts, `index remove <folder>` drops a folder. |
| `d365fo-er search [text] [--kind <kind>] [--country <code>] [--parent <id\|name>] [--limit <n>]` | Find configurations in the index by name, description, ID, kind, country or parent. |
| `d365fo-er show <id\|name> [--version <n>]` | Show one configuration: its versions in the index, its parent chain, the configurations derived from it, and its components, with each data model, format and base resolved to the configuration and file that holds it. |
| `d365fo-er find <field\|element\|datasource\|formula\|function> [text] [--kind <kind>] [--in <id\|name>] [--limit <n>]` | Search inside the newest version of each indexed configuration: model fields, format elements (with their path), data sources (by table, class or enum), formulas, and formula functions with the shortest example. |
| `d365fo-er doctor` | Check the setup: this CLI, d365fo-cli (installed, its version, and `d365fo doctor`), and the configuration index. |
| `d365fo-er skills install <folder> --for claude\|copilot\|codex\|all [--personal on\|off] [--dry-run on\|off] [--force on\|off]` | Write the skills for an AI agent into a project, or with `--personal on` into your user profile. |
| `d365fo-er version` | Show the CLI version and license. |
| `d365fo-er help` | Show the commands. |

### Output

Every command prints one JSON envelope: `{ "ok": true, "command": "...", "data": { ... } }`
on success, or `{ "ok": false, "command": "...", "error": { "code": "...", "message": "..." } }`
on failure. The exit code is 0 on success and 1 on failure.

```sh
d365fo-er info "BACS (UK).xml"
```

```json
{
  "ok": true,
  "command": "info",
  "data": {
    "configuration": { "name": "BACS (UK)", "kind": "Format", "version": 12, "publicVersion": "43.12", "status": "Completed", "parent": { "id": "{...}", "version": 43 } },
    "components": [
      { "kind": "Format", "name": "UK BACS", "version": 2, "fileTypes": ["Text", "Excel"], "hasDelta": false },
      { "kind": "FormatMapping", "name": "UK BACS", "version": 9, "format": { "id": "{...}", "version": 2 } }
    ]
  }
}
```

(Shortened.)

### The configuration index

A file holds only its own components. To see what a format is built on, index your
exports once, then use `show`:

```sh
d365fo-er index add "C:\ER exports"
d365fo-er show "ISO20022 Credit Transfer (BE)"
```

In the result, `parentChain` lists the configurations above it (here "ISO20022 Credit
transfer" v61, then "Payment model" v43). In each component, `model`, `format` and
`derivedFrom` give the configuration and file that hold the reference, and `found` says
if that exact version is in the index (`exact`, `otherVersion` or `missing`).

To find examples inside the configurations:

```sh
d365fo-er find element EndToEndId            # XML elements named EndToEndId, with their paths
d365fo-er find datasource CustInvoiceJour --kind Table
d365fo-er find function DATEFORMAT           # configurations that call DATEFORMAT, with an example
d365fo-er find formula NUMBERFORMAT --in "BACS (UK)"
```

The index is a SQLite file in `%LOCALAPPDATA%\d365fo-er-cli`; set `D365FO_ER_INDEX` to
put it somewhere else. Indexing all 2,698 files of Microsoft's "GER Configurations - All"
package takes about 30 seconds and makes an index of about 120 MB. A refresh with no
changes takes less than a second.

### The output folder

`scaffold` writes new configuration files to an output folder. Give each workspace (for
example each customer's repository) a `.d365fo-er.json` file in its root:

```json
{ "output": "er" }
```

The CLI finds the file in the current folder or the nearest parent folder; a relative
path is relative to the file's folder. `D365FO_ER_OUT` wins over the file for one shell,
and `--out` wins over both for one command. With none of them, the output folder is the
current folder. `d365fo-er doctor` shows the folder and where it comes from in its
`output` check.

## Use with an AI agent

The CLI comes with skills: texts that tell an AI agent when to use the CLI, which commands to run and
which rules apply (for example: never hand-edit ER XML). They work with Claude Code, GitHub Copilot and
Codex. Install the CLI as shown above, then the skills:

```sh
d365fo-er skills install C:\Projects\Contoso --for copilot    # or claude, codex, all
d365fo-er skills install --personal on --for copilot          # for all your projects
```

| Agent | In a project | In your user profile |
|---|---|---|
| Claude Code | `.claude/skills` | `~/.claude/skills` |
| GitHub Copilot | `.github/skills` | `~/.copilot/skills` |
| Codex | `.agents/skills` | `~/.agents/skills` |

- Start a new session of the agent after the install. Run the command again after each update of the CLI.
- A file that you changed stays: the command stops with `FILE_EXISTS`, unless you use `--force on`.
- **Copilot in Visual Studio:** give the folder of the solution, and use agent mode. If Copilot does not
  find the skills there, use `--personal on`.
- Install the skills of [d365fo-cli](https://github.com/dynamics365ninja/d365fo-cli) as well: the
  `d365fo-er` skill hands AOT questions (tables, classes, enums, X++) to the `d365fo-cli` skill.

**Claude Code** can also get the skills as a plugin. Use the plugin or `skills install`, not both:

```
/plugin install d365fo-er --marketplace paulnoakes/d365fo-er
```

On older versions of Claude Code, add the marketplace first:

```
/plugin marketplace add paulnoakes/d365fo-er
/plugin install d365fo-er@d365fo-er
```

The skills are in [`plugin/skills/`](plugin/skills). The entry skill,
[`d365fo-er`](plugin/skills/d365fo-er/SKILL.md), has the setup, the rules and the command table, and
routes to the topic skills. Any other agent that can run commands can use them too: point it at the entry skill.

## Questions and problems

Report problems and ideas as [issues](https://github.com/paulnoakes/d365fo-er/issues). Do not upload configurations that hold
customer data, or licensed Microsoft content that you are not allowed to share.

## License

Copyright (c) 2026 WAYWO Ltd.

| Use | License |
|---|---|
| Personal use: an individual, for study or hobby | Free |
| Trial for an organization, less than 32 days | Free |
| Use by an organization (companies, public bodies, schools, charities), or work for a client | Paid. [Ask for a quote](https://waywo.co.uk/d365fo-er/licence/) |

[LICENSE.md](LICENSE.md) has the terms. The free licenses do not let you share or change the tool.
The files that you make with the tool are yours. The Claude plugin and the example are under the
MIT License. [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists the libraries in the package.

## Disclaimer

This is an independent project of WAYWO Ltd. It is not affiliated with or endorsed by
Microsoft. Dynamics 365 is a trademark of Microsoft Corporation.
