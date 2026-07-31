# Element Placement and Annotation

These 20 tools cover placing elements — by hand, from a DWG, or aligned against surfaces — and annotating them: SmartTags-compatible tag discovery and placement, selected-example templates, retagging, detail-line annotation, text and line creation, and dimensions.

## Typical tagging workflow

1. Use `revit_list_tag_types` to discover the available tag family types.
2. Preview with `revit_preview_place_tags` or learn from a selected example with `revit_analyze_selected_tag_template`.
3. Review eligible, skipped, and collision-adjusted placements.
4. Apply through the Revit approval queue.
5. Use `revit_find_managed_tags` and `revit_preview_retag` before normalization.

## Tool reference

| Tool | Description |
|---|---|
| `revit_get_text_notes` | Returns text note elements (text boxes placed via the Revit Text command) from the active document. Default scope is the active view. Pass viewId=0 for all views, or a specific view element ID. Supports text content filtering and selection-based reading. |
| `revit_place_family_instances` | Places instances of a loaded family type at given points (millimetres). Handles model components (level-based) and detail items (view-based) automatically from the family's placement type. Pick the type via typeId, or familyName and/or typeName (partial match; ambiguity returns candidates). Optional per-point rotationDegrees, levelName, viewId (detail items), hostElementId (hosted families). Requires approval; reversible via Revit Undo. |
| `revit_list_tag_types` | Lists loaded IndependentTag family types. Optionally filters by tagCategoryId and resolves Left/Right/Up/Down family-type variants using directionKeyword. |
| `revit_find_managed_tags` | Finds tags carrying the SmartTags-compatible management marker in a graphical view. Filters by tagIds or referenced host elementIds and returns type, reference, leader, orientation, head, creator, version, and timestamp data. |
| `revit_preview_place_tags` | Read-only preview of the SmartTags-compatible batch placement pipeline. Supports IDs, current selection, or all elements of one category; nine anchors; direction-specific tag types; leaders; rotation; duplicate skipping; and collision avoidance. |
| `revit_place_tags` | Places SmartTags-compatible IndependentTags using IDs, current selection, or all visible elements of one category. Supports nine anchors, direction-specific tag types, leader/orientation/rotation settings, host rotation detection, duplicate skipping, two-pass collision avoidance, and managed-tag metadata. Requires approval and is reversible with one Revit Undo. |
| `revit_analyze_selected_tag_template` | Analyzes one selected example IndependentTag and its referenced FamilyInstance without changing Revit. Learns exact tag type, host-local right/front offsets, placement side/distance, anchor, rotation behavior, orientation, and leader geometry; previews matching targets with counts, skip reasons, warnings, and pagination. Use before revit_apply_selected_tag_template. |
| `revit_apply_selected_tag_template` | Tags matching FamilyInstances like one selected example IndependentTag. Re-analyzes the live source, validates optional analyzedTemplateJson, and reconstructs head/leader positions from host-local right/front offsets so rotated, flipped, and mirrored targets preserve the visual rule. Uses the exact example tag type. Existing matching tags are skipped by default. Requires approval; successful placements are one Revit Undo operation. |
| `revit_preview_retag` | Previews SmartTags-compatible retag/normalize adjustments for managed tags without changing Revit. Filter by viewId, tagIds, or referenced elementIds; with no filters, previews every managed tag in the view. |
| `revit_retag` | Applies SmartTags-compatible retag/normalize adjustments to managed tags. Filter by viewId, tagIds, or referenced elementIds; with no filters, adjusts every managed tag in the view. Requires approval and supports Revit Undo. Use revit_preview_retag first. |
| `revit_annotate_detail_lines` | Places one loaded Detail Items family type at detail-line midpoints. Targets come from detailLineIds, current selection, or all detail lines in a view. Supports offset direction and optional alignment to each line. Requires approval and is reversible. |
| `revit_create_text_notes` | Creates text notes in a view at given positions (millimetres, model coordinates). Uses the view's default text note type unless typeId or typeName is given. Requires approval; reversible via Revit Undo. |
| `revit_create_lines` | Creates straight lines from segments given in millimetres. kind='detail' draws view-specific detail lines in a view (viewId, default active); kind='model' draws model lines in 3D space — each segment automatically gets a sketch plane that contains it. Optional lineStyle name applied to all created lines. Requires approval; reversible via Revit Undo. |
| `revit_list_dimension_types` | Lists all dimension types in the model with their style (Linear, Angular, Radial, Diameter, ArcLength, SpotElevation, SpotCoordinate, SpotSlope). Use typeId as dimensionTypeId in revit_place_dimensions. Optional styleFilter narrows by style name. |
| `revit_place_dimensions` | Places dimensions in a view. Requires approval; reversible via Revit Undo. kind: aligned \| horizontal \| vertical (2+ elementIds → one dimension across all) \| angular (exactly 2 linear elements) \| radial \| diameter \| arcLength (arc elements, one dimension each; Revit 2025+) \| spotElevation \| spotCoordinate (one spot per element, with leader). References are auto-extracted from walls, grids, levels, reference planes, model/detail lines, and family instances with reference planes. offsetMm sets the distance of the dimension line / leader bend from the elements; leaderLengthMm sets the spot-dimension leader segment length. |

## Placing items from a DWG

Electrical and layout drawings already carry the device locations as blocks, POINT entities, or circles. These tools read those marks and place a family at each one.

Two things are never guessed, because both differ per project: **which layers hold the locations** (layer naming is a per-office convention) and **what height to place at** (a 2D drawing carries no mounting height). Both are required arguments on the write tool, and the read tool exists to give you what you need to ask the user.

| Tool | Description |
|---|---|
| `revit_get_cad_placement_points` | Reads candidate placement locations out of an imported or linked DWG. Call WITHOUT layers first: it returns every CAD layer with counts of block inserts, points, circles, curves and text, plus the height range each sits at — show that to the user and ask which layers hold the locations, and whether a mounting height is needed. Call again WITH layers to get the points in millimetres, including the rotation carried over from block references. Read-only. |
| `revit_preview_place_from_cad` | Previews placing a family at every location a DWG marks, WITHOUT changing the model. Same arguments as revit_place_from_cad. Returns how many instances would be created, how many locations already have one, the elevation they would land at, and a sample of the points. |
| `revit_place_from_cad` | Places a family at every location an imported DWG marks — block inserts, points, or circles on the layers you name. Requires approval. Layer names differ per project, so ask the user which layers hold the locations. A 2D drawing carries no mounting height, so elevationMode must be stated: 'dwg' keeps the drawing height, 'level' takes levelName + offsetMm, 'explicit' takes an absolute elevationMm. skipExisting (default true) means re-running tops the model up instead of doubling every location. Run revit_preview_place_from_cad first. |

Workflow:

1. `revit_get_cad_placement_points` with no `layers` — every layer with its per-source counts. `placeable` marks the layers carrying blocks, points, or circles; a curves-and-text layer is a drawing layer, not a locations layer.
2. The same tool with `layers` — the points, plus an `elevation` block that says when every point sits at one height, which is the cue to ask for a mounting height.
3. `revit_preview_place_from_cad`, then `revit_place_from_cad`.

Marks closer together than `mergeToleranceMm` (default 1 mm) collapse into one location, so a symbol drawn as a block around a circle is one device rather than two, and the survivor keeps the block's rotation. `skipExisting` compares plan position only, so devices already placed at 1100 still match marks drawn at 0.

See [`docs/place-from-cad.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/place-from-cad.md) for the full reference.

## Aligning elements against surfaces

Moves elements until they sit against the nearest wall, ceiling, floor — or whatever is closest. Surfaces are found by ray casting through the host model and every loaded link, then classified by **measured face orientation rather than category**, because a linked IFC routinely maps walls and slabs onto Generic Models or whatever the exporter chose.

| Tool | Description |
|---|---|
| `revit_preview_align_elements` | Previews moving elements against the nearest wall, ceiling, floor, or whatever is closest, WITHOUT changes. Same arguments as revit_align_elements. Returns per element the surface it would land on (kind, source model, category, current gap, move distance) plus the other surfaces found in range, so a linked IFC that maps walls onto Generic Models can be checked before moving anything. |
| `revit_align_elements` | Moves elements until they sit against the nearest wall, ceiling, floor, or whatever is closest. Requires approval. Surfaces are found by ray casting through the host model and loaded links, and classified by face orientation rather than category, so walls and slabs a linked IFC mapped onto Generic Models are still found. Run revit_preview_align_elements first. |

Points worth knowing:

- The move accounts for each element's own size along the search direction, so elements end up **touching** the surface rather than centred on it. `gapMm` leaves a clearance; a negative value embeds.
- Only host-model elements can be moved. Elements inside a link are read-only in Revit.
- Ray casting only sees geometry visible in a 3D view. The view used is reported back, and an active section box is warned about — that is the first thing to check when a target is not found.
- `rotateToSurface` (off by default) turns family instances square to the wall they land on.

See [`docs/alignment.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/alignment.md) for the full reference.

## Selected-example templates

Place one tag manually, select it, and analyze it before applying the template. The connector preserves its type, host-local offset, rotation behavior, orientation, and leader geometry. Linked, ambiguous, and multi-host source tags are rejected safely.
