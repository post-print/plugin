# PostPrint plugin (Codex + Cursor + Claude Code)

> Monorepo bootstrap: [`docs/developer/getting-started.md`](../../docs/developer/getting-started.md)

Bundled **skills**, **rules**, **agents**, **hooks** (placeholder), and **MCP** config for the PostPrint Django server at `apps/backend/postprint/mcp/`. The plugin includes manifests for Codex (`.codex-plugin`), Cursor, and Claude Code.

Source lives under `apps/plugin/`. **Built** output is `dist/dev`, `dist/qa`, and `dist/prod` (gitignored). Each build sets the **plugin id** and default **MCP server id** to **postprint-dev** / **postprint-qa** / **postprint** (dev / QA / prod). The Cursor manifest includes **`displayName`** **PostPrint Dev** / **PostPrint QA** / **PostPrint** (same pattern as plugins such as Figma in the Cursor plugin cache). [`.mcp.json`](./.mcp.json) is a **valid dev MCP config** (so IDEs parse the repo). **`bun run build`** writes **`dist/*/.mcp.json`** from **`.env`**. **`bun run dev`** can patch repo-root **`.mcp.json`** from **`.env`** when **`MCP_URL`** / **`POSTPRINT_MCP_URL`** is set (optional **`POSTPRINT_MCP_SERVER_NAME`**).

### Codex

Codex discovers the plugin through `apps/plugin/.codex-plugin/plugin.json`. The manifest exposes the bundled `postprint` and `look-it-up` skills, the HTTP MCP configuration, and the Codex hook file. For repo-local use, the root [`../.codex/config.toml`](../../.codex/config.toml) remains the source of truth for the three PostPrint environments and Playwright MCP server.

To test the packaged plugin, build a mode and install the resulting directory through the Codex plugin directory or a repo-scoped marketplace entry:

```bash
bun run build:dev
codex mcp list
codex mcp login postprint-dev
```

### Cursor marketplace (name / icon)

Cursor resolves the plugin from the **git repo root**. In this monorepo the manifest lives under `apps/plugin/`, so pasting only the monorepo URL does not find `.cursor-plugin/plugin.json` unless a root catalog exists. Use **`.cursor-plugin/marketplace.json`** at the repo root (when present): it points `source` at `apps/plugin`. Plugin manifest: [`.cursor-plugin/plugin.json`](./.cursor-plugin/plugin.json).

For **[`{org}/plugin`](./DISTRIBUTION.md)** and **`{org}/plugin-qa`**, the published tree is the flat `dist/` output: the build copies the theme logo to `assets/logo.svg` at the repo root—no root `marketplace.json` required there.

### Claude Code (marketplace)

Install the published plugin in Claude Code:

```bash
/plugin install postprint --marketplace post-print/plugin
```

Install commands and org placeholders: [DISTRIBUTION.md](./DISTRIBUTION.md) § Claude Code marketplace. Monorepo dev catalog: [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json).

### ChatGPT plugin directory

The production build also writes **`dist/chatgpt/`** and **`dist/chatgpt.zip`**: an Agent Plugins bundle with a root `plugin.json` (`$schema` and `extensions["com.openai"].interface` listing fields), `mcp.json` (streamable HTTP), the `postprint` and `look-it-up` skills, and the app icon as `assets/logo.png`. Upload the ZIP in the OpenAI platform dashboard. The production workflow saves it as the `postprint-chatgpt-plugin-<version>` artifact.

This bundle never goes to the `plugin` repository. A root `plugin.json` with `com.openai` makes Codex ignore `.codex-plugin`. The listing text and limits live in [`scripts/chatgptPlugin.ts`](./scripts/chatgptPlugin.ts); the build fails when a field is over its limit. Review cases, the demo video, and reviewer credentials go in the dashboard.

## Local development

From `apps/plugin/`:

```bash
INFISICAL_ENV=development-chris bun run dev
bun run build
bun run build:qa
```

From monorepo root:

```bash
INFISICAL_ENV=development-chris bunx nx run plugin:dev
```

Development MCP configuration loads from the Plugin Infisical project at
`/app`. Use `INFISICAL_ENV=dev` for shared development or
`INFISICAL_ENV=development-chris` for local overrides. QA and production
builds require `MCP_URL` and `POSTPRINT_MCP_SERVER_NAME` in the calling
environment; release CI supplies them from the plugin Infisical `/ci/` path
when enabled.

This **does not** run `dist/dev` build. It symlinks **`~/.cursor/plugins/local/postprint-dev` → `apps/plugin`** (source tree), runs **`claude plugin marketplace add`** on that path, removes stale **`@local`** plugin keys, and registers **`postprint-dev@postprint-dev`** in `~/.claude/plugins/installed_plugins.json` + `~/.claude/settings.json`. Edits to **skills**, **rules**, **agents**, **hooks**, and manifests apply after **`/reload-plugins`** (Claude) or **Reload Window** (Cursor).

If **`.env`** defines **`MCP_URL`** or **`POSTPRINT_MCP_URL`**, the script can write repo-root **`.mcp.json`** from env (optional **`POSTPRINT_MCP_SERVER_NAME`**; default **`postprint-dev`**). With no URL in env, use committed [`apps/plugin/.mcp.json`](./.mcp.json).

If **`url.https://github.com/.insteadOf`** is unset globally, the script sets it to **`git@github.com:`** so Claude can clone GitHub-based marketplaces over HTTPS. It does not override an existing value.

Use **`bun run build`** / **`bun run build:dev`** when you need **`dist/dev`** (e.g. distribution or a clean artifact).

**Workspace MCP:** Optional repo-root `.cursor/mcp.json` (not committed by default). Local dev MCP config: [`apps/plugin/.mcp.json`](./.mcp.json) — `bun run dev` in plugin can patch root `.mcp.json` when `MCP_URL` is set. See [apps/backend/postprint/mcp/README.md](../backend/postprint/mcp/README.md).

**Manual `--plugin-dir`:**

```bash
bunx nx run plugin:build:qa
claude --plugin-dir ./apps/plugin/dist/qa
```

## Deploy (QA / production)

Tag-driven CI pushes built `dist/` to distribution repos. One-time setup: [DISTRIBUTION.md](./DISTRIBUTION.md).

```bash
bun run deploy:qa plugin patch
bun run deploy:production plugin   # promotes the latest plugin-qa tag, no bump
```

## OAuth

PostPrint MCP uses **PKCE OAuth**. Cursor callback `cursor://anysphere.cursor-mcp/oauth/callback` is accepted via structured redirect rules in `postprint/mcp/auth/utils.py` (no env entry required). See [`apps/backend/postprint/mcp/README.md`](../backend/postprint/mcp/README.md) for per-client setup.

Details: [apps/backend/postprint/mcp/README.md](../backend/postprint/mcp/README.md).

## Distribution

- **Prod:** public `{org}/plugin` repo (`main`), built by `plugin-production` workflow — Cursor marketplace points here.
- **QA:** `{org}/plugin-qa` repo (`main`), built by `plugin-qa` workflow.
- **Claude Code:** Team marketplace or `/plugin marketplace add` with the git URL of the distribution repo.

## Layout (source)

```
assets/logo.svg                    # Cursor manifest icon (copy of the theme app icon; symlinked dev uses this)
.claude-plugin/marketplace.json    # Claude directory marketplace for postprint-dev (symlinked dev; dist overwrites on build)
dist/*/assets/logo.svg             # build copies from tspackages/theme (distribution)
dist/*/.claude-plugin/marketplace.json   # generated at build (catalog id = postprint-dev | postprint-qa | postprint)
../.cursor-plugin/marketplace.json # monorepo root — Cursor catalog → apps/plugin
../.claude-plugin/marketplace.json # monorepo root — Claude catalog → ./apps/plugin
.env                               # optional local-development fallback only; release builds use caller-provided values
.mcp.json                          # dev-default MCP (valid schema); dist/*/.mcp.json from env (build); bun run dev can patch from .env
.cursor-plugin/plugin.json
.claude-plugin/plugin.json
skills/postprint/SKILL.md
skills/look-it-up/SKILL.md         # any research question goes through PostPrint first
rules/postprint.mdc
agents/research-assistant.md
hooks/hooks.json
package.json
scripts/build.ts
scripts/dev.ts
```

**Monorepo commands:** [docs/developer/services.md](../../docs/developer/services.md) · [docs/developer/commands](../../docs/developer/commands/README.md)
