# Troubleshooting

## Quick checks

1. Confirm a Revit project is open.
2. Open **RK Tools → MCP Connector** and verify the status is **Running**.
3. Ask the client to call `revit_get_connection_status`.
4. If several Revit instances are open, call `revit_list_instances` and select the intended one.
5. Check the activity and startup logs listed below.

## Common problems

| Symptom | Check |
|---|---|
| Ribbon button is missing | Verify the `.addin` manifest is in the correct Revit-version folder and points to the matching target DLL |
| Add-in appears twice | Do not use AppLoader and a permanent `.addin` manifest simultaneously |
| Bridge cannot connect | Start the connector in Revit and verify a live instance registration exists |
| Client cannot see MCP tools | Re-run the client registration script, verify its MCP configuration, and restart the client |
| `Transport closed` | Start a new client session so it launches a fresh bridge process |
| Calls reach the wrong model | Check `revit_list_instances`, then pin this session with `revit_select_instance` |
| "The pinned Revit instance is not reachable" | The shared default names a closed Revit, or this session's pin does. Pin the running one with `revit_select_instance`, or click **Make This Project Active** in it |
| Approval is rejected | The document, model change stamp, selection, or ten-minute approval window may have changed; preview and submit again. A delete only needs its document open, for 24 hours |
| `imageTransform` is null | The view has no active crop, is a 3D view, or hides Lines; `imageTransformNote` says which. Pass `bboxMm` or `cropToRoom` for a plan, or crop the view |
| Write reports `transaction_failed` | Inspect the Revit failure message and journal; the transaction did not commit |
| Revit 2024 lacks IFC Space-to-Room | This feature is intentionally excluded from the `net48` target |
| Build uses the wrong SDK | Check `global.json` and the output of `dotnet --version` |

## Logs

Activity logs:

```text
%AppData%\RKTools\RevitMCP\Logs\YYYY-MM-DD.jsonl
```

Startup log:

```text
%LOCALAPPDATA%\RevitMCP_startup.log
```

Revit journals:

```text
%LOCALAPPDATA%\Autodesk\Revit\Autodesk Revit <version>\Journals\
```

Activity-log records include the client, tool, status, duration, Revit version, model context, and Revit user information. Review logs before retrying a write so repeated failures do not create partial duplicate work.

## Reporting bugs

Open a [GitHub issue](https://github.com/RaulKalev/EULE_MCP/issues) with:

- Revit version and add-in target (`net48` or `net8.0-windows`);
- client and bridge registration method;
- exact tool or prompt and sanitized arguments;
- structured error response;
- relevant sanitized activity-log and journal excerpts;
- whether multiple Revit instances were open;
- minimal reproduction steps and expected behavior.

Remove project-sensitive paths, model names, usernames, and company data before attaching logs.

