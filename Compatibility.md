# Compatibility

Compatibility changes require explicit review because the add-in spans two Revit runtime generations.

## Current build matrix

| Target | Runtime | Revit boundary | Current language setting | Intended surface |
|---|---|---|---:|---|
| `net8.0-windows` | .NET 8 | Revit 2026 | C# 12 | Full add-in and modeless WPF UI |
| `net48` | .NET Framework 4.8 | Revit 2024 | C# 12, transitional | Same UI/tool surface except IFC Space-to-Room |
| `netstandard2.0` | Shared library | Revit 2021+ compatibility boundary | C# 10, transitional | Contracts and pure safety logic |

The SDK used to build the solution is pinned in `global.json`; the produced Revit 2026 add-in still targets .NET 8.

## Repository policy

- Shared and Revit 2021–2024 code should remain compatible with C# 7.3.
- Current newer language settings in legacy/shared targets are migration debt, not permission to add more modern syntax there.
- Newer syntax is acceptable only in code compiled exclusively for the Revit 2026 target.
- Prefer Autodesk APIs available since Revit 2021.
- Isolate post-2021 APIs behind a compatibility adapter or explicit version constant.
- Do not assume recent `ForgeTypeId` conveniences, category helpers, or 2026-only UI abstractions exist on older targets.

## Version isolation

The add-in defines `REVIT2024` for `net48` and `REVIT2026` for `net8.0-windows`. Keep conditional compilation narrow and document why the APIs or behavior differ. The default implementation path should remain backportable.

## Required validation for compatibility changes

```powershell
dotnet build RevitMCP.slnx -c Release
dotnet test RevitMCP.Tests\RevitMCP.Tests.csproj -c Release
```

Also run the relevant Revit smoke tests on both primary targets for changes involving Autodesk API calls, WPF resources, deployment, approval flow, or transactions.

The source of truth is [docs/compatibility.md](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/compatibility.md).

