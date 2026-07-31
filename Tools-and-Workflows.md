# Tools and Workflows

EULE MCP currently exposes **191 MCP tools**. The catalog is grouped by the work a Revit user or automation agent is trying to accomplish.

## Tool catalog

| Category | Count | Includes |
|---|---:|---|
| [General Queries and Model Interaction](Tool-Reference-General-Queries) | 27 | Connection routing, model discovery, parameters, extensible storage, grouping, selection, presets, QA, exports |
| [Element Placement and Annotation](Tool-Reference-Tagging-Annotation) | 20 | Placement from DWG locations, alignment against walls/ceilings/floors, SmartTags-compatible tagging, selected-example templates, retagging, text, lines, dimensions |
| [Electrical](Tool-Reference-Electrical) | 47 | Circuits, panels, cable types, patch panels, QA, dashboards, voltage drop, fire alarm |
| [Views, Sheets, CAD, and Documentation](Tool-Reference-Documentation) | 29 | Discovery, CAD import/layer graphics, preview/apply workflows, duplication, naming, revisions, deletion |
| [Coordination and Clash Detection](Tool-Reference-Coordination) | 15 | Discovery, hard/clearance clashes, presets, reporting, review navigation |
| [Skills and Quality Assurance](Tool-Reference-Skills-QA) | 16 | Skill execution and authoring, project overrides, administration, parameter QA |
| [Issue Reports and Delivery QA](Tool-Reference-Reports-Delivery) | 6 | Shared issue model, multi-format export, folder/register/Revit-sheet checks |
| [Standards Lookup](Tool-Reference-Standards) | 5 | Source validation, offline indexing, search, contextual retrieval |
| [Files, Excel, and Configuration](Tool-Reference-Files-Excel-Configuration) | 16 | Policy-scoped files, workbook reads/writes, scoped JSON configuration |
| [Family Types, Family Creation, and IFC](Tool-Reference-Family-IFC) | 10 | Family type duplication and editing, DWG-to-Detail-Item family creation, IFC Space-to-Room |

Each tool is counted once, on the page that owns it. `revit_list_clashable_links` and `ifc_list_links` are cross-referenced from General Queries but counted under Coordination and Family/IFC respectively.

## How to use the catalog

Each reference page contains:

- the exact MCP tool name;
- the current bridge description;
- a recommended workflow and domain-specific cautions.

## Recommended interaction pattern

1. Verify the connection and target Revit instance.
2. Discover available categories, types, presets, or source data.
3. Preview or run a narrow read-only query.
4. Review warnings, skipped items, confidence levels, and paging information.
5. Submit the corresponding action.
6. Approve the exact operation in Revit when requested.
7. Validate the model or exported file after completion.

## Cross-cutting behavior

### Query safety

Detailed model queries must be narrowed by category, filters, element IDs, or selection unless they use summary mode. Page large results and request only the parameters needed.

### Approval

Model writes run through the add-in's approval and transaction infrastructure. Direct Edit is intended for development and controlled administration, not routine team use.

### Reports

QA families share `IssueDto` and `IssueReportDto`, allowing parameter, coordination, delivery, and skill results to be merged and exported as JSON, Excel, Markdown, or an offline HTML dashboard.

### Consolidated schemas

Some related operations share one client-facing tool with a discriminator such as `target`, `kind`, `action`, or `format`. This reduces MCP schema size while retaining the underlying add-in functions.

For runnable examples, continue to [Examples and Recipes](Examples-and-Recipes).
