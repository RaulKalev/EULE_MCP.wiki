# Views, Sheets, and Documentation

These 24 consolidated tools manage views, sheets, schedules, revisions, view placement, duplication, naming, crop regions, templates, bulk parameters, workflow presets, and controlled deletion.

Several tools use a `target` or `kind` argument to cover views and sheets through one stable MCP schema.

## Discovery

| Tool | Description |
|---|---|
| `revit_list_titleblocks` | Lists all title block family symbols loaded in the active document. Returns familySymbolId, familyName, typeName, isInUse. Use familySymbolId when creating sheets. |
| `revit_list_view_templates` | Lists all view templates in the active document. Optional: viewType (string e.g. "FloorPlan"). Returns elementId, name, viewType, assignedViewCount. |
| `revit_list_revisions` | Lists all revisions defined in the active document. Returns elementId, sequenceNumber, revisionDate, description, issuedBy, issuedTo, revisionNumber, visibility, numbering. |
| `revit_get_sheet_viewports` | Returns detailed viewport information for one or more sheets. Provide sheetIds (long[]) or sheetNumbers (string[]). Returns viewportId, viewId, viewName, viewType, sheetPosition, detailNumber per viewport. |
| `revit_find_unplaced_views` | Finds views not placed on any sheet. Optional: viewTypes (string[]), nameFilter (string), includeTemplates (bool), limit (int). |
| `revit_get_view_sheet_summary` | Returns a high-level summary: total sheets/views, placed vs unplaced, template coverage, title block coverage. |

## Preview

| Tool | Description |
|---|---|
| `revit_preview_place_views_on_sheets` | Previews which views would be placed on which sheets WITHOUT making changes. Required: viewIds. Optional: sheetIds, allSheets, matchMode (ExactName\|Contains\|Fuzzy\|SheetNumberPrefix\|SheetNumberSuffix\|CustomParameter), fuzzyThreshold, customParamName, skipAlreadyPlaced. |
| `revit_preview_duplicate` | Previews view/sheet duplication WITHOUT changes. entity=sheets: sourceSheetIds or sourceSheetNumbers; newNumberSuffix (default _COPY), newNameSuffix (default ' - Copy'), keepTitleBlock, copyParameters. entity=views: viewIds; duplicateOption (Duplicate\|DuplicateWithDetailing\|AsDependent), nameSuffix, namePrefix. |
| `revit_preview_create_sheets_from_table` | Previews sheet creation from a table WITHOUT changes. Required: rows (array of {sheetNumber, sheetName, ...params}), titleBlockId (use revit_list_titleblocks). Returns valid, conflict, issues per row. |
| `revit_preview_rename` | Previews view/sheet renames WITHOUT changes. mode=FindReplace\|PrefixSuffix\|Template\|RegexFindReplace (params: find/replace, prefix/suffix, template with {Name}). entity=views: viewIds/viewTypes/nameFilter. entity=sheets: sheetIds/nameFilter/numberFilter + target (Name\|Number\|Both). |

## Apply

| Tool | Description |
|---|---|
| `revit_place_views_on_sheets` | Places views on matched sheets. Requires approval. Required: viewIds. Option A (direct): targetSheetId — places ALL views on one specific sheet, no matching needed. Option B (matching): same parameters as revit_preview_place_views_on_sheets. Run preview first. |
| `revit_duplicate` | Duplicates views/sheets. Requires approval. Run revit_preview_duplicate first. entity=sheets: sourceSheetIds or sourceSheetNumbers (empty shell, same titleblock + copied params). entity=views: viewIds; duplicateOption, nameSuffix, namePrefix. |
| `revit_create_sheets_from_table` | Creates multiple sheets from a table. Requires approval. Required: rows (array of {sheetNumber, sheetName, ...params}), titleBlockId. Run revit_preview_create_sheets_from_table first. |
| `revit_apply_view_template` | Applies a view template to one or more views. Requires approval. Required: viewTemplateId (from revit_list_view_templates), viewIds or (viewTypes + nameFilter). |
| `revit_set_parameters_bulk` | Sets parameters on multiple views/sheets in one transaction. Requires approval. parameters = name→value map (e.g. {"Märkus": "Rev A"}). entity=views: viewIds or viewTypes+nameFilter, includeTemplates, limit. entity=sheets: sheetIds or sheetNumbers, nameFilter. |
| `revit_rename` | Renames views/sheets. Requires approval. Run revit_preview_rename first. mode=FindReplace\|PrefixSuffix\|Template\|RegexFindReplace. entity=views: viewIds or viewTypes+nameFilter. entity=sheets: target (Name\|Number\|Both), sheetIds/nameFilter/numberFilter. |

## Destructive operations

| Tool | Description |
|---|---|
| `revit_preview_delete` | Previews which views/sheets/elements would be deleted WITHOUT changes. target=views: viewIds or viewTypes+nameFilter, skipPlacedOnSheets (default true). target=sheets: sheetIds/sheetNumbers/nameFilter, skipSheetsWithViews (default true). target=elements: elementIds, skipPinned (default true) — dependent elements are deleted too. |
| `revit_delete` | DESTRUCTIVE: permanently deletes views/sheets/elements. Always requires manual approval — cannot be bypassed by Direct Edit. Run revit_preview_delete first. target=views: viewIds required. target=sheets: sheetIds or sheetNumbers required. target=elements: elementIds required — dependent elements (tags, dimensions, hosted elements) are deleted too. |

Destructive operations always require explicit approval. Run the matching preview first and review dependency warnings.

## Revisions

| Tool | Description |
|---|---|
| `revit_list_revision_numbering_sequences` | Lists revision numbering sequences defined in the active document. Returns sequenceId, name, numberingType, prefix, suffix, minimumDigits. Projects without custom sequences return an empty list. |
| `revit_get_sheet_revisions` | Returns revisions visible/assigned on one or more sheets. Accepts sheetIds (long[]) or sheetNumbers (string[]). Returns per-sheet: sheetNumber, sheetName, revisionCount, revisions (revisionId, sequenceNumber, revisionNumber, revisionDate, description, issuedBy, issuedTo). |

## Workflow presets

| Tool | Description |
|---|---|
| `revit_list_view_sheet_presets` | Lists available PlaceViews / Sheet Manager preset JSON files from the RK Tools preset folder. Returns fileName, detectedType, sizeBytes, modifiedUtc. Optional: overrideFolderPath. |
| `revit_get_view_sheet_preset` | Reads and returns the contents of a named PlaceViews / Sheet Manager preset JSON file. Accepts: presetName (filename with or without .json). Returns: fileName, workflowType, parsedContent. |
| `revit_validate_view_sheet_preset` | Validates the structure of a PlaceViews / Sheet Manager preset JSON file. Returns: isValid, workflowType, errors[], suggestions[]. Does not modify the model. |
| `revit_run_view_sheet_workflow_preset` | Plans a view/sheet workflow from a preset — returns a structured preview of what the workflow would do without modifying the model. Returns: workflowType, stepCount, steps[], notes[]. Execute steps with revit_duplicate_sheets, revit_place_views_on_sheets, etc. |
