# Coordination and Clash Detection

These 15 tools cover category and link discovery, hard-clash and clearance detection, presets, summaries, reporting, and step-through review.

## Detection model

- Hard clashes use solid intersection after a bounding-box candidate pass.
- Optional bounding-box fallback results are lower confidence and require visual review.
- Clearance mode uses expanded bounding boxes, so distances are conservative approximations rather than exact surface-to-surface measurements.
- Linked models must be loaded before they can participate.

## Tool reference

| Tool | Description |
|---|---|
| `revit_list_clashable_categories` | Lists all element categories available for clash detection in the active document and loaded links, with element counts. Use before running detect or candidate tools. |
| `revit_list_clashable_links` | Lists all Revit link instances and imported geometry in the active document that can participate in clash detection, including load status. |
| `revit_get_clash_candidates` | Returns candidate element counts for a clash check WITHOUT running detection. Use to estimate scope before committing to a full run. |
| `revit_detect_clashes` | Detects clashes between two category sets. mode=hard: physical solid intersection (Confidence=High; set allowBoundingBoxFallback for low-confidence bbox results; toleranceMm). mode=clearance: expanded-bbox clearance violations (clearanceMm; conservative estimates, review visually). Saves as last run by default. |
| `revit_get_clash_summary` | Returns a grouped summary of clash results from the last run or from provided JSON. Groups by Rule, Level, LinkedModel, CategoryPair, and/or Severity. |
| `revit_list_clash_presets` | Lists all available clash detection presets including names, descriptions, and rule counts. |
| `revit_get_clash_preset` | Returns the full definition of a named clash detection preset including all rules and parameters. |
| `revit_validate_clash_preset` | Validates a named clash detection preset and returns any validation errors. |
| `revit_run_clash_preset` | Runs all rules in a named clash detection preset and returns merged results with per-rule clash counts. Hard clash rules use strict solid-intersection by default (Confidence=High). Set allowBoundingBoxFallback=true to also return low-confidence bbox-only results. |
| `revit_export_clash_report_to_excel` | Exports clash detection results to an Excel workbook with summary, per-rule, per-level, per-linked-model, and per-category-pair sheets. |
| `revit_get_clash_dashboard_summary` | Returns a rich dashboard summary of clash results grouped by multiple dimensions simultaneously for a quick project health overview. |
| `revit_get_adjacent_clash` | Navigates to the next/previous clash in the last run result. direction=next\|previous. Returns clash details and position; wraps around. |
| `revit_create_clash_review_view` | Creates or reuses the 'MCP Clash Review' 3D view. Optionally scopes the section box to a specific clash by ClashId. Requires approval. |
| `revit_focus_clash` | Activates the MCP Clash Review view, scopes the section box to the specified clash, and selects the source and target elements. Requires approval. |
| `revit_select_clash_elements` | Selects the source and target elements of a clash in the Revit UI. For linked-model targets, selects the RevitLinkInstance instead. Requires approval. |

## Recommended workflow

Discover categories and links, inspect candidate counts, run a narrow rule or validated preset, review the summary, then step through results in the generated clash review view before exporting or acting on them.
