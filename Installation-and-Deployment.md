# Installation and Deployment

This page covers permanent local installation and shared-team deployment. For a short developer setup, see [Getting Started](Getting-Started).

## Build outputs

```powershell
dotnet build RevitMCP.slnx -c Release
```

| Component | Output |
|---|---|
| Revit 2026 add-in | `RevitMCP.Addin\bin\Release\net8.0-windows\RevitMCP.Addin.dll` |
| Revit 2024 add-in | `RevitMCP.Addin\bin\Release\net48\RevitMCP.Addin.dll` |
| MCP bridge | `RevitMCP.Bridge\bin\Release\net8.0\RevitMCP.Bridge.exe` |
| Setup application | `RevitMCP.Setup\bin\Release\net8.0-windows\EULE-MCP-Setup.exe` |

The add-in embeds managed dependencies with Costura.Fody, allowing a single-DLL Revit deployment per target.

## Permanent Revit installation

Run:

```powershell
RevitMCP.Config\Install\Install-RevitMCP-Addin.bat
```

The script creates the matching `.addin` manifest under:

```text
%ProgramData%\Autodesk\Revit\Addins\<version>\
```

Do not load the same build through both AppLoader and a permanent manifest.

## Registering an MCP client

| Client | Script |
|---|---|
| Claude Code | `Install-Claude-MCP.bat` |
| Codex CLI | `Install-Codex-MCP.bat` |
| Antigravity CLI | `Install-AntigravityCLI-MCP.bat` |

The registration launches `RevitMCP.Bridge.exe` over STDIO and passes a client label for activity logging.

## Shared package deployment

Maintainers can publish a prepared package:

```powershell
RevitMCP.Config\Install\Publish-To-Dropbox.bat
```

The package contains:

```text
Addin\2026
Addin\2024
Bridge
Setup
version.txt
```

Team members run `Setup\EULE-MCP-Setup.exe`, select the package folder and clients, then apply the installation. The setup app installs matching Revit manifests and merges client registrations without replacing unrelated MCP configuration.

## Updating a shared package

Revit locks loaded add-in DLLs. Publish updates when affected Revit processes are closed, then restart Revit on team machines. Re-run the setup app to repair a stale manifest or add another client.

## Verification

1. Open a Revit project.
2. Confirm **RK Tools → MCP Connector** appears.
3. Open the connector and verify **Running**.
4. Call `revit_get_connection_status`.
5. If more than one Revit process is open, call `revit_list_instances`.

For exact installer behavior, see [`INSTALL.md`](https://github.com/RaulKalev/EULE_MCP/blob/main/INSTALL.md).
