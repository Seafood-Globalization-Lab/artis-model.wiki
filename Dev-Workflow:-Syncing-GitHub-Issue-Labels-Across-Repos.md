
## Overview

This document describes how to sync GitHub issue labels from a reference repository (`artis-model`) to multiple target repositories in the [Seafood Globalization Lab](https://github.com/Seafood-Globalization-Lab) GitHub organization using the [`github-label-sync`](https://github.com/Financial-Times/github-label-sync) CLI tool.

The target repositories are:

- `ssf-trade-interactions`
- `fmfo_nutrient_flows`
- `ssf-trade-review`

---

## Prerequisites

### 1. Install Node.js and `github-label-sync`

`github-label-sync` is an npm package and requires Node.js. Install both via Homebrew:

```zsh
brew install node
npm install -g github-label-sync
```

If Homebrew is not installed:

```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. GitHub Personal Access Token

`github-label-sync` uses the **GitHub REST API**, not git transport — so even if you authenticate via SSH for push/pull operations, you still need a personal access token (PAT) for this workflow.

You can **reuse an existing token** (e.g. the one used by `usethis`). Check for an existing token in R:

```r
gitcreds::gitcreds_get()
```

If you need to generate a new token:

1. Go to <https://github.com/settings/tokens>
2. Click **Generate new token (classic)**
3. Name it (e.g. `label-sync`)
4. Check the **`repo`** scope
5. Click **Generate token** and copy it

::: callout-note
SSH handles git transport (push/pull) only. The GitHub REST API — used by `github-label-sync` — always requires a PAT regardless of your SSH setup.
:::

### 3. Set the Token as an Environment Variable

Run this in the **zsh terminal** (not the R console):

```zsh
export GITHUB_ACCESS_TOKEN=your_token_here
```

Verify it is set:

```zsh
echo $GITHUB_ACCESS_TOKEN
```

::: callout-important
`github-label-sync` uses `GITHUB_ACCESS_TOKEN`, not `GITHUB_TOKEN`. Make sure to use the correct variable name.
:::

---

## Step 1: Export Labels from the Reference Repo

Use the GitHub CLI (`gh`) to export the current labels from `artis-model` into a `labels.json` file:

```zsh
gh label list \
  --repo Seafood-Globalization-Lab/artis-model \
  --json name,color,description > labels.json
```

The exported `labels.json` file uses `name`, `color`, and `description` keys — exactly the schema that `github-label-sync` expects, so no transformation is needed.

### Reference Label Set

The following 11 labels are defined in `artis-model` and will be synced to the target repositories:

| Name | Color | Description |
|------|-------|-------------|
| `:abacus: Analysis / Stats` | `F6CAF2` | Maths |
| `:art: Data Viz / Reporting` | `FBCA04` | Create a beautiful story |
| `:book: documentation` | `5988F2` | Improvements or additions to documentation |
| `:bug: bug` | `DE605A` | Something isn't working |
| `:dancers: duplicate` | `E78B46` | This issue or pull request already exists |
| `:hand: help wanted` | `A6FC7C` | Extra attention is needed |
| `:soap: data cleaning` | `0C9DC1` | Wrangle, organize, and clean data |
| `:thought_balloon: question` | `e4e669` | Further information is requested |
| `:traffic_light: on hold` | `BD77F4` | Something is holding this up |
| `:classical_building: Organize` | `069A43` | File, folder, directory, architecture |
| `:magic_wand: enhancement` | `a2eeef` | New functionality or feature request |

---

## Step 2: Dry Run (Optional but Recommended)

Before applying changes, preview what will be added, updated, or deleted in each repo using `--dry-run`:

```zsh
github-label-sync \
  --access-token $GITHUB_ACCESS_TOKEN \
  --labels labels.json \
  --dry-run \
  Seafood-Globalization-Lab/ssf-trade-interactions
```

Review the output to confirm the expected changes before proceeding.

---

## Step 3: Sync Labels to Target Repositories

Run the following commands in the **zsh terminal**. Omitting `--allow-added-labels` ensures that any labels in the target repos that are **not** in `labels.json` will be deleted, giving a clean replace:

```zsh
github-label-sync \
  --access-token $GITHUB_ACCESS_TOKEN \
  --labels labels.json \
  Seafood-Globalization-Lab/ssf-trade-interactions

github-label-sync \
  --access-token $GITHUB_ACCESS_TOKEN \
  --labels labels.json \
  Seafood-Globalization-Lab/fmfo_nutrient_flows

github-label-sync \
  --access-token $GITHUB_ACCESS_TOKEN \
  --labels labels.json \
  Seafood-Globalization-Lab/ssf-trade-review
```

::: callout-tip
Run all commands from the **Terminal** tab in Positron (or any zsh terminal), not the R console. The R console does not have access to shell environment variables set with `export`.
:::

---

## Troubleshooting

### `npm: command not found`
Node.js is not installed. Install it via Homebrew:
```zsh
brew install node
```

### `github-label-sync` shows usage/help instead of running
This usually means the environment variable is not set or the wrong variable name was used. Confirm with:
```zsh
echo $GITHUB_ACCESS_TOKEN
```
Make sure you are using `GITHUB_ACCESS_TOKEN` (not `GITHUB_TOKEN`).

### `gh auth status` shows `https` instead of `ssh`
Switch the `gh` CLI to use SSH:
```zsh
gh config set git_protocol ssh
```

---

## Notes on SSH vs. PAT

| Operation | Authentication Method |
|-----------|----------------------|
| `git push` / `git pull` | SSH key |
| `gh label list` (GitHub CLI) | PAT or `gh auth login` |
| `github-label-sync` (REST API) | PAT (`GITHUB_ACCESS_TOKEN`) |

SSH and PAT authentication serve different purposes and can coexist without conflict.