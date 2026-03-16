---
name: release-versioning
description: General workflow for preparing releases, bumping versions, syncing version sources, and updating changelogs across software projects. Use this when a user asks to release a new version, bump to a target version, decide which version segment to change, or prepare public release notes.
---

# Release Versioning

Use this skill when the task is about release preparation, version bumps, deployment versioning, or changelog publishing in any project.

## When To Use

Use this skill for requests like these:

- release a new version
- bump to `1.5.0.302`
- decide whether this should be `1.5.1` or `1.6.0`
- sync version numbers across files
- update changelog before or after deployment
- prepare release commit or release tags

## Core Distinction

Treat these as different requests:

- `bump to 1.5.0.302`
  - the target version is already decided
  - update the project's version sources to that exact value
  - update changelog and release metadata only if the user asks or if the project workflow requires it
- `release a new version`
  - determine the next correct version first
  - then update version sources, changelog, and release metadata together
  - if needed, create the release commit and suggest tags

## Versioning Rules

Use the project's existing scheme if one already exists. If the project has no clear rule, default to this:

- product version: `X.Y.Z`
- display or deployment version: `X.Y.Z.B`
- `X` = product generation or major reset
- `Y` = major capability or product phase
- `Z` = important iteration inside the current phase
- `B` = deployment number

Do not bump a deployment-only number on every commit. Bump it only for actual deployments or releases.


## Discovery Workflow

Before editing, inspect the repository and identify where version information lives. Common locations include:

- `package.json`
- `pyproject.toml`
- `Cargo.toml`
- env files such as `.env*`
- config files such as `config/*`, `src/config/*`, `app/config/*`
- `README.md`
- `CHANGELOG.md`
- CI or deployment files

Prefer updating the smallest stable set of files that the project already treats as version sources.

When writing paths in files or generated output, never expose machine-specific absolute filesystem paths and always use relative or repo-relative paths instead.

## Update Workflow

1. Discover the current version sources in the repo.
2. Determine whether the user asked for an explicit target version or a new release.
3. If the user asked for a new release, decide which segment should change based on the project's rules.
4. Update all version sources consistently.
5. Update changelog entries if the repo keeps changelog history.
6. If requested, create a release commit and suggest or create tags.

## Changelog Rules

Use the project's existing changelog structure if it has one. If not, default to this:

- use an `Unannounced`, `Unreleased`, or equivalent holding section for shipped but not yet published notes
- for a generic release or version bump request, keep changelog notes in the holding section and do not publish a new versioned changelog section by default
- only when the user explicitly asks to publish or release the changelog, move all notes from that holding section into a new formal version section
- when publishing changelog, use the current project version as the new changelog version unless the repo has a different explicit rule
- prefer `Added`, `Changed`, and `Fixed`
- do not list a bare deployment-number bump as a product change unless the project explicitly wants that

## Git Notes

If the repo has no existing convention, default to:

- release tag: `vX.Y.Z`
- deployment tag: `deploy/vX.Y.Z.B`
- release commit message: `chore: release X.Y.Z.B`

## Output Expectation

When performing a release task, clearly report:

- what version changed from and to
- which files were updated
- whether changelog was updated
- whether a commit or tag was created
- any assumptions made about the project's versioning scheme
