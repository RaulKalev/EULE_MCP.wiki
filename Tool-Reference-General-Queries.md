# General Queries and Model Interaction

These 25 tools cover connection routing, selection, model discovery, parameter inspection, grouping, reusable queries, QA, and exports.

## Recommended workflow

1. Call `revit_get_connection_status` and, when several Revit processes are open, `revit_list_instances`.
2. Start broad with counts or `summaryOnly=true`.
3. Narrow by category, selection, element IDs, and parameters.
4. Page detailed results instead of requesting the whole model.
5. Preview the intended selection or parameter change before approving an action.

## Tool reference

| Tool | Description |
|---|---|
| `revit_get_connection_status` | Returns current Revit connection and document status including model title, worksharing info, active view, and selected element count. |
| `revit_list_instances` | Lists all running Revit instances that host a RevitMCP connector (useful when several Revit projects, e.g. 2024 and 2026, are open at the same time). Shows process id, Revit version, document title, and which instance requests are currently routed to. |
| `revit_select_instance` | Selects which running Revit instance MCP requests should be routed to, by process id (see revit_list_instances). Use this when multiple Revit projects are open and the wrong one is being targeted. |
| `revit_get_selected_elements` | Returns the currently selected elements from the active Revit document with category, family, type, level, location, and bounding box. Elements the user picked inside linked models are reported separately in linkedElements with their linkInstanceId and linked-document element id. |
| `revit_inspect_selected_elements` | Returns detailed inspection data for the selected Revit elements: structured bounding box (mm), location (mm), geometry summary (solid/mesh/curve counts, volume), and parameter values. |
| `revit_list_views` | Lists views in the active Revit document. Supports viewTypes, includeTemplates, nameFilter, includePlacedStatus, returnParameters, and limit. |
| `revit_list_sheets` | Lists sheets in the active Revit document. Supports nameFilter, numberFilter, returnParameters, includeViewports, and limit. |
| `revit_list_schedules` | Lists all schedules in the active Revit document with name, category, and field names. |
| `revit_get_element_parameters` | Returns all parameters for specified elements or the current selection. Provide elementIds (list of integers) or set useSelection to true. |
| `revit_count_elements` | Counts model elements grouped by Category or FamilyAndType. Optionally filter to a specific category name. Cheap even for the whole model (no parameter reads) — good first call to discover what categories exist before running a narrower, detailed query like revit_find_elements_by_parameter. |
| `revit_group_by_parameter` | Groups model elements by a parameter value and returns counts. parameterName supports partial matching (e.g. 'ELENEA_Nimetus' matches 'ELENEA_ÜLD 001_Nimetus'). Optionally filter by category name. |
| `revit_get_available_parameters` | Discovers available parameters for a category, selection, or element IDs. Returns parameter metadata, fill statistics, and example values. |
| `revit_list_query_presets` | Lists available reusable query presets. |
| `revit_run_query_preset` | Runs a saved query preset by name. Can return JSON results or export to Excel. |
| `revit_check_parameter_completeness` | Checks whether required parameters exist and are filled for elements. Useful for model QA. |
| `revit_export_list_to_excel` | Exports a views/sheets/schedules list to .xlsx. Per-kind options: views=includeTemplates,includeUnplacedViews; sheets=includePlacedViews; schedules=includeFields. |
| `revit_select_elements` | Selects elements in the active Revit UI by explicit element IDs. Does not modify model data. |
| `revit_query_linked_elements` | Queries elements INSIDE a linked model (Revit link or IFC converted to a Revit link). Required: linkInstanceId (from revit_list_clashable_links or ifc_list_links) plus category and/or nameFilter. Returned elementIds belong to the LINKED document — select them with revit_select_linked_elements. |
| `revit_select_linked_elements` | Selects elements INSIDE a linked model in the host Revit UI — like a user picking linked elements interactively. Required: linkInstanceId, elementIds (ids in the LINKED document, e.g. from revit_query_linked_elements). Does not modify model data. |
| `revit_select_elements_by_query` | Selects elements in the active Revit UI based on category and parameter filters. |
| `revit_set_parameter` | Sets a parameter value on elements. Requires approval. Supports String, Integer, Double, and ElementId storage types. ElementId values can be provided as a numeric element ID or exact element/type name. Runs inside a Revit Transaction. |
| `revit_find_elements_by_parameter` | Finds model elements matching one or more parameter filters. Each filter: parameterName (partial match), operator (equals/contains/startsWith/isEmpty/greaterThan/lessThan/notEquals/notContains/endsWith/isNotEmpty), value, matchMode, scope. Accepts category, useSelection, elementIds, returnParameters, paging (pageSize/page), and safety caps (maxParametersPerElement, truncateStringLength). Set summaryOnly=true to get category/family counts without element data. Set includeTags=true to see which annotation tags reference each element. REQUIRES a category, filters, elementIds, useSelection, or summaryOnly=true — calling with none of these is rejected with a category breakdown so you can ask the user which one to use, instead of scanning the whole model (which can freeze/crash Revit on large projects). If you don't know the model's categories yet, call revit_count_elements first. |
| `revit_get_elements_info` | Returns structured element info and selected parameter values. Requires useSelection, elementIds, category, or summaryOnly=true. Supports paging (pageSize/page) and safety caps (maxParametersPerElement, truncateStringLength). Set summaryOnly=true to get category/family counts across the whole model without building element DTOs. Set includeTags=true to see which annotation tags reference each element. Filters: JSON array of {parameterName, operator, value, matchMode, scope}. |
| `revit_group_elements` | Groups model elements by one or more keys: Category, Family, Type, Level, or Parameter. groupBy is a JSON array of {type, parameterName, scope}. Returns flat rows (for Excel) and nested dict (for AI). Also accepts: category, filters, useSelection, elementIds, includeElements (bool), limit. |
| `revit_export_query_to_excel` | Queries model elements and exports results to an .xlsx file. Returns the file path. Accepts: category, filters (JSON array), groupBy (JSON array), parameters (string[] of param names to include), outputMode (Elements/Groups/Both), fileName, useSelection, elementIds, limit. |

## Query limits

Detailed element queries require a category, filters, explicit IDs, the current selection, or `summaryOnly=true`. Pagination and response-size guards prevent accidental whole-model payloads. See [Examples and Recipes](Examples-and-Recipes) for query JSON.
