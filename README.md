# Development skills

![version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fduckysmacky%2Fdevelopment-skills%2Fmaster%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version)

> Practical agent skills for common day-to-day development workflows

My personal hand-curated agent skills which I use for my development workflows, simple and self-contained for most common tasks.

## Skills

| Skill | What it does |
| --- | --- |
| `generate-changelog` | Turns git commit history into a plain-language changelog grouped as Added / Changed / Removed / Fixed, ready to paste into a release description. |
| `bump-version` | Updates the version across the project, updates `CHANGELOG.md`, commits as `Bump to vX` and tags it. Does not push. |
| `plugin-publish` | Prepares a skill or plugin repo for publishing: manifests for Claude Code, Codex and Antigravity, install instructions and a marketplace entry. |
| `consult` | Answers questions and gives critique and suggestions about your code or ideas, without editing files. |
| `init-release-workflow` | Adds a GitHub Actions workflow for Docker projects: publishes images to GHCR and drafts a release on `v*` tags. |

### Usage

*In Codex skills are invoked as `$<skill>` instead of `/<skill>`*

```
/generate-changelog              # from the latest tag to HEAD
/generate-changelog v1.2.0 main  # from a base ref to an end ref

/bump-version patch              # or minor, major, or an exact version like 1.5.2

/plugin-publish                  # prepare the current repo for publishing

/consult is this design sound?   # ask or get advice, no edits

/init-release-workflow           # add a release workflow to the current project
```

## Agents

`consultant` is a read-only advisor which `/consult` uses when you ask for an independent opinion.

Claude Code and Antigravity get it with the plugin. Codex plugins cannot bundle agents, so copy it from a clone of this repository:

```sh
cp codex/agents/consultant.toml ~/.codex/agents/
```

In Codex it only has an instruction not to edit files. Run the session in read-only mode to enforce that.

## Install

### Claude Code

```sh
claude plugin marketplace add duckysmacky/duckysmacky-plugin-marketplace
claude plugin install development-skills@duckysmacky
```

### Codex

```sh
codex plugin marketplace add duckysmacky/duckysmacky-plugin-marketplace
codex plugin add development-skills@duckysmacky
```

### Antigravity

Antigravity does not support third-party marketplaces, so install straight from the repository:

```sh
agy plugin install https://github.com/duckysmacky/development-skills
```

### Other agents

The [`skills`](https://github.com/vercel-labs/skills) CLI supports Claude Code, Codex, Cursor, OpenCode, Gemini CLI, GitHub Copilot, and other agents. Run it with either `npx` or `bunx`:

```sh
npx skills add duckysmacky/development-skills
```

