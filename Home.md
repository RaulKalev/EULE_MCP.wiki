# EULE MCP

**EULE MCP** is a local Model Context Protocol connector for Autodesk Revit. It lets supported AI clients inspect an open model, run discipline-specific checks, prepare reports, and perform controlled changes through Revit's supported API execution path.

The system consists of a modeless Revit add-in, a local STDIO bridge, per-Revit-process named pipes, explicit approval controls, and 384 exposed MCP tools.

## Choose a starting point

| I want to… | Start here |
|---|---|
| Install and connect EULE MCP | [Getting Started](Getting-Started) |
| Deploy it to a team | [Installation and Deployment](Installation-and-Deployment) |
| Understand the connector window | [Connector Window and Logging](Connector-Window-and-Logging) |
| Browse everything it can do | [Tools and Workflows](Tools-and-Workflows) |
| Copy practical prompts and JSON | [Examples and Recipes](Examples-and-Recipes) |
| Understand approvals and model safety | [Safety and Approvals](Safety-and-Approvals) |
| Configure company QA workflows | [Configuration and Company Workflows](Configuration-and-Company-Workflows) |
| Develop or extend the connector | [Architecture](Architecture) and [Development and Testing](Development-and-Testing) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## Capability map

| Area | Exposed tools | Documentation |
|---|---:|---|
| General queries and model interaction | 27 | [Reference](Tool-Reference-General-Queries) |
| Element placement and annotation | 26 | [Reference](Tool-Reference-Tagging-Annotation) |
| Electrical | 47 | [Reference](Tool-Reference-Electrical) |
| Views, sheets, CAD, and documentation | 31 | [Reference](Tool-Reference-Documentation) |
| Coordination and clash detection | 15 | [Reference](Tool-Reference-Coordination) |
| Skills and parameter QA | 16 | [Reference](Tool-Reference-Skills-QA) |
| Issue reports and delivery QA | 6 | [Reference](Tool-Reference-Reports-Delivery) |
| Standards lookup | 5 | [Reference](Tool-Reference-Standards) |
| Files, Excel, and configuration | 16 | [Reference](Tool-Reference-Files-Excel-Configuration) |
| Family types, family creation, and IFC | 10 | [Reference](Tool-Reference-Family-IFC) |
| View filters | 13 | [Reference](Tool-Reference-View-Filters) |
| Filled regions | 8 | [Reference](Tool-Reference-Filled-Regions) |
| Graph, plans, jobs, checkpoints, schedules and other areas | 164 | [Repository docs](Tools-and-Workflows#documented-in-the-repository) |
| **Total** | **384** | [Complete catalog](Tools-and-Workflows) |

## Supported environment

| Revit | Runtime | Status |
|---|---|---|
| Revit 2026 | .NET 8 | Primary target; full feature set |
| Revit 2024 | .NET Framework 4.8 | Primary target; all current tools except IFC Space-to-Room |
| Revit 2021–2025 | .NET Framework 4.8 | Backporting boundary; not every version is packaged or feature-complete |

Supported clients are Claude Code, Codex CLI, and Antigravity CLI. They all launch the same local `RevitMCP.Bridge.exe`.

## Design principles

- Revit model writes run through `ExternalEvent` and inside a `Transaction`.
- The connector window remains modeless so Revit stays interactive.
- Write requests are visible to the Revit user and can require approval.
- Destructive operations remain approval-gated.
- Detailed queries use pagination, narrowing requirements, and response guards.
- Company master skills are never modified automatically by an agent.
- The bridge and add-in stay local; no cloud model upload is required by the connector.

## Documentation sources

The wiki is the user and developer documentation hub. Repository documents remain the deeper source for implementation-sensitive policies:

- [`INSTALL.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/INSTALL.md) — installer commands and manifests
- [`TESTING.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/TESTING.md) — smoke-test matrix
- [`docs/execution-safety.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/execution-safety.md) — execution guarantees
- [`docs/compatibility.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/compatibility.md) — framework and API compatibility
- [`docs/cad-management.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/cad-management.md) — CAD import/layer tool schema and safety behavior

The exposed tool catalog is derived from `RevitMCP.Bridge/RevitMcpTools.cs`; add-in registrations that are consolidated behind one MCP schema are not counted as separate client-facing tools.
