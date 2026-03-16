# Unipay Skills Workspace

This is a public repository for developing and maintaining the `unipay` Codex skill.

The workspace currently also contains a few related local skills used for reference and iteration during development:

- `unipay`
- `weather`
- `release-versioning`

## Layout

```text
skills/
  weather/
  unipay/
  release-versioning/
```

Each skill lives in its own folder and keeps the files needed by the skill itself, such as `SKILL.md`, `references/`, and `agents/`.

## Primary Skill

### `unipay`
Use Unipay `PermissionDirectPay` to send supported testnet tokens.

## Supporting Local Skills

### `weather`
Query current weather for a city using Open-Meteo.

### `release-versioning`
Handle release preparation, version bumps, and changelog workflows.

## Install From GitHub

Install it with:

```bash
npx skills add https://github.com/maomaoshuo/skills-workspace
```

To install the `unipay` skill from this workspace after adding the repo, use the corresponding skill path or selection flow supported by your `skills` CLI setup.

## Privacy

- This repository is currently published as a personal public workspace.
