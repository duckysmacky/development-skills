# Listing a plugin in the marketplace (step 6, only when asked)

Precondition: the plugin repo is pushed to GitHub (`<handle>/<repo>`). Work in the marketplace repo, read the three files first, and match their existing entries exactly (indentation, key order, category wording). Do not commit.

Antigravity and the Gemini app get no entry: neither supports third-party marketplaces.

Three edits:

1. `.claude-plugin/marketplace.json`, append to `plugins`:
```json
{
  "name": "<plugin>",
  "source": { "source": "github", "repo": "<handle>/<repo>" },
  "description": "<same as plugin.json>",
  "category": "development",
  "tags": ["..."]
}
```
For a plugin in a subfolder use `"source": { "source": "git-subdir", "url": "https://github.com/<handle>/<repo>.git", "path": "<subdir>" }`.

2. `.agents/plugins/marketplace.json` (Codex), append to `plugins`:
```json
{
  "name": "<plugin>",
  "source": { "source": "url", "url": "https://github.com/<handle>/<repo>.git" },
  "policy": { "installation": "AVAILABLE", "authentication": "ON_INSTALL" },
  "category": "Productivity"
}
```
Subfolder: `"source": "git-subdir"` with `"path": "./<subdir>"`. Categories differ in case between the two files (`development` vs `Development`); copy the neighbours.

3. `README.md` table: add `| \`<plugin>\` | [![version](https://badgen.net/github/tag/<handle>/<repo>?label=version&color=blue)](https://github.com/<handle>/<repo>/releases/latest) | <description> | [<handle>/<repo>](https://github.com/<handle>/<repo>) |`.

Skip a manifest if the plugin does not support that agent. Show `git diff` and stop.
