# Tools and Workflows

EULE MCP exposes 149 tools in the current repository documentation. The exact list changes as capabilities are consolidated or added, so use the [README tool catalog](https://github.com/RaulKalev/EULE_MCP/blob/main/README.md#available-tools) for tool names and argument details.

## Capability map

| Area | Typical work |
|---|---|
| General | Connection status, instances, element discovery, parameter inspection, grouping, selection, writes, query presets, QA, exports |
| Electrical | Circuit discovery and trace, panel assignment, cable/wire type changes, numbering, load names, utilization, health checks, voltage-drop preparation, fire-alarm workflows |
| Documentation | Views, sheets, schedules, title blocks, templates, revisions, placement, duplication, naming, bulk parameters, controlled deletion |
| Coordination | Category/link discovery, hard clashes, clearance clashes, presets, summaries, Excel reports, selection, focus, review views |
| Skills | Preview and execute multi-step company QA, manage project overrides, compare with master, export diffs, create proposals |
| Issues and reporting | Structured issue reports, merges, Excel/Markdown output, offline HTML dashboards |
| Delivery | Folder policy checks and comparisons with Revit sheets or Excel registers |
| Standards | Offline indexing and keyword search over configured company/project sources |
| Files and Excel | Policy-scoped file operations and standalone workbook inspection/modification with backups and dry-run support |
| Configuration | Read and update JSON configuration at supported scopes |
| Family creation | Create preset-driven Revit Detail Item families from DWG sources |
| IFC | Discover IFC links, preview spaces/geometry, create rooms, validate, and controlled sync on supported targets |

## Recommended interaction pattern

1. Check `revit_get_connection_status` and, when necessary, `revit_list_instances`.
2. Discover or preview before changing anything.
3. Narrow queries with category, parameter filters, paging, and explicit return fields.
4. Review tool output and warnings.
5. Submit the corresponding write tool.
6. Approve the exact operation in Revit and validate the result.

## Query safety

Large result sets are guarded by limits and paging. Prefer narrow queries and request only the parameters required for the task. Advanced arguments such as `filters` and `groupBy` must be valid JSON arrays. Invalid JSON aborts the request rather than silently running an unfiltered query or export.

## Example prompts

```text
How many fire alarm devices are in the active model?

List all circuits on panel DB-L1 and show their cable type and apparent load.

Find electrical equipment missing the required company parameters, select it in Revit, and prepare an Excel report.

Preview placing the named views on sheets; do not apply changes yet.

Detect 100 mm clearance clashes between Fire Alarm Devices and Ducts, then export the last run to Excel.

Run the company pre-delivery skill for project 1626 and merge the issue reports.
```

## Reporting

Most QA workflows use shared `IssueDto` and `IssueReportDto` models. Reports can be merged and exported as JSON, Excel, Markdown, or an offline interactive HTML dashboard. Use this common issue model when adding new QA tools so results compose with existing workflows.

## Tool consolidation

Some older narrow tools are intentionally mapped to consolidated tools to reduce MCP schema size and token use. Before adding a new endpoint, review [docs/tool-consolidation.md](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/tool-consolidation.md) and prefer extending an existing coherent tool where it remains maintainable.

