# document-engine

A standardized system for producing professional PDF, HTML and DOCX documents from validated data.

**Project 9** · Status: planned, not implemented · [Schedule](../../docs/roadmap/README.md)

## When to use it

Use it when reports must be generated repeatedly, look consistent, and show which data and template produced them.

**Technologies:** Python, Pydantic, Pandoc, Lua, LaTeX.

## How it works

Pandoc turns the content into an abstract syntax tree (AST). Lua filters change that tree before it is rendered, so one filter serves every output format.

```mermaid
flowchart TB
    data["Structured data"] --> validation{"Pydantic<br/>validation"}
    validation -->|"invalid"| rejected["Error, no document"]
    validation -->|"valid"| markdown["Markdown content"]
    markdown --> ast["Pandoc AST"]
    ast --> filters["Lua transformations"]
    filters --> latex["LaTeX templates"]
    filters --> other["HTML / DOCX"]
    latex -->|"isolated compilation"| pdf["Professional PDF"]
```

## What it can produce

| Family | Examples |
|---|---|
| Financial reports | Financial statements, portfolio analysis and profitability reports |
| Factoring reports | Receivables analysis, risk assessments and financing proposals |
| Healthcare reports | Extraction summaries, verification results and audit documentation |
| Engineering reports | AI evaluations, architecture decisions, performance benchmarks and technical proposals |

It also suits commercial proposals, technical documentation and research publications. The engine does not contain these reports: their content and schemas belong to the application that needs them.

## Lua filters

| Filter | Responsibility |
|---|---|
| `citations.lua` | Standardize references and evidence attribution |
| `tables.lua` | Transform and format structured tables |
| `figures.lua` | Number and caption visualizations |
| `redaction.lua` | Remove explicitly marked sensitive content |
| `metadata.lua` | Insert report metadata and version information |
| `crossrefs.lua` | Manage internal document references |
| `branding.lua` | Apply configurable organizational formatting |

`redaction.lua` removes only what has been marked. It does not detect sensitive content.

## LaTeX components

- Corporate document templates
- Financial statement tables
- Technical specifications
- Headers and footers
- Mathematical formulas
- Charts and figures
- Bibliographies
- Appendices
- Configurable company branding

## Acceptance criteria

- [ ] Three different domain reports are generated with the same engine.
- [ ] At least PDF and HTML outputs are supported.
- [ ] Branding is configurable without modifying core code.
- [ ] Page numbering, references and a table of contents are automatic.
- [ ] The source dataset version, report date and template version are embedded.
- [ ] Report data is validated before generation.
- [ ] Documents are compiled in an isolated environment, with shell execution disabled and resource limits.
- [ ] Reports can be produced automatically through CLI, API and CI workflows.

The [shared quality standards](../../docs/engineering/quality-standards.md) also apply.

## Folders

| Folder | Contents |
|---|---|
| `filters/` | Lua filters |
| `latex/classes/` | Document classes |
| `latex/templates/` | Document templates |
| `renderers/` | PDF, HTML and DOCX output |
