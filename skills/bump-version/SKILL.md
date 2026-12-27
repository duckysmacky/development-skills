---
name: bump-version
description: >
  Release a new project version: update the version in manifests and docs, update the
  changelog, commit as "Bump to vX" and tag it. Use when the user asks to bump the version,
  cut or prepare a release, or invokes /bump-version.
---

# Bump version

The argument is the new version (`1.5.2`) or the part to raise (`major`, `minor`, `patch`).
If neither is given, ask.

## Steps

1. **Update the version** in every project manifest (`Cargo.toml`, `package.json`,
   `build.gradle`, etc.), in the README if it states the version, and in other related places.
   Search for the old version string to find them, but leave dependency versions alone. Let the
   build tool refresh lockfiles.
2. **Changelog.** Generate it with the `generate-changelog` skill (if available), from the latest tag. If
   `CHANGELOG.md` exists, add the new entry there, following the order and format of the file.
3. **Commit** only the files changed for the release, with the message `Bump to vX`.
4. **Tag** that commit as `vX`, for example `v1.5.2`.

Do not push the commit or the tag unless the user asks.

