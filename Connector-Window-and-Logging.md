# Connector Window and Logging

Open the modeless connector from **RK Tools → MCP Connector**. Revit remains interactive while the window is open.

## Window tabs

| Tab | Purpose |
|---|---|
| **Status** | Connector state, named pipe, active model and view, worksharing state, selection count, active-instance routing, Start/Stop/Panic controls |
| **Pending** | Tool calls awaiting approval, with Approve and Reject controls per request |
| **Activity** | Live history with time, tool, duration, status, result tooltip, log-folder shortcut, and clear action |

The connector saves its normal window position and size locally. Closing or minimizing hides the Revit-owned window; use the ribbon button to restore the same window instance.

## Starting and stopping

- **Start Connector** opens the named-pipe listener and registers the Revit instance.
- **Stop Connector** stops accepting new requests.
- **Panic Stop** rejects pending work and disconnects the connector.
- **Make This Project Active** makes this Revit process the preferred routing target.

The add-in also starts the connector automatically after loading so AppLoader reloads do not require a manual restart.

## Approval Required

With approval enabled, eligible write requests appear in **Pending** before execution. Direct Edit executes eligible actions immediately, but it does not bypass tool-specific destructive-operation policy.

Keep approval enabled for routine company work. Direct Edit is intended for controlled development and administration.

## Multiple Revit instances

Every Revit process owns a unique pipe and instance registration. Requests are routed in this order:

1. explicitly selected process;
2. highest Revit version;
3. most recently started instance.

Use `revit_list_instances` to inspect the current order and `revit_select_instance` or **Make This Project Active** to change it.

## Logs

Activity logs:

```text
%AppData%\RKTools\RevitMCP\Logs\YYYY-MM-DD.jsonl
```

Startup diagnostics:

```text
%LOCALAPPDATA%\RevitMCP_startup.log
```

Each activity record can include the client, tool, status, duration, Revit version, model context, and Revit username. Sanitize project names, paths, and user data before sharing logs in an issue.

Continue to [Safety and Approvals](Safety-and-Approvals) for execution guarantees or [Troubleshooting](Troubleshooting) for common failures.
