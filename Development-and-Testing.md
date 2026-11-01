# Development and Testing

## Build and unit tests

From the repository root:

```powershell
dotnet restore RevitMCP.slnx --locked-mode
dotnet build RevitMCP.slnx -c Release --no-restore
dotnet test RevitMCP.Tests\RevitMCP.Tests.csproj -c Release --no-build
```

Package versions and lock files are reviewable inputs. Do not casually regenerate dependency graphs as part of an unrelated change.

## Development loop

For add-in work, a typical loop is:

1. build the matching add-in target in Debug;
2. load or reload the DLL with ricaun AppLoader;
3. open the modeless MCP Connector window;
4. run a narrow read-only connection check;
5. exercise the changed tool with a controlled test model;
6. verify approval, transaction, logging, and cancellation behavior when applicable.

## Test boundaries

`RevitMCP.Tests` links pure-logic source files that have no Autodesk dependency. Keep domain parsing, planning, policy, mapping, and validation logic separable from Revit API calls so it can be covered by xUnit.

Revit integration behavior still needs manual smoke testing because the unit-test project does not host Revit.

## Smoke-test strategy

Use [TESTING.md](https://github.com/RaulKalev/EULE_MCP/blob/main/TESTING.md) as the current matrix. Select the smallest relevant slice plus regression coverage for shared infrastructure.

Always include these areas when they are affected:

- startup, bridge connection, and multiple-instance routing;
- read/query limits and invalid JSON handling;
- approval, rejection, undo, expiry, and changed-document rejection;
- cancellation and transaction commit failure;
- Revit 2024 and Revit 2026 UI loading;
- Excel/file backups and dry-run behavior;
- destructive tool approval requirements.

## Adding a tool

- Reuse shared request/result models and structured error codes.
- Keep Autodesk API access in the Revit API lane.
- Extract pure planning/validation logic for tests.
- Add cancellation checks around batches.
- Use the existing transaction runner and commit guard for writes.
- Update the bridge exposure, the matching wiki tool-reference page, and the `TESTING.md` coverage matrix.
- Check whether an existing consolidated tool should be extended before introducing a new schema.

## Documentation maintenance

The client-facing tool source of truth is the set of `McpServerTool` attributes in `RevitMCP.Bridge/RevitMcpTools.cs`. The wiki groups those exposed tools by capability. Add-in registrations hidden behind a consolidated bridge schema do not count as separate MCP tools.

When adding or consolidating tools:

1. update the bridge name and description;
2. update the matching tool-reference table and category count;
3. update [Tools and Workflows](Tools-and-Workflows) and [Home](Home) if the category total changes;
4. add or revise a practical example when the workflow is not self-evident;
5. keep the README as an overview and link into the wiki instead of duplicating the catalog.

## Live testing

Unit tests do not show what Revit draws or returns. [`docs/integration/ai-test-runbook-134-143.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/integration/ai-test-runbook-134-143.md) is a step-by-step runbook for an agent, per issue, with expected results.

## Code constraints

- C# only; WPF for UI.
- Modeless plugin windows only.
- Explicit namespaces for ambiguous WPF/Revit types, such as `System.Windows.Visibility` and `System.Windows.Point`.
- Preserve C# 7.3 backportability in shared and legacy code.
- Keep version-specific code isolated and commented.

