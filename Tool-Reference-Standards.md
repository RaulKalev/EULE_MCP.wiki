# Standards Lookup

These five local, offline tools index configured company or project documents and return ranked, chunk-level results. The source list is stored in `%ProgramData%\RKTools\MCP\Config\StandardsSources.json`.

## Tool reference

| Tool | Description |
|---|---|
| `standards_list_sources` | Lists all company standards sources configured in StandardsSources.json, with enabled/disabled status and file counts. |
| `standards_index_sources` | Indexes company standards documents for search. Can target a specific source or all enabled sources. Use force=true to rebuild stale indexes. |
| `standards_search` | Searches indexed company standards documents. Returns relevant chunks with source info, heading and score. Best effort — run standards_index_sources first if results are stale. |
| `standards_get_document_chunk` | Returns a specific indexed standards document chunk by its chunk ID, with optional surrounding context chunks (contextBefore/contextAfter, 0-5). Use chunk IDs from standards_search results. |
| `standards_validate_source_config` | Validates the StandardsSources.json configuration. Reports missing paths, misconfigured sources, and creates an example config if none exists. |

## Recommended workflow

Validate the source configuration, index enabled sources, search with a focused query, then retrieve the chosen chunk with limited surrounding context. Search results should be cited back to their source document and heading.
