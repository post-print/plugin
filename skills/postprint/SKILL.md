---
name: postprint
description: Use PostPrint MCP tools for projects, personal library, project files (folders and writing documents), literature discovery, search, citations, and bibliographies. Use when the user works with papers, DOIs, projects, finding or adding literature, or PostPrint data. For research, academic search, surveys, or building a reading list, include PostPrint literature search early in the workflow whenever this MCP is connected—not web-only.
---

# PostPrint MCP

Complete OAuth when the client prompts. All tools run as the signed-in user.

## User-facing language

In messages meant for the **end user**, do not name MCP tools or their `snake_case` slugs (e.g. avoid saying you will “run `search_sources`”). Use plain PostPrint language: literature search, add papers to the project, your library, citation / reference lists, project files, and so on. You may use tool names and schema field names when reasoning privately or where the host requires them for tool calls.

Full protocol wording from the server lives in **`MCP_INSTRUCTIONS`** (HTTP handshake)—this skill is routing + workflow.

Optional intent → tool ordering table: [`references/mcp-tool-patterns.md`](references/mcp-tool-patterns.md).

## Session charter

For each focused task, state briefly: **goal**, **project_id** (or slug), and **target writing file/folder** if you are editing project markdown. That keeps the sources↔documents loop anchored.

## Research and academic discovery

When the user asks for literature reviews, systematic or broad paper sweeps, benchmark lists, survey topics, or comparators (e.g. MCP vs tool use): **use PostPrint literature search as an early step** whenever this MCP is available—several queries, paginate while `has_more`, then ingest strong rows into the project or library. **Also** use the web, arXiv, venue search, or delegated subagents as needed; the default failure mode is **skipping** PostPrint search when the tools are right there. Describe steps to the user in product terms (e.g. “run a literature search in PostPrint”), not raw tool slugs.

## Sources ↔ documents loop

Papers (**source_id**, library, graph) and **project files** (**document_id**, folders) are one workflow: find or add sources → read/update markdown that cites them → run graph or search again → repeat. Before a user-facing brief, verify citations (**source_id** resolved, **failed** ingest rows surfaced).

## MCP resources (normative specs)

Use **resources/list**, then **read_resource** on demand (do not assume hosts attach them automatically):

- **`postprint://docs/ingest-sources`** — `sources[]` on **add_sources_to_project** / **add_sources_to_library**
- **`postprint://docs/identifiers`** — paper ids vs writing-document ids vs **folderdocument_id**
- **`postprint://docs/project-file-patches`** — **update_project_file** patch list shape
- **`postprint://docs/tool-flows`** — typical intent→tool order (same table as [`references/mcp-tool-patterns.md`](references/mcp-tool-patterns.md))

## MCP server id

Possible server ids: **postprint-dev**, **postprint-qa**, **postprint** (production). Use whichever PostPrint tools are actually available in your session—those tool names reflect the active server. If several appear, prefer **postprint** for production unless the user said otherwise. **list_projects** is a simple connectivity check.

## Identifiers

- **project_id** / **organization_id**: UUID or slug (URL segment).
- **source_id**: PostPrint internal id for a paper (UUID). **Not** a DOI, arXiv id, or title.
- **Project files** (Folders / Files tab — notes and markdown files in a tree): **folder_id** (folder UUID), **document_id** (writing document UUID), **folderdocument_id** (link row UUID for placement; required for **move_project_file** and **remove_project_file_from_folder**). These are **not** paper **source_id** values.

To get a **source_id** before graph or detail calls: use **search_sources** (public search), **list_project_sources**, or **list_user_library** and read **source_id** from the returned row. Never pass a DOI or arXiv id into **list_source_references**, **list_source_cited_by**, or **list_source_related**—those tools need **source_id** only.

## Workspace and library

- **list_projects**: optional **organization_id**, **q** (matches name or description).
- **get_project**: one project by id or slug.
- **list_project_sources**: papers on a project — identifiers (doi, openalex, arxiv), venue metadata, ingest status, URLs, **project_link** (nickname, who linked, when). Optional **q**, **limit** (1–500, default 50), **offset**, **tag_ids** (AND semantics, user tag UUIDs), **year_from**, **year_to**. Paginate with **limit** / **offset** when needed.
- **get_source**: full detail — identifiers, abstract, links, files, **tags** (tags are here, not on the list endpoints above).
- **list_user_library**: saved library; same optional filters as list semantics — **q**, **limit** (1–500), **offset**, **tag_ids**, **year_from**, **year_to**.
- **list_recently_viewed_papers**: extension-tracked visits; returns **`{ history, total }`**; optional **limit** (1–200), **offset**. Often **empty** without the browser extension—then use **list_user_library** or ask the user which papers to use.
- **list_connected_sources**: related papers from recent views or optional **project_id**; returns **`{ sources: [{ source, relevance_score }], total }`**; optional **limit** (1–500), **offset**.

## Graph

- **list_source_references** / **list_source_cited_by** / **list_source_related**: citation / related graph for a **source_id**; optional **include_sources**. Responses include **total** and tool-specific top-level keys (e.g. citations vs related list shape—inspect the tool result). Resolve **source_id** first (see Identifiers).

## Graph refresh (async)

- **refresh_source_citations** / **refresh_source_references** / **refresh_source_related**: queue backend jobs to re-fetch cited-by, references, or related works. Responses may include **task_id**, or **skipped** if a job is already running or (for **refresh_source_related** only) related data is already considered sufficient (implementation: **related_count ≥ 100**). Tell the user data updates in the background; poll **list_source_cited_by** / **list_source_references** / **list_source_related** or **get_source** after a short wait.

## Source files (PDFs on papers)

- **list_source_files** / **get_source_file** / **get_best_source_file**: metadata (and **url**) for **SourceFile** rows on a **source_id** you can access (open vs restricted rules match the API).
- **upload_file_to_project**: **file_base64** + **filename**; optional **project_id** and **folder_id** (editable uploads need a project and folder). Decoded size cap ~32 MB.

## Project files (folders and writing documents)

Distinct from **list_project_sources** (papers). Read access follows project visibility/membership; mutations need **membership**.

- **get_project_files_root**: **project_id** — canonical root folder id for the project.
- **list_project_files_at**: **project_id**; either **at_project_root** `true` or **parent_folder_id** (mutually exclusive). Returns **folders** and **files** (each **files** entry has **folderdocument** + **document**).
- **get_project_files_tree**: **project_id**; optional **max_depth** (1–10, default 5). Nested **subfolders**; **subfolders_truncated** when deeper levels exist but were not expanded.
- **create_project_folder** / **update_project_folder** / **delete_project_folder**: folder CRUD (**delete** cannot remove the project root).
- **create_project_file**: new markdown file in **folder_id**; initial body via **markdown** or **markdown_base64** (UTF-8 file); mutually exclusive; capped at **50_000 UTF-8 bytes** decoded (split or patch later for larger bodies).
- **get_project_file**: **project_id** + **document_id** — read **title** and **content** before surgical edits.
- **update_project_file**: **project_id** + **document_id**; optional **title**; body via **patches** `[{old_str, new_str}, ...]` (max 50, applied in order; response **patch_results**) or full **markdown** replace (same **50_000 UTF-8 bytes** cap). Patches are preferred for large docs. New **DocumentVersion** when content changes.
- **move_project_file**: **folderdocument_id** + **target_folder_id**.
- **remove_project_file_from_folder**: **folderdocument_id** (cannot remove the document’s link from the project root only; use case is clearing placement under a subfolder).

## Document source refs (writing ↔ papers)

- **list_document_source_refs** / **add_document_source_ref** / **remove_document_source_ref**: **project_id**, **document_id**, and paper **source_id**; links a writing doc to library/project papers (editor **position** JSON optional on add). Membership required.

## Project management

- **create_project**: **name**; optional **description**, **organization_id** (org id/slug; requires org admin), **visibility** `private` | `link` | `public` (default private). Without **organization_id**, creates a **personal** project.
- **update_project**: **project_id**; optional **name**, **description**, **visibility**. Project admin only.
- **delete_project**: **project_id**. **Permanent** (hard delete). Project admin only. Confirm with the user before calling.

## Search and ingest

- **search_sources**: PostPrint’s public literature index—**lexical** OpenAlex full-text (title/abstract), **not** embedding-based semantic search—**include in research and academic-search workflows** with concrete keywords and **multiple query variants** + pagination before treating web-only lists as sufficient. **limit** **1–50** (default 10); **page** (default 1) for search-api pagination. Returns **`results`** plus **`meta`** `{ total, page, per_page, has_more }`—increment **page** while **has_more** for deeper lists. Each result includes an **`abstract`** key but it is **currently always empty**—do not rely on it for excerpts; use **work_id** / identifiers for ingest.
- **add_sources_to_project**: **project_id** required. Fetch **`postprint://docs/ingest-sources`** before building **`sources`**.

  **Path A — new ingest (paper not yet in PostPrint / from search):** pass **`sources`** — a list of structured objects (JSON schema from the MCP tool). Each object needs enough signal for ingest (not a bare catalog landing URL alone). Valid patterns include at least one of: **doi**, **arxiv_id**, **pmid**, **abstract_id**, **title**, **pdf_url** (direct PDF), OpenAlex **work_id** or URL under `https://openalex.org/W...`, plus optional **url**, or **pdf_base64** + **pdf_filename** (decoded **~30 MiB** cap on MCP; **upload_file_to_project** allows **~32 MiB**). Items that are only a generic publisher page with no ids/title/pdf/OpenAlex work link are **rejected**.

  **Path B — already in your library:** pass **`source_ids`** (PostPrint UUID strings). Each id must **already** be in the user's saved library (`not_in_library` / similar in **failed** if not). Do **not** pass **`source_ids`** alone for rows straight from **search_sources** until those papers exist in the library—use Path A with **`sources`**, or **add_sources_to_library** first, then link with **`source_ids`**.

  You may combine **`sources`** and **`source_ids`** in one call. Returns **`succeeded`** and **`failed`** — surface **failed** reasons to the user.

- **remove_sources_from_project**: unlink from one project; returns **`removed`** count.
- **add_sources_to_library** / **remove_sources_from_library**: personal library; same batch shapes and **`succeeded`** / **`failed`** patterns as project add where applicable.

## Bibliography and invites

- **get_bibliography**: exactly one of non-empty **`source_ids`** or **`project_id`** (mutually exclusive). **`styles`**: optional list including `apa`, `mla`, `bibtex`; omitted or **[]** behaves like **`["bibtex"]`**. Returns **`citations`** and may include **`failed`** entries — report failures to the user.
- **invite_users**: **`emails`**; exactly one of **`project_id`** or **`organization_id`**. **`role`**: `admin` | `member` | `guest`. Optional **`message`**. Response includes **`invites`** and **`errors`** (partial success possible). On **PermissionError**, tell the user they may need admin on the project or organization.

## Workflows

1. **Find and add a new paper to a project:** **search_sources** → pick work → **add_sources_to_project** with **`sources`** (structured fields from search, e.g. OpenAlex work id/url or DOI). If the user needs confirmation, follow with **list_project_sources** and check ingest status.
2. **Add an existing library paper to a project:** ensure the paper is in the library (**list_user_library** / **get_source**) → **add_sources_to_project** with **`source_ids`** only (or ingest via **`sources`** if it is not saved yet).
3. **Citation neighborhood for a named paper:** **search_sources** or **list_project_sources** / **list_user_library** → read **`source_id`** → **list_source_references** / **list_source_cited_by** / **list_source_related** as needed.

## Conventions

Prefer **list_projects**, **list_project_sources**, **list_user_library**, and **search_sources** before guessing ids. For human project titles, resolve with **list_projects** (**q**) or **get_project**.
