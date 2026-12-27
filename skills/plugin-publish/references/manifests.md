# Layout and manifests

One repo, several agents. The default is a single plugin root holding all manifests; use separate subfolders (such as `claude-plugin/` and `agent-plugin/`) only when the Claude and Codex plugins genuinely differ (different MCP config, etc.).

```
<repo>/
├── .claude-plugin/plugin.json      Claude Code + Claude app
├── .codex-plugin/plugin.json       Codex + ChatGPT app
├── .antigravity-plugin/plugin.json Antigravity
├── skills/<name>/
│   ├── SKILL.md                    name + description frontmatter only, portable
│   ├── agents/openai.yaml          Codex skill metadata
│   ├── scripts/  references/  assets/
├── hooks/                          only if the plugin has hooks (claude.json / codex.json)
└── README.md
```

Skill folders are self-contained: `npx skills add` copies only `skills/<name>/`, so scripts and templates a skill needs must be inside it.

All manifests carry the same fields: `name`, `displayName` (not in the Codex one, whose schema has no such field), `version`, `description`, `author`, `homepage`, `repository`, `license`, `keywords`. Component paths (`skills`, `hooks`, `mcpServers`, `agents`) differ per agent.

## `.claude-plugin/plugin.json`

```json
{
  "name": "<plugin>",
  "displayName": "<Plugin Name>",
  "version": "1.0.0",
  "description": "<one sentence, agent-neutral>",
  "author": { "name": "<handle>", "url": "https://github.com/<handle>" },
  "homepage": "https://github.com/<handle>/<repo>",
  "repository": "https://github.com/<handle>/<repo>",
  "license": "<SPDX id, ask the user>",
  "keywords": ["..."]
}
```

Skills in `skills/` are found automatically. Add `"hooks": "./hooks/<file>.json"` only for a hooks file with a non-default name (a Claude mod's module list must stay in `hooks/hooks.json`).

## `.codex-plugin/plugin.json`

```json
{
  "name": "<plugin>",
  "version": "1.0.0",
  "description": "...",
  "author": { "name": "<handle>", "url": "https://github.com/<handle>" },
  "homepage": "...", "repository": "...", "license": "...", "keywords": ["..."],
  "skills": "./skills/"
}
```
Plus `"hooks": "./hooks/codex.json"` and `"mcpServers": "./codex.mcp.json"` where the plugin has them. Codex hooks differ from Claude ones in plugin-root variables, supported events and trust steps.

## `.antigravity-plugin/plugin.json`

Same fields as the Claude manifest, plus `"$schema": "https://antigravity.google/schemas/v1/plugin.json"`. Skills in `skills/` are found automatically. In a repo that also ships other manifests it goes in this folder, not at the root. Docs: https://antigravity.google/docs/build-plugins

A plugin in a repo subfolder installs with `agy plugin install https://github.com/<handle>/<repo>/tree/<branch>/<subdir>`.

## `skills/<name>/agents/openai.yaml` (Codex per-skill metadata)

```yaml
interface:
  display_name: "Context Manager Init"
  short_description: "Set up .context/ for a project and record its overview"
  default_prompt: "Use $init to set up the .context/ directory for this project."
```

## Versions
Start at `1.0.0`. Keep all plugin manifests on the same version. Release tags are `v<version>`.
