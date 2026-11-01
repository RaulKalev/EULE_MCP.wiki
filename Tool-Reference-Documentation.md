# Views, Sheets, CAD, and Documentation

These 31 tools manage views, sheets, schedules, CAD imports and layers, revisions, view placement, duplication, naming, crop regions, templates, bulk parameters, workflow presets, and controlled deletion.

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

## Title block values

`revit_get_titleblock_values` returns each sheet's title block family and type, the sheet's and the instance's values, the real size in mm and the matching ISO size, and warns when the written format does not match the real size or dates and versions differ between sheets. It cannot check text overflowing a label, because the Revit API does not say which parameter a label shows or how wide it is.

To write instance values: `revit_set_parameters_bulk entity=sheets includeTitleBlockInstance=true`.

| Tool | Description |
|---|---|
| `revit_get_titleblock_values` | Reads the title block values of sheets and checks them: the title block family and type, the sheet's and the title block instance's parameter values, the real size in mm and the matching ISO size (A4...A0 and extended formats like A3x3). Warnings (also in findings with a code): the written format does not match the real size, dates or versions differ between the sheets. The format, date and version parameters are found by common English and Estonian names, or named explicitly. The Revit API does not say which parameter a label shows or how wide it is, so text overflow is not checked: use revit_export_view_image and revit_check_annotation_overlaps. Write with revit_set_parameters_bulk entity=sheets includeTitleBlockInstance=true. |

## View images

`revit_export_view_image` returns the PNG and `imageTransform`, which maps pixels to model mm, or sheet mm on a sheet:

`model point = originMm + rightDirection * px * mmPerPx - upDirection * py * mmPerPx`

The image is not just the crop: grids and annotation reaching past it make it larger on any side, so the mapping is measured from a temporary line in a second export, rolled back afterwards. `contentBoxPx` says where the crop is. `imageTransform` is null, with `imageTransformNote`, for a view without an active crop, a 3D view, or when the line does not show.

| Tool | Description |
|---|---|
| `revit_export_view_image` | Exports a view as PNG and returns the image so you can check placements visually. viewId (default active view); cropToRoom (room number, plan views) or bboxMm {minX,minY,maxX,maxY}; marginMm (default 1000); pixelSize (default 2000); highlightElementIds or highlightIds drawn red. Temporary crop/highlight is rolled back. imageTransform maps pixels to coordinates so positions can be measured on the image; it comes from a temporary line in a second export: {widthPx, heightPx, mmPerPx, coordinateSystem (model \| sheet), originMm (the top-left pixel), rightDirection, upDirection, contentBoxPx (where the crop is; grids and annotation can make the image larger on any side)}. Model point = originMm + rightDirection*px*mmPerPx - upDirection*py*mmPerPx. It is null, with imageTransformNote, for a view without an active crop, a 3D view, or when it could not be measured. |

## CAD imports and layers

These tools expose the model operations from CAD Manager without copying its WPF
window. MCP arrays replace tree selection, and `presetChanges` replaces the
save/load dialogs with portable structured data.

| Tool | Description |
|---|---|
| `revit_list_cad_imports` | Lists imported and linked CAD instances in a view with layer visibility, halftone, projection line color, line weight, and line pattern. Defaults to the active view. `useViewTemplate=true` reads the assigned template. Returns `presetChanges` in the apply-tool schema. |
| `revit_preview_set_cad_overrides` | Resolves a CAD override change set without modifying Revit. Each change selects an import by `importInstanceId`, `importName`, or `allImports=true`. Omit `layerName` for the import category or use `layerName="*"` for all layers. |
| `revit_set_cad_overrides` | Applies reviewed visibility and graphic override changes in one safe transaction. Supports `visible`, `halftone`, `lineColor` (`#RRGGBB`), `lineWeight` (1–16), `linePatternId`/`linePatternName`, and `clearGraphics`. Requires approval. |
| `revit_preview_copy_cad_overrides` | Previews copying all CAD import/layer settings from a source view to target views. Imports and layers are matched by normalized name. Reports the actual view or template owners that would change. |
| `revit_copy_cad_overrides` | Copies reviewed CAD import/layer settings from a source view to target views in one safe transaction. Requires approval. |

### Recommended CAD workflow

1. Call `revit_list_cad_imports` for the source or active view.
2. Prepare a narrow `changes` array, or reuse the returned `presetChanges`.
3. Call `revit_preview_set_cad_overrides`.
4. Review requested views, unique settings owners, warnings, and planned categories.
5. Call `revit_set_cad_overrides` with identical arguments and approve it in Revit.

For cross-view copying, use
`revit_preview_copy_cad_overrides` → `revit_copy_cad_overrides`.

`useViewTemplate=true` and `useTargetViewTemplates=true` reproduce CAD Manager's
effective-settings behavior. They modify assigned templates, which can affect
every view using those templates. Set the option to `false` to target project
views directly; Revit may reject settings controlled by a template.

Example change set:

```json
[
  {
    "importName": "site.dwg",
    "layerName": "A-WALL",
    "visible": true,
    "halftone": true,
    "lineColor": "#808080",
    "lineWeight": 2
  }
]
```

## Preview

| Tool | Description |
|---|---|
| `revit_preview_place_views_on_sheets` | Previews which views would be placed on which sheets WITHOUT making changes. Required: viewIds. Optional: sheetIds, allSheets, matchMode (ExactName\|Contains\|Fuzzy\|SheetNumberPrefix\|SheetNumberSuffix\|CustomParameter), fuzzyThreshold, customParamName, skipAlreadyPlaced. |
| `revit_preview_duplicate` | Previews view/sheet/family-type duplication WITHOUT changes. entity=sheets: sourceSheetIds or sourceSheetNumbers; newNumberSuffix (default _COPY), newNameSuffix (default ' - Copy'), keepTitleBlock, copyParameters. entity=views: viewIds; duplicateOption (Duplicate\|DuplicateWithDetailing\|AsDependent), nameSuffix, namePrefix. entity=familyTypes: typeIds (or familyName/typeName); newTypeNames, variants, parameterOverrides, numberOfCopies, nameSuffix, namePrefix. |
| `revit_preview_create_sheets_from_table` | Previews sheet creation from a table WITHOUT changes. Required: rows (array of {sheetNumber, sheetName, ...params}), titleBlockId (use revit_list_titleblocks). Returns valid, conflict, issues per row. |
| `revit_preview_rename` | Previews view/sheet renames WITHOUT changes. mode=FindReplace\|PrefixSuffix\|Template\|RegexFindReplace (params: find/replace, prefix/suffix, template with {Name}). entity=views: viewIds/viewTypes/nameFilter. entity=sheets: sheetIds/nameFilter/numberFilter + target (Name\|Number\|Both). |

## Apply

| Tool | Description |
|---|---|
| `revit_place_views_on_sheets` | Places views on matched sheets. Requires approval. Required: viewIds. Option A (direct): targetSheetId — places ALL views on one specific sheet, no matching needed. Option B (matching): same parameters as revit_preview_place_views_on_sheets. Run preview first. |
| `revit_duplicate` | Duplicates views/sheets/family types. Requires approval. Run revit_preview_duplicate first. entity=sheets: sourceSheetIds or sourceSheetNumbers (empty shell, same titleblock + copied params). entity=views: viewIds; duplicateOption, nameSuffix, namePrefix. entity=familyTypes: typeIds (or familyName/typeName); name the copies with newTypeNames or nameSuffix/namePrefix, and set their type parameters with parameterOverrides or variants — see [Family Types](Tool-Reference-Family-IFC). |
| `revit_create_sheets_from_table` | Creates multiple sheets from a table. Requires approval. Required: rows (array of {sheetNumber, sheetName, ...params}), titleBlockId. Run revit_preview_create_sheets_from_table first. |
| `revit_apply_view_template` | Applies a view template to one or more views. Requires approval. Required: viewTemplateId (from revit_list_view_templates), viewIds or (viewTypes + nameFilter). |
| `revit_set_parameters_bulk` | Sets parameters on multiple views/sheets in one transaction. Requires approval. parameters = name→value map (e.g. {"Märkus": "Rev A"}). entity=views: viewIds or viewTypes+nameFilter, includeTemplates, limit. entity=sheets: sheetIds or sheetNumbers, nameFilter, includeTitleBlockInstance=true also writes parameters the sheet does not have to the title block instance on the sheet. |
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
