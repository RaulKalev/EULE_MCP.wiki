# Issue Reports and Delivery QA

EULE MCP uses a shared issue model so results from parameter checks, clashes, delivery checks, and skills can be merged and exported consistently.

## Issue reports

| Tool | Description |
|---|---|
| `revit_export_issues` | Exports an issue report (IssueReportDto JSON in reportJson) to a file. format: json \| excel \| markdown \| html_dashboard. Writes to disk; requires approval. Returns filePath (+ totalIssues, runId for json/excel/markdown). html_dashboard supports fileName and includeEmbeddedJson. |
| `revit_merge_issue_reports` | Merges multiple issue reports into one consolidated report. Pass reportJsonArray (array of IssueReportDto JSON strings) and optional title. Returns mergedReport JSON, runId, and summary counts. |

## Delivery QA

| Tool | Description |
|---|---|
| `delivery_scan_folder` | Scans a delivery folder and returns a structured file inventory with parsed EULE drawing file names. Args: folderPath (required), recursive (bool, default true), includeExtensions (string[], default [pdf,dwg,ifc,xlsx]), maxResults (default 5000). Optional policy checks: checkTempFiles, checkOldRevisions, checkSuspiciousExtensions, checkRequiredFolders, requiredFolders, allowedExtraExtensions, requiredProjectFileExtensions, ignoredPatterns. Pass includeExtensions=["*"] to scan all file types. |
| `delivery_check_against_revit_sheets` | Compares exported files in a delivery folder against Revit sheets. Returns an IssueReportDto with missing files, orphan files, stage/discipline mismatches, and duplicate exports. Args: folderPath (required), requiredExtensions (default [pdf,dwg]), stageFilter, disciplineFilter, sheetNumberFilter, recursive. |
| `delivery_check_against_excel_register` | Compares files in a delivery folder against an Excel document register. Returns issues for missing files, missing register rows, and duplicate document numbers. Args: folderPath (required), excelFilePath (required), worksheetName, requiredExtensions, recursive. |
| `delivery_run_full_check` | Runs the full delivery QA workflow: folder scan, Revit sheet comparison, optional Excel register comparison, and optional report export. Args: folderPath (required), excelFilePath (optional), requiredExtensions, stageFilter, disciplineFilter, exportExcelReport (bool), exportMarkdownReport (bool). Optional policy checks: checkTempFiles, checkOldRevisions, checkSuspiciousExtensions, checkRequiredFolders, requiredFolders, allowedExtraExtensions, requiredProjectFileExtensions, ignoredPatterns. |

## Delivery workflow

Start with a folder scan, then compare against Revit sheets or an Excel register. The full check combines those stages and can return one `IssueReportDto` for Excel, Markdown, JSON, or HTML dashboard export.
