# Filled Regions

These 8 tools draw, read and change filled regions and manage their types, from direct input or from rules. Moving, copying and deleting regions use the existing element tools.

## Shapes

One call takes several specs, each with a view, a type and one shape:

- `loops`: closed point lists in model mm, with extra loops as holes;
- `rectangle`: `from` and `to`, or `center`, `widthMm`, `heightMm`;
- `room`: a room boundary, also from a linked model, moved by the link's transform;
- `detailLines`: existing lines, in any order;
- `element`: an element's bounding box.

`paddingMm` grows a shape; a negative value shrinks it. In a section or elevation, points need `z`, or use `space: "view"` with `u` and `v` along the view's right and up directions.

## Rules

A rule picks the sources, the shape and the type: for example a region in each room of a level, with the type chosen by a room parameter. A value with no mapped type is listed in `skippedSources`, and never given a guessed type. The preview lists every region a rule would create.

```json
{
  "view": "Plan 1",
  "source": { "kind": "rooms", "level": "1.korrus", "inView": "Plan 1" },
  "typeMap": { "parameter": "Name", "map": { "Koridor": "Red", "Fuajee": "Green" } }
}
```

## Changing a region

Changing the type or parameters keeps the element id. The Revit API cannot edit a region's boundary, so a reshape replaces the element: it keeps the type, view and parameters, returns an `idMap` of old to new ids, and warns about tags and dimensions that may be lost. The new region goes on top of the view's draw order.

## Tool reference

| Tool | Description |
|---|---|
| `revit_list_filled_regions` | Lists filled and masking regions in a view, of a type or by elementIds (with none of these: every region up to limit). Per region: id, view, type, isMasking, areaM2 (Revit's Area), loops (closed point lists in model mm with u/v and arcMid, the format revit_create_filled_regions takes) and instance parameters. |
| `revit_list_filled_region_types` | Lists filled region types: foreground and background pattern and colour, line weight, isMasking and instanceCount; with includePatterns (default true) also the fill patterns and the line styles a filled region can use. |
| `revit_preview_create_filled_regions` | Previews revit_create_filled_regions without changing the model: every region a spec or rule would create (view, type, outlines, holes, area, extent), status willCreate \| invalid \| skipped with a code (loop_open, loop_self_intersecting, loops_intersect, hole_outside_outer, view_not_supported, boundary_not_in_view_plane, coordinate_z_required, type_not_found, ...), skippedSources and unmappedValues of rules. dryRun=true (default) also tries the creation in a rolled-back transaction. |
| `revit_create_filled_regions` | Creates filled regions in plans, sections, elevations, drafting views and sheets, from direct specs (coordinates with holes, rectangles, host or linked room boundaries, detail lines, element boxes) or rules (a region per room or element, with one type or a parameter value to type map). Requires approval. One transaction, one undo; each region in its own sub-transaction (atomic=true undoes all on any failure). Returns newRegionIds and per region {index, status, code, regionId, view, type, areaM2, revitAreaM2}, plus skippedSources. Max 500 regions. Run revit_preview_create_filled_regions first. |
| `revit_preview_edit_filled_regions` | Previews revit_edit_filled_regions without changing the model: per edit status willEdit \| invalid with a code (region_not_found, not_a_filled_region, loop_open, loop_self_intersecting, type_not_found, parameter_not_settable, region_in_group, region_owned_by_other, ...), the type and parameter changes, keepsId, and for a reshape the new boundary and the attached tags and dimensions that may be lost. dryRun=true (default) also tries the edits in a rolled-back transaction. |
| `revit_edit_filled_regions` | Changes filled regions. Type, line style and parameters keep the element id. The Revit API cannot edit a boundary, so a reshape creates a new region and deletes the old one: it keeps type, view and parameters, returns idMap [{oldId, newId}] and reports the tags and dimensions on the old region as lost. Plans never cover a reshape, because it deletes. Requires approval. One transaction, one undo. Run revit_preview_edit_filled_regions first. |
| `revit_preview_set_filled_region_types` | Previews revit_set_filled_region_types without changing the model: per type from/to per field, a status code (type_not_found, type_name_exists, pattern_not_found, pattern_not_valid, line_weight_not_valid, masking_not_valid) and affectedRegions, every region of the type by view. dryRun=true (default) also tries the changes in a rolled-back transaction. |
| `revit_set_filled_region_types` | Creates filled region types by duplicating an existing one and edits types: foreground and background pattern and colour, line weight, masking, name. A type edit changes every region of the type. Requires approval. One transaction, one undo. Run revit_preview_set_filled_region_types first: it lists the regions affected. |

Details are in [`docs/filled-regions.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/filled-regions.md).
