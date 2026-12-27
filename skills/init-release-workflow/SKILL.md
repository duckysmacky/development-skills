---
name: init-release-workflow
description: >
  Create a GitHub Actions release workflow for a Docker-based project: images published to GHCR
  as `latest` on every push to master and as the version on `v*` tags, plus a draft GitHub
  release. Use when the user asks to set up a release or image publishing workflow, or invokes
  /init-release-workflow.
---

# Init release workflow

Create `.github/workflows/release.yml` from `assets/release.yml`.

## Before writing

1. **Inspect** the Dockerfiles and their build contexts, the existing workflows, the default
   branch and the README. If a release workflow already exists, ask before changing it. If there
   is no Dockerfile, say so and ask how the project should be released.
2. **Ask whether the project is public or private.** A public project's GHCR packages must be
   made public by hand in the package settings after the first push. For a private one, the
   release notes need a `docker login ghcr.io` step before the pull commands.

## Adapt the template

- **Images:** one matrix entry per Dockerfile, in both build jobs, and one `docker pull` line
  per image in the release notes. Name a single image after the repository, several
  `<repo>-<component>`. Use lowercase names.
- **Tests:** call the existing test workflow, adding the `workflow_call` trigger if it lacks
  one. With tests but no such workflow, create `test.yml` (`pull_request` and `workflow_call`).
  With no tests, remove the `test` job and both `needs: test` lines.
- **Branch:** replace `master` if the default branch differs, in the trigger and in the
  `build-latest` condition.
- **Install section:** use the project's own install instructions if it is not run by pulling
  images.
- Add a deploy job only if the user asks for one.

Image tags drop the `v`: tag `v1.2.0` publishes `:1.2.0`.

## After writing

Validate the YAML (with `actionlint` if installed) and report anything to set up on GitHub. Do
not commit, push or tag unless the user asks.
