# Unipay Skills Workspace

This is a public repository for developing and maintaining Codex skills around Unipay workflows and related local tooling.

The workspace currently contains these skills:

- `unipay-transfer`
- `unipay-shopping`
- `weather`
- `release-versioning`

## Layout

```text
skills/
  weather/
  unipay-shopping/
  unipay-transfer/
  release-versioning/
```

Each skill lives in its own folder and keeps the files needed by the skill itself, such as `SKILL.md`, `references/`, and `agents/`.

## Primary Skill

### `unipay-transfer`
Use Unipay `PermissionDirectPay` to send supported testnet tokens.

### `unipay-shopping`
Use Unipay Shopping APIs to search products, inspect product details, create orders, and query purchase status.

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

## Privacy

- This repository is currently published as a personal public workspace.
