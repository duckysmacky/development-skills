---
name: generate-changelog
description: >
  Turn git commit history into a release-description changelog grouped as Added / Changed /
  Removed (and Fixed when real fixes exist), in plain language rather than one line per commit.
  Use when the user asks for a changelog, release notes or a release description from commits
  since a tag or version, or invokes /generate-changelog.
---

# Generate changelog

Write a changelog a human can paste into a GitHub release description. The output describes what
changed for the user. It does not list commits.

## Inputs

- **Base ref** (first argument, e.g. `v1.2.0`). If omitted, use the latest tag:
  `git describe --tags --abbrev=0`.
- **End ref** (optional second argument). Default `HEAD`.

If the base ref does not exist, say so and stop. Do not guess a range.

## Steps

1. **Gather.** Run `git log --oneline <base>..<end>` for subjects. For any commit whose subject
   is unclear or whose impact is uncertain, check `git show --stat <hash>` or the touched paths.
   Do not guess from subjects alone when the diff would settle it.
2. **Filter.** Drop what users do not see: merges, README/docs-only commits, CI, dependency bumps,
   refactors with no behaviour change. Keep a note of what was dropped.
3. **Synthesize.** Merge related commits into one entry. A feature, its follow-up UI tweaks and
   its MCP/API support become one line, not three. Aim for fewer, clearer lines.
4. **Group and write.**
   - **Added**: new capabilities.
   - **Changed**: behaviour or UI that now works differently, including renames.
   - **Removed**: things taken away.
   - **Fixed**: only if there are real bug fixes. Omit the group otherwise.
   Omit empty groups. Use short bullet lines in plain language, the same voice as earlier
   releases (for example "Added tracking for active periods...", "Improved quick capture
   actions"). Do not include commit hashes.
5. **Output.** Print the changelog as markdown, ready to paste. After it, add at most two short
   notes: what was left out and why, and anything the subjects did not make clear. Do not edit
   files, create tags or publish anything unless the user asks.

## Style rules

- Write normal English prose for the changelog itself, even when another output-style mode is
  active. It is read by other people.
- One idea per line. No sub-bullets unless a single entry truly covers separate things.
- Do not invent features. If a line cannot be backed by a commit subject or diff, leave it out.
