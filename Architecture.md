# Architecture

EULE MCP keeps the AI client outside the Revit process and funnels all Autodesk API work through Revit's supported execution mechanism.

```text
Claude Code / Codex / Antigravity CLI
                |
                | MCP JSON-RPC 2.0 over STDIO
                v
       RevitMCP.Bridge.exe
                |
                | Named pipe per Revit process
                v
       RevitMCP.Addin.dll
                |
                | ExternalEvent
                v
         Active Revit model
```

## Solution projects

| Project | Role |
|---|---|
| `RevitMCP.Core` | Shared contracts, instance registry, logging models, and safety primitives; no Autodesk dependency |
| `RevitMCP.Addin` | Multi-target Revit add-in, pipe server, tool implementations, approval system, and modeless WPF UI |
| `RevitMCP.Bridge` | .NET console MCP server that forwards calls between STDIO and the selected named pipe |
| `RevitMCP.Config` | Default configuration and installation/publishing scripts |
| `RevitMCP.Setup` | WPF setup and team deployment manager |
| `RevitMCP.Tests` | xUnit tests for pure logic that does not require a running Revit process |

## Request lifecycle

1. An MCP client launches the bridge and calls a tool.
2. The bridge validates and serializes the request.
3. Instance discovery selects a live Revit process unless a pipe is pinned explicitly.
4. The add-in dispatches Revit work into its bounded `ExternalEvent` queue.
5. Read tools execute on the Revit API thread. Write tools may enter the approval queue first.
6. A write tool revalidates its captured context and runs inside a transaction.
7. A structured success or error result returns over the named pipe and STDIO.

Background-only tools use a separate serialized lane. Only tools audited not to access any Autodesk API object may implement `IBackgroundMcpTool`.

## Multiple Revit instances

Each Revit process owns a pipe named with its Revit version and process ID and registers under:

```text
%LOCALAPPDATA%\RevitMCP\Instances
```

Default selection order is:

1. the instance explicitly selected by the user;
2. the highest Revit version;
3. the most recently started instance.

Stale registrations are pruned. Supplying `--pipe <name>` to the bridge pins it to a specific pipe and disables normal discovery.

## UI boundary

The Revit WPF window is modeless and uses MaterialDesignInXaml resources with light and dark themes. UI code does not write directly to `Document`; model mutations are delegated to the external-event and transaction infrastructure.

See [Safety and Approvals](Safety-and-Approvals) for queue limits and execution guarantees.

