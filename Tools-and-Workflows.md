# Tools and Workflows

EULE MCP currently exposes **384 MCP tools**. The catalog is grouped by the work a Revit user or automation agent is trying to accomplish. These pages describe 220 of them; the rest are documented in the repository, and `revit_tools_search` finds any tool by intent.

## Tool catalog

| Category | Count | Includes |
|---|---:|---|
| [General Queries and Model Interaction](Tool-Reference-General-Queries) | 27 | Connection routing, model discovery, parameters, extensible storage, grouping, selection, presets, QA, exports |
| [Element Placement and Annotation](Tool-Reference-Tagging-Annotation) | 26 | Placement from DWG locations, alignment against walls/ceilings/floors, SmartTags-compatible tagging, selected-example templates, retagging, text, lines, dimensions |
| [Electrical](Tool-Reference-Electrical) | 47 | Circuits, panels, cable types, patch panels, QA, dashboards, voltage drop, fire alarm |
| [Views, Sheets, CAD, and Documentation](Tool-Reference-Documentation) | 31 | Discovery, CAD import/layer graphics, preview/apply workflows, duplication, naming, revisions, deletion |
| [Coordination and Clash Detection](Tool-Reference-Coordination) | 15 | Discovery, hard/clearance clashes, presets, reporting, review navigation |
| [Skills and Quality Assurance](Tool-Reference-Skills-QA) | 16 | Skill execution and authoring, project overrides, administration, parameter QA |
| [Issue Reports and Delivery QA](Tool-Reference-Reports-Delivery) | 6 | Shared issue model, multi-format export, folder/register/Revit-sheet checks |
| [Standards Lookup](Tool-Reference-Standards) | 5 | Source validation, offline indexing, search, contextual retrieval |
| [Files, Excel, and Configuration](Tool-Reference-Files-Excel-Configuration) | 16 | Policy-scoped files, workbook reads/writes, scoped JSON configuration |
| [Family Types, Family Creation, and IFC](Tool-Reference-Family-IFC) | 10 | Family type duplication and editing, DWG-to-Detail-Item family creation, IFC Space-to-Room |
| [View Filters](Tool-Reference-View-Filters) | 13 | Rule and selection filters, applying them to views and templates with optional graphics and order, copying between projects |
| [Filled Regions](Tool-Reference-Filled-Regions) | 8 | Regions from coordinates, rectangles, rooms, detail lines or rules; reshaping; type management |
| Documented in the repository | 164 | See below |

Each tool is counted once, on the page that owns it. `revit_list_clashable_links` and `ifc_list_links` are cross-referenced from General Queries but counted under Coordination and Family/IFC respectively.

## Documented in the repository

[Model graph](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/model-graph.md), [Plans](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/plans.md), [Jobs](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/jobs.md), [Checkpoints](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/checkpoints.md), [Worker document](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/worker-document.md), [Families and parameters](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/families-and-parameters.md), [Schedules](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/schedules.md), [View creation](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/view-creation.md), [MEP routing](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/mep-routing.md), [Transforms and groups](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/transforms-and-groups.md), [Geometry queries](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/geometry-queries.md), [BCF clashes](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/bcf-clashes.md), [Model state](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/model-state.md), [Shared memory](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/shared-memory.md), [Model pages](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/model-pages.md), [PanelSchematics](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/panelschematics.md), [Usage reporting](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/usage-reporting.md).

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
