## When to Use this Workflow

Typically development and AWS runs will continue to build on the last release version. For example, after `v1.1.0` is run then development would proceed building on those changes for the next version bump `v2.0`. However, there are situations where an older model version needs to be run again, causing a divergent `develop` branch. Perhaps maintainers and developers want to add a feature or fix a bug for end users. In this case the developers would create a feature branch from the official release of the model version they want to update. For example, create an update to an older version `v1.1.0` to `v1.2.0`. **This is the scenario that this wiki page addresses.**

This workflow preserves reproducibility of AWS runs while maintaining clean Git history through tags. The key principle: **AWS run tags are "time capsules"** - they preserve the exact commit SHA that ran on AWS, even if that commit becomes dangling after rebasing.

> [!WARNING]
> The [`artis-model` Git contributing workflow](https://github.com/Seafood-Globalization-Lab/artis-model/tree/develop?tab=readme-ov-file#development-workflow--contributing) is a mandatory prerequisite to this secondary Git workflow. 

> [!IMPORTANT]
> The software development protocol for `artis-model` uses 2 kinds of tags in the following format: 
>   - AWS run tags on any branch (*e.g* `git tag -a run/ARTIS_<release to be>_<production type>_<yyyy_mm_dd>`)
>   - Model version releases on `main` (*e.g.* `git tag -a v1.1.0 -m "Official release 1.1.0"`)

This example workflow is for a **maintenance release v1.2.0** from an older stable base (v1.1.0) while your `develop` branch has moved far ahead with v2.0.0 changes. This workflow allows you to:

- Release v1.2.0 on `main` with a specific feature from `develop-fm-species-list`
- Keep v2.0.0 development in `develop` independent and unaffected
- Maintain both v1.x and v2.x as parallel release lines

### Branch State

```bash
main:     v1.0 ─── v1.1.0 ────────────────────── (will add v1.2.0 here)
                      │
                      │
develop:             v1.1.0 ─── [extensive v2.0 work] ─── (working toward v2.0.0)
                                    (far ahead of main)

develop-fm-species-list: ─── [fishmeal feature] ─── (to be cherry-picked)
```

## Workflow Steps

### Start From Offical `artis-model` release tag

- To update a previous version of `artis-model`, **Start with official model release on the `main` branch**. Official release tags are easy to find and often contain completed documentation. ARTIS official releases follow semantic versioning and look like `v1.1.0`. Please avoid updating from ordinary commits or from development feature branches if possible. Starting from a well documented and version place is best practice. *Note: AWS run tags look like `run/ARTIS_2.0_FAO_2025_09_11`, do not use, they can be on any branch*.

```bash
# Get and look at tags and releases on GitHub
git fetch --all --tags

# Inspect tags
git tag

# switch repo to the official release tag you want, just like a branch (`v1.1.0` for example)
git checkout v1.1.0

# Create and work on feature branch
# prefix is `release-*` and not `develop-*` because it was not created from develop
git checkout -b release-1.2.0
```

### Make Updates to new branch

- *Here is an **example of copying specific files from a different branch into the active branch**. This is not required to make your updates, just providing a useful example*

  ```bash
  # EXAMPLE: Manually copy just the function file from a feature branch
  # develop-fm-species-list is the feature branch and R/get_fmfo_allocation.R is the desired function file path
  git checkout develop-fm-species-list -- R/get_fmfo_allocation.R

  # commit the staged changes from above to the example release-1.2.0 branch
  git commit -m "Copied from develop-fm-species-list branch. Fishmeal prioritization from gray lit."

  # complete regular git saving workflow to update GitHub
  git fetch
  git rebase
  git push
  ```

- Document changes in the `./CHANGELOG.md` file in preparation for upcoming release. 

### Run Update on AWS

- Set local `artis-model` repo to updated branch (*e.g.* `release-1.2.0`) for deploying this model version on AWS using the `artis-hpc` workflow. 

> [!WARNING]
> As of `2025-11-10` the `artis-hpc` method of deploying ARTIS on AWS has many significant changes in development. These changes may make setting you local `artis-model` repo to the updated branch outdated. Please check current AWS deployment.

```bash
# Ensure local `artis-model` repo is feature branch when setting up `artis-hpc` for running on AWS
git checkout release-1.2.0
```

- Follow instructions in [`artis-hpc` repo](https://github.com/Seafood-Globalization-Lab/artis-hpc) to deploy updated model version on AWS. This is set of instructions is outlining the Git version control workflow only.
- Immediately after successful AWS run, tag the exact commit state on this branch. Do not tag (or merge to `main`) before running on AWS because the AWS API changes often requiring changes to the `aws.s3` package calls embedded in the `artis-model` code. These may only become obvious after deploying on AWS.

```bash
# Immediately after successful AWS run, tag the exact commit state on this branch
git checkout release-1.2.0
git tag -a run/ARTIS_1.2.0_SAU_2025_11_10 -m "Run ARTIS on AWS SAU 1996-2019 with literature supported fishmeal"

# push branch to GitHub
git push origin release-1.2.0

# push tag to GitHub
git push origin run/ARTIS_1.2.0_SAU_2025_11_10
```

### Rebase Feature Branch Onto Main Branch

- Rebase this feature branch onto `main` to maintain a clean linear history.

> [!WARNING]
> This workflow currently assumes that there is not an official release on `main` between the "old" version we started with and our updates. 
> For example, `v1.1.0` release on `main` is the latest official version and that is the tag we started with. All divergent development are staged on `develop` or `develop-feature-branches` for official `2.0` release. Further git workflow research is needed if this is not the case. 

```bash
# Ensure local main branch is up-to-date
git checkout main
git pull origin main

# Go back to feature branch with updated model 
git checkout release-1.2.0

# Rebase your feature branch onto GitHub (origin) main branch
git rebase origin main

# Push rebased branch (requires force push)
git push origin release-1.2.0 --force
```

**What happens to the tag:**
- Tag still points to commit `ABC123` (pre-rebase)
- Feature branch now has new commits with different SHAs (e.g., `XYZ789`)
- Commit `ABC123` becomes "dangling" (not on any branch)
- **Important:** Do NOT move or delete the tag

- Open Pull Request on GitHub to Merge onto Main. Follow instructions on [ARTIS Git Contributing Workflow](https://github.com/Seafood-Globalization-Lab/artis-model/tree/develop?tab=readme-ov-file#gitflow-git-commands-summary) or in the `artis-model/CONTRIBUTING.md` file.

### Create Official ARTIS Version Release on `main`

- This step can be done in with Git in the terminal OR through the GitHub GUI. See [the existing `artis-model` releases](https://github.com/Seafood-Globalization-Lab/artis-model/releases).

```bash
# When ready for release
git checkout main
git pull origin main

# Tag the official release
git tag -a v1.2.0 -m "Official release 1.2.0"
git push origin main --tags
```

## Result: Two Types of Tags

After this workflow, you have:

1. **AWS Run Tags** (may be dangling)
   - `run/ARTIS_1.1.0_FAO_SAU_2025_08` → Points to exact AWS run commit
   - Not on any branch but permanently accessible
   - Perfect for reproducibility

2. **Release Tags** (on main branch)
   - `v1.1.0` → Points to official release merge commit
   - On main branch, clean history
   - Used for versioning and distribution

### Do NOT Back-Merge to Develop

This is the key difference from a standard Gitflow release.

**Why skip the back-merge?**
- `develop` is working toward v2.0.0 (intentionally diverged)
- v1.2.0 is a maintenance release on the v1.x line
- Merging would unexpectedly pull v1.2.0 changes into v2.0.0
- The two release lines should remain independent

### Cleanup

```bash
# Optional: Delete release branch
git branch -d release/1.2.0
git push origin --delete release/1.2.0
```

## Final Branch Structure

```
main:     v1.0 ─── v1.1.0 ─────────────── v1.2.0 ──── (future: v2.0.0)
                      │                      │
                      │                      │
develop:             v1.1.0 ──── [v2.0 work continues] ──── (future: v2.0.0)
                                  (not affected by v1.2.0)

maint/1.x: (optional)        v1.2.0 ──── (future: v1.2.1, v1.3.0)

develop-fm-species-list:  ──── (can still be merged to develop later for v2.0)
```

## Key Principles

### ✅ DO:
- Tag AWS runs on feature branches before rebasing
- Leave AWS run tags pointing to original commits (let them dangle)
- Use semantic tag naming: `run/ARTIS_<version>_<data>_<date>`
- Document what data and parameters were used in tag message

### ❌ DON'T:
- Move/reassign AWS run tags after rebasing (breaks reproducibility)
- Delete dangling AWS run tags (they're your reproducibility guarantee)
- Worry about "detached HEAD" state when checking out run tags

## Why This Works for Reproducibility

1. **Exact Commit SHA**: Tag preserves the exact code state that ran on AWS
2. **Permanent Reference**: Git never deletes commits referenced by tags
3. **Independent from Branches**: Tag exists independently of branch history
4. **Always Accessible**: Can checkout, branch, or compare anytime
5. **Clean Main History**: Official releases on main remain clean

## Documentation in Tag Messages

When creating AWS run tags, include comprehensive metadata:

```bash
git tag -a run/ARTIS_1.1.0_FAO_SAU_2025_08 -m "
AWS Production Run - ARTIS v1.1.0

Data Sources:
- Production: FAO and SAU combined
- Trade: BACI HS96, HS12, HS17
- Years: 1996-2023

Configuration:
- Solver: quadprog with cvxopt fallback
- Instance: c5.9xlarge (36 vCPUs, 72GB RAM)
- Run date: 2025-08-15
- Runtime: ~14 hours

Input Data Location:
- S3: s3://artis-data/model_inputs_1.1.0_FAO_SAU/

Output Data Location:
- S3: s3://artis-data/outputs/1.1.0/FAO_SAU/

Notes:
- Includes updated fishmeal species list
- New country standardization applied
"
```

## Tag Naming Convention

```
run/ARTIS_<version>_<data-type>_<run-date>

Examples:
- run/ARTIS_1.1.0_FAO_SAU_2025_08
```

## Summary

This workflow provides:
- ✅ **Reproducibility** - exact commit that ran on AWS
- ✅ **Clean Git history** - main branch has tidy release tags
- ✅ **Flexibility** - can create patches from exact run states
- ✅ **Documentation** - clear lineage of code versions and data
