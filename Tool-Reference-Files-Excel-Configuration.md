# Files, Excel, and Configuration

These background-capable tools operate outside the Revit model while retaining path-policy, serialization, backup, dry-run, and approval safeguards.

## File system

| Tool | Description |
|---|---|
| `file_read_text` | Reads a UTF-8 text file from a local path. Returns file content and metadata. Default max size 1 MB. Returns an error for missing files, oversized files, or paths outside allowed roots. |
| `file_write_text` | Writes a UTF-8 text file to disk. Requires user approval. Will not overwrite an existing file unless overwrite=true. Creates parent directories when createDirectories=true. When overwrite=true, creates a timestamped backup by default (backupBeforeOverwrite=true). |
| `file_inspect` | Inspects a file or folder: returns existence, type, size, timestamps, attributes and optional SHA-256 hash. Read-only — does not modify any files. |
| `file_copy` | Copies a file to a destination path. Requires user approval. Will not overwrite an existing destination unless overwrite=true. |
| `file_backup` | Creates a timestamped backup copy of a file. Requires user approval. Backup name format: <stem>_<suffix>_<yyyy-MM-dd_HHmmss><ext>. Default suffix is 'backup'. |
| `file_list_directory` | Lists files and folders in a local directory. Supports glob-style searchPattern (e.g. *.xlsx), optional recursive traversal, and a maxResults cap. |

File access is restricted by `FileAccessPolicy.json`. Keep allowed roots narrow on shared machines and leave network paths disabled unless the company policy explicitly permits them.

## Excel

| Tool | Description |
|---|---|
| `excel_inspect_workbook` | Reads Excel workbook metadata — sheet names, used ranges, detected headers — without modifying the file. Optionally returns preview rows. |
| `excel_read_range` | Reads a specific cell range from an Excel worksheet. Returns cell values, optional formulas, and data types. Read-only. |
| `excel_update_cells` | Updates specific cells in an existing Excel file without changing workbook formatting. Requires user approval. Creates a timestamped backup by default. Set dryRun=true to preview changes without saving. |
| `excel_insert_rows` | Inserts rows at a given row number in an Excel worksheet, copying styles from a template row. Row values are keyed by column letter (A, B, C…). Requires user approval. Set dryRun=true to preview without modifying. |
| `excel_append_table_rows` | Appends rows after the last data row in an Excel worksheet, matching values to columns by header name. Optionally targets a named Excel table. Requires user approval. Set dryRun=true to preview without modifying. |

Excel write tools can create backups and support dry-run planning. Existing advanced workbook features should be manually verified after inserting or appending rows.

## Configuration

| Tool | Description |
|---|---|
| `config_read` | Reads a JSON configuration file for a given scope (company, user, project, tool-state). Read-only. Returns the config as a JSON object. |
| `config_write` | Replaces the entire content of a JSON config file for a given scope. Requires user approval. Creates a timestamped backup by default. |
| `config_update` | Updates specific properties in a JSON config file using dot-path keys (e.g. '$.excel.defaultBackupBeforeSave'). Requires user approval. Missing intermediate objects are created automatically. |
| `config_get_project_config` | Reads the project-scoped MCP config file (.rktools/mcp.project.config.json) inside the specified project root. Read-only. |
| `config_set_project_config` | Writes or replaces the project-scoped MCP config file (.rktools/mcp.project.config.json). Requires user approval. Creates a timestamped backup by default. |

Supported scopes are company, user, tool-state, and project. Configuration writes use backup and atomic-replacement behavior where supported.
