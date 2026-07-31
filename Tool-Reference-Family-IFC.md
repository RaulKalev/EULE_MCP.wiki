# Family Types, Family Creation, and IFC Space-to-Room

These 10 tools cover working with family types inside a project, creating Detail Item families from DWG, and converting linked IFC spaces into native Revit rooms.

## Family types

Find a type, duplicate it, name the copy, and set its type parameters — plus rename and re-parameterise types that already exist. Both loadable family types (`FamilySymbol`) and system types (`WallType`, `DuctType`, `TextNoteType`, …) are supported.

| Tool | Description |
|---|---|
| `revit_list_family_types` | Lists family types (loadable family symbols and system types) in the active document, with the typeIds used by revit_duplicate (entity=familyTypes) and revit_edit_family_types. Filter by category, familyName, typeName or typeIds. Options: includeSystemTypes, includeLoadableTypes, includeInstanceCounts, includeParameters (writable type parameters and their current values), limit (default 100). |
| `revit_preview_edit_family_types` | Previews family type renames and type parameter edits WITHOUT changes. Same arguments as revit_edit_family_types. Returns the planned name change plus, per parameter, its current value, whether it is writable, and whether the new value parses. |
| `revit_edit_family_types` | Renames family types and sets their type parameter values. Requires approval. Either edits ([{typeId, newName, parameters}], each type gets its own name and values) or typeIds/familyName/typeName with newName and/or parameters applied to all of them. Numeric values are written in project display units ('200' or '200 mm'). Renaming a type changes it for every placed instance. Run revit_preview_edit_family_types first. |

Duplication runs through the shared duplicate tools with `entity=familyTypes`: `revit_preview_duplicate` and `revit_duplicate`, documented in [Views, Sheets, and CAD](Tool-Reference-Documentation). Name the copies with `newTypeNames` or `nameSuffix`/`namePrefix`, and set their values with `parameterOverrides` — or use `variants` (`[{name, parameters}]`) to turn one source type into several named variants with differing values in a single approved call.

Points worth knowing:

- Numeric values go through Revit's own display-unit parser, so `"200"` and `"200 mm"` mean what they say in the project's units.
- Type names must be unique inside their family. A copy whose name is taken gets a numeric suffix and the change is reported; renaming an existing type onto a taken name is blocked rather than silently altered.
- `requireAllParameters` rolls a copy back if any of its parameters cannot be set, so the model never keeps a half-configured type.

See [`docs/family-types.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/family-types.md) for the full reference.

## Family creation

| Tool | Description |
|---|---|
| `revit_create_panel_schematic_symbol_from_dwg` | Creates a Detail Item family (.rfa) from a local DWG file using a company preset. The family is saved to the output folder and is NOT loaded into the active project. Required: dwgPath (full path to .dwg), userDefinedName (used after the Kilp_ prefix). Optional: presetName (default "DefaultPanelSchematicSymbol"), outputFolder (override). If the target file already exists, a _01/_02 version suffix is applied. Requires approval. |

## IFC Space-to-Room

IFC conversion is a staged workflow: discover links, preview spaces, inspect geometry, convert, validate, and only then synchronize selected metadata.

| Tool | Description |
|---|---|
| `ifc_list_links` | Lists all Revit link instances in the active document and identifies which are likely derived from an IFC model (based on name/path heuristics). Returns linkInstanceId values that can be passed to ifc_preview_spaces. Phase 1: read-only. |
| `ifc_preview_spaces` | Inspects a linked IFC model and returns all detected IFC Space candidates with metadata (GUID, number, name, building storey), the nearest host Level match by elevation, an optional comparison against existing Rooms in the host document (using Level + Number + Name only — no shared parameters), and a per-space conversion readiness status. By default only elements with a confirmed IfcSpace type parameter are returned; set includeProbable=true to also include elements with only generic IFC-origin markers (IfcGUID, IfcName, etc.) — these are flagged detectionConfidence='Probable' and canConvertLater=false. Call ifc_list_links first to get a valid linkInstanceId. Phase 1: strictly read-only — does not create rooms, room separation lines, shared parameters, or any other model elements. |
| `ifc_preview_space_geometry` | Extracts geometry from linked IFC Space elements (Generic Models / DirectShapes) and returns per-space geometry readiness results: solid detection, bottom horizontal face selection, footprint CurveLoop extraction, approximate area in m², and an interior placement point for later Room placement. If linkedElementIds is omitted, all IFC Space candidates in the link are processed. Set includeLoopCoordinates=true to receive tessellated XY coordinates for each loop (increases response size). Only items with status=GeometryReady are eligible for Phase 3 room creation. Phase 2: strictly read-only — does not create rooms, room separation lines, shared parameters, or any other model elements. |
| `convert_ifc_spaces_to_rooms` | Phase 3 — Converts linked IFC Space elements into native Revit Rooms. For each IFC Space: extracts the floor-plan footprint (solid → bottom face → CurveLoop), matches to a host Level by elevation, creates Room Separation Lines from the boundary, and places a Room at an interior placement point. Number and Name are written from IFC metadata using built-in Room fields only (no shared parameters, no IFC GUIDs, no Comments, no Extensible Storage). Existing Rooms (matched by Number + Name + Level) are never overwritten. One failed space never aborts the whole batch — each space has its own transaction. Set dryRun=true to validate all spaces without making any model changes. duplicateMode: 'skip_existing' (default) skips exact Number+Name+Level matches AND Number+Level conflicts (different Name); 'skip_conflicts' is an alias for skip_existing; 'allow_conflicts' only skips exact matches, permitting creation when Number+Level conflict but Name differs. By default, auto-collected elements must have a confirmed IfcSpace type; set allowProbableConversion=true to also process probable candidates (with advisory warnings). By default, floor-plan views are NOT created automatically; set allowCreateMissingBoundaryViews=true to create minimal views when none exist for a Level. Recommended workflow: ifc_list_links → ifc_preview_spaces → ifc_preview_space_geometry (to identify GeometryReady spaces) → convert_ifc_spaces_to_rooms with dryRun=true to confirm → convert_ifc_spaces_to_rooms with dryRun=false to commit. |
| `validate_ifc_space_room_conversion` | Phase 4 — Compares linked IFC Space elements against existing native Revit Rooms using built-in fields only (Level, Number, Name, Location, Area). Returns per-space match confidence (High/Medium/Low/Ambiguous/None), location and area deltas (mm / %), detected possible renames, geometry changes, and missing Rooms. Read-only — makes no model changes. Confidence levels: High = same Level+Number+Name; Medium = same Level + one of Number/Name + location/area within tolerance; Low = same Level + location/area only; Ambiguous = multiple plausible matches; None = MissingRoom. Recommended workflow: run this after convert_ifc_spaces_to_rooms to verify results, or to identify stale data after IFC model updates. Then use sync_ifc_space_room_data to apply controlled updates. |
| `sync_ifc_space_room_data` | Phase 4 — Updates built-in Room Number and/or Name for selected Rooms to match their corresponding IFC Space's current metadata. Only Room.Number and Room.Name (built-in fields) are written — no shared parameters, no IFC GUIDs, no Comments, no Extensible Storage. Defaults to dryRun=true. Set dryRun=false only after previewing planned changes. Ambiguous matches are always blocked. Medium-confidence updates require allowMediumConfidenceUpdates=true. Low-confidence updates require allowLowConfidenceUpdates=true (strongly discouraged). Each item is updated in its own transaction — one failure never aborts the batch. items format: [{linkedElementId, roomId, updateName, updateNumber}]. Recommended workflow: validate_ifc_space_room_conversion → sync_ifc_space_room_data dryRun=true → sync_ifc_space_room_data dryRun=false. |

## Compatibility

IFC Space-to-Room is available in the Revit 2026 target and intentionally excluded from the Revit 2024 `net48` build. Geometry and room-creation results must be reviewed in Revit before relying on synchronized room data.
