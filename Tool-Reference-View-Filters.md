# View Filters

These 13 tools create, edit and delete view filters and apply them in Visibility/Graphics and in view templates. The usual workflow: an agent creates the filters and adds them to views or templates, and the user sets colours or hiding later. Setting graphics through the tools is available but never required.

## Workflow

1. `revit_list_filterable_parameters` for the categories, to see which parameters and operators a filter can use.
2. `revit_preview_create_view_filters`, then `revit_create_view_filters`.
3. `revit_preview_apply_view_filters` shows which view or template each filter goes on, and the views it affects.
4. `revit_apply_view_filters`, with or without graphics.

## Rules

A rule filter takes any nesting of `and` and `or` groups, with every operator Revit offers for that parameter type. Selection filters hold a fixed set of elements. Everything Revit would refuse is reported in the preview with a status code, before anything is written.

```json
{
  "name": "Devices without a mark",
  "categories": ["Data Devices"],
  "rules": {
    "and": [
      { "parameter": "Comments", "operator": "hasNoValue" },
      { "or": [
        { "parameter": "Mark", "operator": "beginsWith", "value": "Z" },
        { "parameter": "Mark", "operator": "hasNoValue" }
      ] }
    ]
  }
}
```

## View templates

- A template can be the target directly.
- If a view's filters are controlled by its template, the filter goes on the template, and the preview names the template and lists every view it affects.
- If the template does not control filters, the filter goes on the view.

## Copying between projects

Filters are matched by name; categories, parameters and rule values are resolved in the target. Anything missing is reported in `unresolved` and never created silently. A selection filter's elements cannot transfer, so its members are reported as not copied. `ifExists` takes `reuse` (default), `overwrite`, `skip` or `fail`.

## Tool reference

| Tool | Description |
|---|---|
| `revit_list_view_filters` | Lists the view filters of the document: id, name, kind (rule \| selection), categories, the rule tree (the shape revit_create_view_filters takes) or the member element ids, and which views and templates use each, including the views that get it through a template. |
| `revit_list_filterable_parameters` | Lists the parameters a view filter on the given categories can use (those common to all of them, as in Revit's Filters dialog): id, name, builtIn, sharedGuid, valueKind (Text, Integer, YesNo, Number, ElementId) and the operators it takes. Without categories it lists the filterable categories. |
| `revit_get_view_filters` | For a view or view template: the filters in effect in order (the list in the Filters tab, top first; order decides which override wins), with enabled, visible and graphics, and the controlling template when it decides the view's filters (source: view \| template). |
| `revit_preview_create_view_filters` | Previews revit_create_view_filters without changing the model. Reports per filter willCreate \| skipped \| invalid \| failed, with every problem as a code and reason: filter_name_exists, duplicate_name_in_request, invalid_filter_name, no_categories, category_not_found, category_not_filterable, parameter_not_filterable, parameter_ambiguous, operator_unknown, operator_not_valid_for_type, rule_value_missing, rule_value_invalid, rule_value_not_found, rule_not_acceptable, element_not_found, and revit_refused from a trial run. |
| `revit_create_view_filters` | Creates view filters: rule filters with any nesting of AND and OR groups, and selection filters (a fixed set of elements). They are not added to any view: use revit_apply_view_filters. Requires approval. One transaction, one undo; each filter in its own sub-transaction (atomic=true undoes all on any failure). Returns per filter {index, name, status, code, reason, filterId}. Run revit_preview_create_view_filters first. |
| `revit_preview_edit_view_filters` | Previews revit_edit_view_filters without changing the model. Reports per edit willEdit \| invalid \| failed with a code and reason, the views and templates using the filter, and rule_parameter_not_applicable when new categories would lose a rule. |
| `revit_edit_view_filters` | Edits view filters: rename, change categories or rules, change a selection filter's members. Every view and template using a filter changes with it. Requires approval. One transaction, one undo (atomic=true undoes all on any failure). Run revit_preview_edit_view_filters first. |
| `revit_preview_delete_view_filters` | Previews revit_delete_view_filters without changing the model: for each filter every view and template using it, and the views that get it through a template. Reports filter_not_found for names that do not exist. dryRun=true (default) also tries it in a rolled-back transaction. |
| `revit_delete_view_filters` | DESTRUCTIVE: permanently deletes view filters. They disappear from every view and template using them. Always requires manual approval in Revit, which Direct Edit does not bypass. One transaction, one undo. Run revit_preview_delete_view_filters first and show the user its list of uses. |
| `revit_preview_apply_view_filters` | Previews revit_apply_view_filters without changing the model: 'targets' says where the change lands (a view whose template controls its filters sends it to the template; the preview names the template and lists every view it affects), 'operations' gives each add, update, remove and order a status and code (filter_not_found, view_not_found, view_cannot_have_filters, pattern_not_found, graphics_invalid, order_filter_not_applied, filter_already_applied, filter_not_applied, revit_refused). |
| `revit_apply_view_filters` | Adds or removes view filters in Visibility/Graphics of views and view templates, and sets their order. Graphics are optional: with none a filter is added with no overrides, ready for the user to set. A view whose template controls its filters sends the change to the template; a template can also be named directly. Requires approval. One transaction, one undo (atomic=true undoes all on any failure). Run revit_preview_apply_view_filters first. |
| `revit_preview_copy_view_filters` | Previews revit_copy_view_filters without changing either model. Filters are matched by name; categories and parameters are resolved in the target. 'unresolved' names every category, parameter, rule value and pattern the target does not have; a filter with an unresolved category, parameter or value is not created. A selection filter's members are reported as not copied. 'targets' lists every view a template target affects. |
| `revit_copy_view_filters` | Copies view filters and their settings between views, templates and open projects, matching by name and resolving categories and parameters in the target. The source is never changed. Requires approval. One transaction in the target, one undo (atomic=true undoes all on any failure). Run revit_preview_copy_view_filters first: it reports what the target does not have. |

Deleting a filter always needs manual approval, and Direct Edit does not bypass it. Details are in [`docs/view-filters.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/view-filters.md).
