# Development skills

My personal skills which I use for day-to-day development. Hand-curated and self-contained for most common workflows

## Skills

| Skill | What it does |
| --- | --- |
| `generate-changelog` | Turns git commit history into a plain-language changelog grouped as Added / Changed / Removed / Fixed, ready to paste into a release description. |
| `bump-version` | Updates the version across the project, updates `CHANGELOG.md`, commits as `Bump to vX` and tags it. Does not push. |
| `plugin-publish` | Prepares a skill or plugin repo for publishing: manifests for Claude Code, Codex and Antigravity, install instructions and a marketplace entry. |

*In Codex skills are invoked as `$<skill>` instead of `/<skill>`*

### Usage

```
/generate-changelog              # from the latest tag to HEAD
/generate-changelog v1.2.0 main  # from a base ref to an end ref

/bump-version patch              # or minor, major, or an exact version like 1.5.2

/plugin-publish                  # prepare the current repo for publishing
```

## Install

### Claude Code

```sh
claude plugin marketplace add duckysmacky/duckysmacky-plugin-marketplace
claude plugin install dev-skills@duckysmacky
```

### Codex

```sh
codex plugin marketplace add duckysmacky/duckysmacky-plugin-marketplace
codex plugin add dev-skills@duckysmacky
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

