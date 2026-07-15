# Configuration and Company Workflows

The skills system turns repeatable QA processes into named sequences of tasks. Company master skills provide defaults; project overrides change only the settings needed for one project.

## Built-in workflows

| Skill ID | Purpose |
|---|---|
| `company.lehed.nimetamise-kontroll` | Estonian sheet naming and required designer-parameter QA |
| `company.delivery.check` | Compare delivery files with Revit sheets and export issues |
| `company.parameter.qa` | Run a named parameter completeness rule set |
| `company.coordination.qa` | Run a clash preset and report the results |
| `company.project.pre-delivery` | Combine delivery, parameter, and coordination checks |
| `company.lehed.nimetamine` | Apply sheet numbers from a naming mapping |
| `company.security.valve-labipaas-spec-check` | Audit the Valve/Läbipääs specification rules against the model |

## Safe workflow

```text
revit_list_skills
revit_get_skill_details skillId=...
revit_preview_skill_run skillId=... projectId=...
revit_run_skill skillId=... projectId=...
```

Preview first when a skill contains writes or project-specific settings.

## Project overrides

Overrides are user-scoped and inherit unspecified values from the company master. For example, a project can disable one task without copying the whole skill definition:

```json
{
  "skillId": "company.project.pre-delivery",
  "projectId": "1626",
  "taskOverrides": {
    "coordination.run.clash-preset": {
      "enabled": false
    }
  }
}
```

Use `revit_create_project_skill_override` or `revit_update_project_skill_override`, then preview the merged result.

## Proposing master changes

Agents do not directly modify company master skills. To promote a successful project override:

1. compare it with the master;
2. export a Markdown diff if useful;
3. create a `.skill.proposal.json` file with `revit_propose_master_skill_update`;
4. have a skill administrator review and apply the change manually.

## Key locations

| Item | Location |
|---|---|
| Company master skills | `%ProgramData%\RKTools\MCP\Skills\` |
| Fallback skill cache | `%AppData%\RKTools\RevitMCP\SkillCache\` |
| Project overrides | `%AppData%\RKTools\RevitMCP\ProjectSkillOverrides\{projectId}\` |
| Skill proposals | `%AppData%\RKTools\RevitMCP\SkillProposals\` |
| Standards source config | `%ProgramData%\RKTools\MCP\Config\StandardsSources.json` |
| Standards index | `%AppData%\RKTools\RevitMCP\StandardsIndex\` |
| Default exports | `%USERPROFILE%\Documents\RKTools\RevitMCP\Exports\` |

## Standards lookup

Standards lookup is local and offline. Configure enabled folders, run `standards_index_sources`, search with `standards_search`, then fetch a selected result with `standards_get_document_chunk`.

Current supported indexed source types are `.md`, `.txt`, and `.json`. See [docs/standards-lookup.md](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/standards-lookup.md) before adding new sources.

Detailed examples are in [docs/company-workflow.md](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/company-workflow.md) and [docs/skills.md](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/skills.md).

