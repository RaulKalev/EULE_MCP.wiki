# Getting Started

This guide covers a local developer installation. Team deployments can use the `RevitMCP.Setup` application and a shared package directory instead.

## 1. Prerequisites

- Autodesk Revit 2026 or Revit 2024.
- The .NET SDK selected by the repository's `global.json`.
- At least one supported client: Claude Code, Codex CLI, or Antigravity CLI.
- Windows, with permission to install a Revit add-in manifest for permanent installations.

Confirm the selected SDK from the repository root:

```powershell
dotnet --version
```

## 2. Build

```powershell
dotnet build RevitMCP.slnx -c Release
```

Important outputs:

| Purpose | Output |
|---|---|
| Revit 2026 add-in | `RevitMCP.Addin\bin\Release\net8.0-windows\RevitMCP.Addin.dll` |
| Revit 2024 add-in | `RevitMCP.Addin\bin\Release\net48\RevitMCP.Addin.dll` |
| MCP bridge | `RevitMCP.Bridge\bin\Release\net8.0\RevitMCP.Bridge.exe` |

The add-in uses Costura.Fody to embed its managed dependencies into the add-in DLL.

## 3. Load the add-in

### Development: ricaun AppLoader

Point AppLoader at the matching Debug DLL. AppLoader shadow-copies the assembly, which supports rebuild-and-reload development without restarting Revit.

Do not also install a permanent `.addin` manifest for the same build; loading the add-in twice can cause duplicate UI and connector instances.

### Permanent installation

Run the installer script as Administrator:

```powershell
RevitMCP.Config\Install\Install-RevitMCP-Addin.bat
```

Verify the generated `RevitMCP.addin` manifest under the matching Revit version directory in:

```text
C:\ProgramData\Autodesk\Revit\Addins\
```

## 4. Register the bridge

Run the script for the client you use:

```powershell
RevitMCP.Config\Install\Install-Claude-MCP.bat
RevitMCP.Config\Install\Install-Codex-MCP.bat
RevitMCP.Config\Install\Install-AntigravityCLI-MCP.bat
```

The client configuration launches `RevitMCP.Bridge.exe` over STDIO and supplies a `--client` value for activity logging.

## 5. Start the connector

1. Open a Revit project.
2. Select **RK Tools → MCP Connector**.
3. In the modeless window, select **Start Connector**.
4. Confirm that the status chip is green and reads **Running**.

If more than one supported Revit instance is open, use **Make This Project Active** or the `revit_select_instance` tool to control routing.

## 6. Verify the connection

Ask the client to run `revit_get_connection_status`. A successful response identifies the Revit version, connector state, and active document.

Then try a read-only prompt:

```text
List the open Revit instances, then count the elements in the active model by category.
```

Before trying writes, read [Safety and Approvals](Safety-and-Approvals).

## Team deployment

`RevitMCP.Setup` is a modeless-independent WPF setup application for selecting a shared package, installing the add-in, checking supported clients, and merging MCP registrations. Maintainers publish the prepared package with `RevitMCP.Config\Install\Publish-To-Dropbox.bat`.

For exact script behavior and current paths, consult [INSTALL.md](https://github.com/RaulKalev/EULE_MCP/blob/main/INSTALL.md) and the [README deployment section](https://github.com/RaulKalev/EULE_MCP/blob/main/README.md#getting-started).

