# EULE MCP Wiki

EULE MCP connects AI coding assistants to a live Autodesk Revit model through the Model Context Protocol (MCP). It combines a modeless Revit add-in, a local STDIO bridge, explicit approval controls, and a broad set of tools for model queries, electrical engineering, documentation, coordination, QA, reporting, and company workflows.

## Start here

- New user: follow [Getting Started](Getting-Started).
- Revit or add-in developer: read [Architecture](Architecture), [Safety and Approvals](Safety-and-Approvals), and [Compatibility](Compatibility).
- Looking for capabilities: see [Tools and Workflows](Tools-and-Workflows).
- Running company QA: see [Configuration and Company Workflows](Configuration-and-Company-Workflows).
- Building or validating changes: see [Development and Testing](Development-and-Testing).
- Something is not working: see [Troubleshooting](Troubleshooting).

## What the connector can do

The current tool surface covers:

- general element queries, grouping, parameters, selection, and Excel export;
- electrical circuit discovery, editing, QA, dashboards, voltage-drop preparation, and fire-alarm workflows;
- views, sheets, schedules, revisions, placement, naming, and controlled deletion;
- hard-clash and clearance coordination with review and reporting;
- parameter QA, delivery checks, issue reports, HTML dashboards, and reusable skills;
- local file, Excel, standards-index, and scoped configuration operations;
- controlled family generation and IFC Space-to-Room workflows where supported.

For the complete current catalog and example prompts, use the repository [README](https://github.com/RaulKalev/EULE_MCP/blob/main/README.md#available-tools).

## Supported environment

| Revit | Runtime | Status |
|---|---|---|
| Revit 2026 | .NET 8 | Primary target; full feature set |
| Revit 2024 | .NET Framework 4.8 | Primary target; all current tools except IFC Space-to-Room |
| Revit 2021–2025 | .NET Framework 4.8 | Backporting boundary; not every version is packaged or feature-complete |

Supported MCP clients are Claude Code, Codex CLI, and Antigravity CLI. All clients launch the same local `RevitMCP.Bridge.exe`.

## Project principles

- Revit model writes run through `ExternalEvent` and inside a `Transaction`.
- The connector UI is modeless, so Revit remains interactive.
- Write operations are visible to the Revit user and can require explicit approval.
- Destructive view and sheet deletion always requires manual approval.
- Shared and legacy code remains backportable toward Revit 2021 and C# 7.3.
- Company master skills are never modified automatically by an agent.

## Source of truth

The wiki is an entry point. These repository documents remain authoritative for details that evolve with the code:

- [README.md](https://github.com/RaulKalev/EULE_MCP/blob/main/README.md) — capabilities, tools, prompts, and project overview
- [INSTALL.md](https://github.com/RaulKalev/EULE_MCP/blob/main/INSTALL.md) — installation commands
- [TESTING.md](https://github.com/RaulKalev/EULE_MCP/blob/main/TESTING.md) — smoke-test matrix
- [docs/compatibility.md](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/compatibility.md) — framework and language compatibility
- [docs/execution-safety.md](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/execution-safety.md) — queue, approval, cancellation, and transaction guarantees

