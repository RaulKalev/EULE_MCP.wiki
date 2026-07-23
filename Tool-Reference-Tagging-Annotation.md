# Tagging and Annotation

These 15 tools provide SmartTags-compatible tag discovery and placement, selected-example templates, retagging, detail-line annotation, text and line creation, and dimensions.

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

## Selected-example templates

Place one tag manually, select it, and analyze it before applying the template. The connector preserves its type, host-local offset, rotation behavior, orientation, and leader geometry. Linked, ambiguous, and multi-host source tags are rejected safely.
