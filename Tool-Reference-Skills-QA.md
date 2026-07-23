# Skills and Quality Assurance

Skills are reusable multi-step workflows. Project overrides can change settings or enabled tasks without modifying company master definitions. Parameter-QA rule sets provide a lighter config-driven completeness check.

## Skill execution and authoring

| Tool | Description |
|---|---|
| `revit_list_skills` | Lists all available company skills with their IDs, names, versions and task counts. Optional: projectId (used to flag whether a project override exists for each skill). |
| `revit_get_skill_details` | Returns the full definition for a specific skill. Args: skillId (required), projectId, includeProjectOverride (bool — merge the project override into the response). |
| `revit_skill_builder_guide` | START HERE when the user wants to create (or design) a new Revit skill. Returns the guided interview workflow: how to question the user, compose the skill from task building blocks, create it, and explain activation. No Revit connection needed — this is static guidance. |
| `revit_list_skill_tasks` | Lists all available skill task building blocks for composing skills: id, name, changesModel, exampleSettings (from an existing skill that uses the task), usedBySkills. Use with revit_create_skill / revit_update_skill. |
| `revit_create_skill` | Creates a new skill (.skill.json) in the skill library from task building blocks. Requires approval. Follow revit_skill_builder_guide first and author ALL content in ENGLISH regardless of conversation language. Required: skillId (lowercase, e.g. 'user.delivery.pdf-check'), name, description, tasks (array of {id, enabled, settings}). Task ids come from revit_list_skill_tasks. |
| `revit_update_skill` | Updates an existing user-created skill. Requires approval. Only provided fields change; tasks is a FULL replacement. Author ALL content in ENGLISH. Company master skills are protected — use revit_manage_project_skill_override instead. Fetch the current definition with revit_get_skill_details first. |
| `revit_preview_skill_run` | Previews what a skill run will do: task list, which tasks change the model, and whether user confirmation is required. Call this before revit_run_skill to understand the impact. Args: skillId (required), projectId, useProjectOverride (bool). |
| `revit_run_skill` | Runs all enabled tasks in a company skill. Some tasks may create Revit views — requires approval. Call revit_preview_skill_run first to understand the impact. Args: skillId (required), projectId, useProjectOverride (bool, default false). |
| `revit_run_skill_task` | Runs a single task within a skill. Useful for re-running or debugging one task. Requires approval. Args: skillId (required), taskId (required), projectId, useProjectOverride (bool). |
| `revit_manage_project_skill_override` | Manages a project-specific override for a company skill. action=create (new override; supports projectName, changesJson, note), update (merge changesJson into existing; supports note), reset (delete override, revert to master). changesJson structure: {"tasks":{"<taskId>":{"enabled":true,"settings":{"clearanceMm":100}}}}. |
| `revit_configure_sheet_naming_skill` | Convenience tool to configure the sheet naming skill override for a project. Creates or updates the project skill override for 'company.lehed.nimetamise-kontroll', enabling Excel comparison and report export tasks. Args: projectId (required), projectName, excelFilePath, enableExcelComparison, enableExcelReport, enableJsonReport, allowedDisciplines, allowedStages. |

## Skill administration

| Tool | Description |
|---|---|
| `revit_compare_skill_override_to_master` | Compares a project skill override against the current company master. Returns a diff of changed task settings, enabled/disabled tasks, new tasks in master, and version mismatches. |
| `revit_propose_master_skill_update` | Proposes a company master skill update based on a project override. Writes a proposal JSON to the local proposals folder only — NEVER modifies company master files. |
| `revit_export_skill_override_diff_markdown` | Exports a Markdown diff report comparing a project skill override to the current company master. Saves to the exports folder. Does not modify any skill files. |

Agents can compare and propose changes, but company master skills are never modified automatically.

## Parameter QA rule sets

| Tool | Description |
|---|---|
| `revit_list_parameter_qa_rule_sets` | Lists all available parameter QA rule sets. Each rule set defines which parameters must be filled for specific Revit categories. No args required. |
| `revit_run_parameter_qa_rule_set` | Runs a named parameter QA rule set against the active model. Checks that required parameters are filled for elements in each rule's category. Use revit_list_parameter_qa_rule_sets to discover available rule sets. Args: ruleSetName (required), limitPerRule, returnIssueReport. |

## Recommended workflow

List the skill, inspect its details, preview the merged project configuration, then run it. Promote successful project changes through a reviewed proposal rather than editing the company master directly.
