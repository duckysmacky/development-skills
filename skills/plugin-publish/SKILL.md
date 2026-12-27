---
name: plugin-publish
description: Prepare a skill or plugin repo for publishing for the user's own plugin marketplace, or for direct GitHub installs. Adds the manifests for the chosen agents (Claude Code/app, Codex/ChatGPT, Antigravity, other agents via skills CLI), covers upload to the Claude, ChatGPT and Gemini apps for non-coding skills, and writes per-platform installation instructions into the README. Use whenever the user wants to publish, release, package, ship or "get ready to publish" a skill or plugin, add Codex / ChatGPT / Antigravity / Gemini / multi-agent support to an existing skill, write or fix install instructions in a plugin README, or add a plugin to their marketplace. Complements /skill-creator (writing skills) and /plugin-authoring (Claude Code mods and hooks); use it after those, even if the user does not say "publish" explicitly.
---

# Plugin publish

Turn a finished skill/plugin repo into something others can install on every agent the user cares about, and document how.

## The user's settings

Take these from the user's global agent rules (`CLAUDE.md`, `AGENTS.md`), and ask for what is missing:
- `<handle>`: GitHub handle used as plugin author and license holder
- `<repo>`: the plugin's GitHub repo name, published as `<handle>/<repo>` unless the remote says otherwise
- the marketplace, if any: its local path, its GitHub repo `<marketplace-repo>` and its name `<marketplace>`

A marketplace repo is the single place plugins are listed, so the plugin repo gets no marketplace file of its own. Its README and manifests are the source of truth for install steps and entry formats. Read them in step 1 rather than trusting the snapshots in `references/`, because install flows change.

Without a marketplace, document only direct installs from the plugin repo (`npx skills`, Antigravity, skill uploads) and skip step 6.

## Rules

- Never commit, push or tag unless the user asks.
- Never edit the marketplace repo during steps 1-5. Listing the plugin is step 6, and only on request after the plugin repo is published (the entries point at its GitHub URL, which must exist first).
- No per-repo marketplace files (`.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json`) in the plugin repo.
- Do not invent facts about the plugin: license, repo URL, author. Take them from git remotes, existing manifests and the user's other plugins, and ask when unknown. For a LICENSE copyright holder use `<handle>`, never a personal name pulled from git config or the marketplace owner field, and flag it in the report.

## Plugin standard

Every plugin repo follows it:
- **Version pill**, from the latest release tag. Use badgen, because shields.io GitHub endpoints timed out:
  `[![version](https://badgen.net/github/tag/<handle>/<repo>?label=version&color=blue)](https://github.com/<handle>/<repo>/releases/latest)`
- **README order**: title, version pill, `>` tagline equal to the manifest description, short intro, Skills table, Usage, Install, then plugin-specific sections. Install lists only the platforms that apply, in this order: Claude Code, Claude app, Codex, ChatGPT app, Antigravity, Gemini app, Other agents.
- **Release workflow**: `.github/workflows/release.yml`, from `assets/release.yml`. On `v*` tags it checks that every `.*-plugin/plugin.json` version equals the tag and drafts a release. For chat-app skills it also attaches `<skill>.zip`.
- **LICENSE**: ask which.
- **Manifests**: the same field set in all of them.

## Steps

### 1. Inspect
- The target repo (default: cwd): `git remote -v`, `skills/*/SKILL.md`, `hooks/`, `mods`/modules, MCP config, scripts, existing `.claude-plugin/`, `.codex-plugin/`, README.
- The marketplace repo README and its manifests (`.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json`).
- One plugin already listed there, if available locally, for style (README layout, `plugin.json` fields).

### 2. Ask what to build
Ask with multi-select questions, and skip anything the request already states:
1. **Agents to support**: Claude (Code and app), Codex (and ChatGPT app), Antigravity, other agents via `npx skills` / `bunx skills`.
2. **Platforms to document in the README**: Claude app, Claude Code, Codex, ChatGPT app, Antigravity, Gemini app, other agents via `npx skills` / `bunx skills`. Offer the non-coding apps (Claude desktop, ChatGPT, Gemini) only for skills that suit them (see `references/chat-apps.md`). Default to the platforms matching the agents chosen, but they are separate choices (a plugin can support Codex yet only document Claude Code).
Also ask for the license if the repo has none, and the plugin name if it could reasonably differ from the repo name.

### 3. Prepare the plugin
Read `references/manifests.md` for layout rules and templates.
- **Skills** follow the `skill-creator` skill's conventions, if available (`name` + `description` frontmatter). Scripts a skill needs live inside its own folder, because `npx skills add` installs only the skill folder.
- **Claude**: `.claude-plugin/plugin.json`. Hooks, mods and other Claude-only behaviour go through the `plugin-authoring` skill, if available; validate with `claude plugin validate .`.
- **Codex**: `.codex-plugin/plugin.json` and `skills/<name>/agents/openai.yaml`. Check the installed Codex CLI and its docs rather than memory, because the fields change.
- **Antigravity**: `.antigravity-plugin/plugin.json`. Check `agy plugin --help` and the current docs the same way.
- **Chat apps**: if chosen, check each skill against `references/chat-apps.md`.
- **Release workflow**: copy `assets/release.yml`, fill in the placeholders and drop what does not apply. Ask before changing an existing release workflow.
- **Other agents**: nothing extra beyond portable skills. Check that every `SKILL.md` works without Claude-only features and note what `npx skills` cannot install (hooks, mods, MCP servers).

### 4. Document
Lay the README out as in the plugin standard, including the version pill. Read `references/readme-install.md`. Add or update an **Install** section with one subsection per chosen platform, taking the wording from the marketplace README you read in step 1 (names, commands and menu paths change). If the plugin ships hooks, say what each agent needs (Codex requires trusting them once in `/hooks`) and that `npx skills` / `bunx skills` installs skills only. Keep the README's existing sections and tone.

### 5. Verify
- Every JSON file and the release workflow parse; versions in all plugin manifests match; manifest paths exist.
- `claude plugin validate .` passes (warnings about license/icon are fine to report, not to invent).
- `agy plugin validate --strict .` passes, if Antigravity is supported.
- Test installs that do not touch the user's real config: `HOME=<tmp> agy plugin install <repo path>`; `CODEX_HOME=<tmp>` with a temporary local marketplace; `npx skills add <repo path> --list`.
- Every command in the README matches the marketplace README or the repo's real paths.
- No secrets or local paths in the tree.
- Report: what was created and what is unchecked.

### 6. List in the marketplace (only when asked, after publishing)
Read `references/marketplace-entry.md`. Add the entries to the Claude and Codex marketplace manifests (Antigravity has no third-party marketplaces) and the README table, show the diff, and leave it uncommitted. If the plugin is not on GitHub yet, say the README's marketplace commands will not work until it is listed.
