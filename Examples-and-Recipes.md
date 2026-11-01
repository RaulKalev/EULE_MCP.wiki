# Examples and Recipes

These examples are starting points for natural-language clients. The client chooses the matching MCP tools and should summarize previews before requesting an approved write.

## Model discovery

```text
List the open Revit instances and tell me which project is active.

Count the active model by category, then show only categories with more than 100 elements.

Inspect the selected elements and include their geometry summary and the parameters containing "ELENEA".
```

## Parameter queries

Find fire-alarm devices in pages of 50:

```json
{
  "category": "Fire Alarm Devices",
  "pageSize": 50,
  "page": 0,
  "includeTypeParameters": false
}
```

Find devices whose normalized parameter contains a value:

```json
{
  "category": "Fire Alarm Devices",
  "filters": [
    {
      "parameterName": "ELENEA_Nimetus",
      "operator": "contains",
      "value": "andur",
      "matchMode": "ContainsNormalized",
      "scope": "InstanceAndType"
    }
  ],
  "returnParameters": [
    "ELENEA_Nimetus",
    "ELENEA_Tootja",
    "ELENEA_Mudel"
  ],
  "limit": 200
}
```

For a safe whole-model first pass, use:

```json
{ "summaryOnly": true }
```

## Grouping and export

```json
{
  "category": "Fire Alarm Devices",
  "groupBy": [
    {
      "type": "Parameter",
      "parameterName": "ELENEA_Nimetus",
      "scope": "InstanceAndType"
    },
    {
      "type": "Parameter",
      "parameterName": "ELENEA_Tootja",
      "scope": "InstanceAndType"
    }
  ],
  "includeElements": false,
  "limit": 5000
}
```

```text
Export the grouped fire-alarm-device results to Excel with Nimetus, Tähis, Tootja, and Mudel columns.
```

## Placing items from a DWG

Layer names differ per project and a 2D drawing carries no mounting height, so the connector asks for both rather than guessing.

```text
Which layers in the imported DWG hold device locations?

Read the points on E-SOCKET-SYM and tell me whether the drawing carries a mounting height.

Place the socket family at every location on E-SOCKET-SYM, 1100 above Level 1.
```

Placing at a level plus an offset — the usual answer when the drawing is flat:

```json
{
  "layers": ["E-SOCKET-SYM"],
  "familyName": "Socket",
  "typeName": "Double",
  "elevationMode": "level",
  "levelName": "Level 1",
  "offsetMm": 1100,
  "applyBlockRotation": true
}
```

Running it again after adding a layer places only the new locations: `skipExisting` is on by default and matches in plan, so devices already at 1100 still match marks drawn at 0.

## Aligning elements against surfaces

```text
Preview moving the selected detectors against the ceiling and tell me what they would land on.

Move them against the ceiling with a 5 mm gap.

The walls come from the linked IFC and are mapped to Generic Models — align these devices to the wall anyway.
```

The last one needs no special argument: surfaces are classified by measured face orientation, not category. When something is not found, check the 3D view the search ran in — it is reported back as `searchViewName`, and an active section box hides geometry from the rays.

## Family types

```text
List the lighting device types with their writable parameters.

Duplicate type 123456 into DN100 and DN150 with matching diameters.

Rename that type to ATS-01 and set its Comments.
```

One source type into several named variants, in a single approved call:

```json
{
  "entity": "familyTypes",
  "typeIds": [123456],
  "variants": [
    { "name": "DN100", "parameters": { "Diameter": "100 mm", "Comments": "Riser" } },
    { "name": "DN150", "parameters": { "Diameter": "150 mm" } }
  ]
}
```

Numbers go through Revit's own display-unit parser, so `"200"` and `"200 mm"` both mean 200 mm in a metric model.

## Tagging

```text
List the tag types available for Fire Alarm Devices.

Preview collision-aware tags for the selected devices using the right-side type and leaders.

Analyze the selected example tag, summarize the learned offset and leader behavior, then tag the other instances like it.
```

## Electrical

```text
List all circuits on panel DB-L1 and show their cable type, load name, and apparent load.

Find circuits without a cable type and prepare an Excel health report.

Preview numbering panel DB-L1 from 1 upward; do not apply anything yet.

Preview assigning the selected data devices to patch panels and show connector and capacity warnings.
```

Create a circuit from the current selection:

```json
{
  "useSelection": true,
  "systemType": "PowerCircuit",
  "panelName": "DB-L1",
  "wireTypeName": "XX_EN_IT_Cat6a"
}
```

## Views and sheets

```text
Find all unplaced floor plans and summarize them by level.

Preview placing the named views on sheets using the "Tender" preset.

Preview renaming the selected views from the supplied mapping table.

Preview deleting the empty sheets and show every dependency before asking for approval.
```

## CAD imports and layers

Inspect the active view before changing anything:

```text
List every CAD import and layer in the active view. Include visibility,
halftone, line color, line weight, and line pattern. Tell me whether the
settings come from the view or its template.
```

Preview a narrow layer change:

```json
{
  "changes": [
    {
      "importName": "site.dwg",
      "layerName": "A-WALL",
      "visible": true,
      "halftone": true,
      "lineColor": "#808080",
      "lineWeight": 2
    }
  ],
  "viewId": 0,
  "useViewTemplate": true
}
```

Copy effective CAD settings between views:

```text
Preview copying all CAD import and layer settings from view 12345 to views
23456 and 34567. Show which view templates would actually be modified.
```

The write tools require approval. Always use the matching preview first,
especially when a view template is the settings owner.

## Coordination

```text
List clashable categories and loaded links.

Detect hard clashes between Electrical Equipment and Mechanical Equipment.

Detect 100 mm clearance clashes between Fire Alarm Devices and Ducts, then create a review view for the first result.

Run the Electrical vs HVAC preset and export the combined report to Excel.
```

## Skills and delivery

```text
Preview the company pre-delivery skill for project 1626 with its project override.

Run the ELENEA Basic QA rule set and return an issue report.

Scan C:\Projects\1626\Export for old revisions, temporary files, and missing required folders.

Compare the delivery folder with the open Revit sheets and the Excel document register, then merge the issues.
```

## Standards lookup

```text
Validate the standards source configuration and list enabled sources.

Search the indexed electrical standards for fire-alarm cable resistance requirements.

Retrieve the selected result with one chunk before and after it.
```

## Write safety

Before an action, ask the client to:

1. state the target Revit process and document;
2. summarize the proposed changes and skipped items;
3. use the matching preview when one exists;
4. wait for Revit approval;
5. validate the result after execution.

## Add a filter to a view and leave the graphics to the user

```text
Create a view filter for Data Devices with no Comments and add it to "01_1.korrus - Side". Show me the preview first, with every view it affects.
```

The view's template controls filters, so the filter goes on the template, and the preview lists the views that get it.

## Colour rooms by a parameter

```text
Draw a filled region in each room on this plan: type "Red" for Koridor, "Green" for Fuajee. Preview first and list the rooms you skip.
```

## Fix a sheet without looking at a picture

```text
Check sheet 5-31 for overlapping text, then read the title block values of all 5-3x sheets and tell me what differs.
```

## Read what a view shows

```json
{ "view": "active", "scope": "annotation", "pageSize": 200, "compact": true }
```

Pass this to `revit_get_elements_info`. Start with `revit_count_elements view=active` on a large view.

Browse the exact names and descriptions in [Tools and Workflows](Tools-and-Workflows).
