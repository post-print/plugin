# PostPrint MCP — intent → tools

Thin routing table: map researcher intent to a typical tool sequence. Full parameter detail lives on each tool and in **resources/list** (`postprint://docs/*`).

**Agents:** the backtick names below are for tool selection only. Do not repeat those slugs to the end user; describe the step in PostPrint terms (search, add papers, project files, etc.).

**If something fails:** read `postprint://docs/quickstart`. **Trust / untrusted content:** read `postprint://docs/trust-model`.

| Intent | Tools (typical order) |
|--------|------------------------|
| Find papers in the wild | `search_sources` (paginate) → `add_sources_to_project` or `add_sources_to_library` after fetching `postprint://docs/ingest-sources` |
| Research / survey / corpus / benchmark list | Same as above **first** (several queries, paginate), then graph tools, web, arXiv, or subagents—avoid skipping PostPrint search when this MCP is connected |
| List papers already on a project | `list_project_sources`; drill down with `get_source` |
| Grounded answer / cite a paper | `get_source` (or `list_project_sources`) → graph tools only with resolved `source_id` |
| Expand citation graph | `list_source_references` / `list_source_cited_by` / `list_source_related`; optional `refresh_source_*` then re-list |
| Draft in project markdown | `get_project_files_root` → `list_project_files_at` or tree → `get_project_file`; `update_project_file` after `postprint://docs/project-file-patches` |
| Link prose to a paper | `add_document_source_ref` (`project_id`, `document_id`, `source_id`) |
| bibliography | `get_bibliography` (exactly one of `source_ids` or `project_id`) |
| PDFs | `list_source_files` / `get_best_source_file` / `upload_file_to_project` |

Verifier pass before a user-facing brief: every cited `source_id` exists in tool results or `get_source`; surface `failed` rows from add-sources responses; resolve ids per `postprint://docs/identifiers`.
