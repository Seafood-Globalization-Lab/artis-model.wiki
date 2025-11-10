## When to Use this Workflow
Typically development and AWS runs will continue to build on the last release version. For example, after `v1.1.0` is run then development would proceed building on those changes for the next version bump `v2.0`. However, there are situations where an older model version needs to be run again. Perhaps maintainers and developers want to add a feature or fix a bug for end users. In this case the developers would create a feature branch from the tagged release of the model version they want to update. For example, create an update to an older version `v1.1.0` to `v1.2.0`. **This is the scenario that this wiki page addresses.**

This workflow preserves reproducibility of AWS runs while maintaining clean Git history through tags. The key principle: **AWS run tags are "time capsules"** - they preserve the exact commit SHA that ran on AWS, even if that commit becomes dangling after rebasing.

> [!WARNING]
> The [`artis-model` Git contributing workflow](https://github.com/Seafood-Globalization-Lab/artis-model/tree/develop?tab=readme-ov-file#development-workflow--contributing) is a mandatory prerequisite to this secondary Git workflow. 

> [!IMPORTANT]
> The software development protocol for `artis-model` uses 2 kinds of tags in the following format: 
>   - AWS run tags on any branch (*e.g* `git tag -a run/ARTIS_<release to be>_<production type>_<yyyy_mm_dd>`)
>   - Model version releases on `main` (*e.g.* `git tag -a v1.1.0 -m "Official release 1.1.0"`)

## Workflow Steps

### Start Update by Finding `artis-model` release tag

To update a previous version of `artis-model`, **Start with official model release on the `main` branch**. Official release tags are easy to find and often contain completed documentation. ARTIS official releases follow semantic versioning and look like `v1.1.0`. Please avoid updating from ordinary commits or from development feature branches if possible. Starting from a well documented and version place is best practice. *Note: AWS run tags look like `run/ARTIS_2.0_FAO_2025_09_11`, do not use, they can be on any branch*.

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

  *There are many git options on how to incorporate the updates you need. Here is an **example of copying specific files from a different     branch into the active branch**. This is not required to make your updates, just providing and example that might be useful.*

  ```bash
  # EXAMPLE: Manually copy just the function file from a feature branch
  # develop-fm-species-list is the feature branch and R/get_fmfo_allocation.R is the desired function file path
  git checkout develop-fm-species-list -- R/get_fmfo_allocation.R

  # commit the staged changes from above to the example release-1.2.0 branch
  git commit -m "Copied from develop-fm-species-list branch. Fishmeal prioritization from gray lit."
  ```

```bash

# Ensure local `artis-model` repo is feature branch when setting up `artis-hpc` for running on AWS
git checkout release-1.2.0

# Immediately after successful AWS run, tag the exact commit state on this branch
git checkout release-1.2.0
git tag -a run/ARTIS_1.2.0_SAU_2025_11_10 -m "Run ARTIS on AWS SAU 1996-2019 with literature supported fishmeal"

# push branch to GitHub
git push origin release-1.2.0

# push tag to GitHub
git push origin run/ARTIS_1.2.0_SAU_2025_11_10
```

### 2. Rebase Feature Branch to Develop

```bash
# Update develop
git checkout develop
git pull origin develop

# Rebase your feature branch
git checkout feature/add-s3-wrapper
git rebase develop

# Push rebased branch (requires force push)
git push origin feature/add-s3-wrapper --force
```

**What happens to the tag:**
- Tag still points to commit `ABC123` (pre-rebase)
- Feature branch now has new commits with different SHAs (e.g., `XYZ789`)
- Commit `ABC123` becomes "dangling" (not on any branch)
- **Important:** Do NOT move or delete the tag

### 3. Merge to Develop

```bash
# Merge rebased feature to develop
git checkout develop
git merge --no-ff feature/add-s3-wrapper
git push origin develop

# Optional: Delete feature branch
git branch -d feature/add-s3-wrapper
git push origin --delete feature/add-s3-wrapper
```

### 4. Create Official Release on Main

```bash
# When ready for release
git checkout main
git pull origin main
git merge --no-ff develop

# Tag the official release
git tag -a v1.1.0 -m "Official release 1.1.0"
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

## Accessing Dangling AWS Run Tags

Even though the AWS run tag is dangling, it remains fully accessible:

```bash
# Checkout exact AWS run state
git checkout run/ARTIS_1.1.0_FAO_SAU_2025_08
# Note: You'll be in "detached HEAD" state - this is normal

# Create a branch from AWS run (e.g., for patch)
git checkout -b release/1.1.0-fmfo-patch run/ARTIS_1.1.0_FAO_SAU_2025_08

# View the code at that point
git show run/ARTIS_1.1.0_FAO_SAU_2025_08

# Compare AWS run with official release
git diff run/ARTIS_1.1.0_FAO_SAU_2025_08..v1.1.0

# See what changed between AWS run and release
git log --oneline run/ARTIS_1.1.0_FAO_SAU_2025_08..v1.1.0
```

## Verification Commands

```bash
# Check if tag is dangling (returns empty if dangling)
git branch --contains run/ARTIS_1.1.0_FAO_SAU_2025_08

# Verify tag still exists and is accessible
git tag -l "run/*"

# Show tag details
git show run/ARTIS_1.1.0_FAO_SAU_2025_08 --no-patch --format=fuller

# Verify tag won't be garbage collected
git fsck --unreachable | grep $(git rev-parse run/ARTIS_1.1.0_FAO_SAU_2025_08)
# If output is empty, tag is protected from garbage collection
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

## Example: Creating a Patch from AWS Run

```bash
# Scenario: Need to rerun AWS with small fishmeal fix
# Based on exact code that ran previously

# 1. Checkout AWS run tag
git checkout run/ARTIS_1.1.0_FAO_SAU_2025_08

# 2. Create patch branch
git checkout -b release/1.1.0-fmfo-patch

# 3. Make minimal change
# Edit R/get_fmfo_allocation.R or similar
git commit -m "fix: Update fishmeal prioritization for species X"

# 4. Tag the patch
git tag -a v1.1.0-patch1 -m "v1.1.0 with fishmeal prioritization fix"

# 5. Push for AWS run
git push origin release/1.1.0-fmfo-patch --tags

# Result: Exact AWS run code + minimal change, fully traceable
```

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
- run/ARTIS_1.1.0_FAO_only_2025_09
- run/ARTIS_2.0.0_SAU_test_2025_10
```

## Summary

This workflow provides:
- ✅ **Perfect reproducibility** - exact commit that ran on AWS
- ✅ **Clean Git history** - main branch has tidy release tags
- ✅ **Scientific rigor** - can reproduce any run years later
- ✅ **Flexibility** - can create patches from exact run states
- ✅ **Documentation** - clear lineage of code versions and data

The "dangling" tag is not a problem - it's your reproducibility guarantee.


# Gitflow Workflow: Maintenance Release with Divergent Develop Branch

## Scenario

You need to create a **maintenance release v1.2.0** from an older stable base (v1.1.0) while your `develop` branch has moved far ahead with v2.0.0 changes. This workflow allows you to:

- Release v1.2.0 on `main` with a specific feature from `develop-fm-species-list`
- Keep v2.0.0 development in `develop` independent and unaffected
- Maintain both v1.x and v2.x as parallel release lines

## Branch State

```
main:     v1.0 ─── v1.1.0 ────────────────────── (will add v1.2.0 here)
                      │
                      │
develop:             v1.1.0 ─── [extensive v2.0 work] ─── (working toward v2.0.0)
                                    (far ahead of main)

develop-fm-species-list: ─── [fishmeal feature] ─── (to be cherry-picked)
```

## Workflow Steps

### Step 1: Create Release Branch from v1.1.0

Start from the stable v1.1.0 tag, **not** from the current `develop` branch.

```bash
# Start from v1.1.0 tag
git checkout v1.1.0

# Create release branch
git checkout -b release/1.2.0
```

### Step 2: Identify Commits to Cherry-Pick

Find the specific commits in `develop-fm-species-list` that contain only the feature you want.

```bash
# View commits on feature branch that aren't in v1.1.0
git log v1.1.0..develop-fm-species-list --oneline

# View file changes to identify fishmeal-specific commits
git log v1.1.0..develop-fm-species-list --oneline --stat

# Look for commits that only touch the target files
# Example: R/get_fmfo_allocation.R or similar
```

### Step 3: Cherry-Pick the Feature

Apply only the specific commits you need.

```bash
# Cherry-pick specific commit(s)
git cherry-pick <commit-sha>

# If multiple related commits, pick them in order:
git cherry-pick <commit-sha-1>
git cherry-pick <commit-sha-2>

# If conflicts occur, resolve them:
git add <resolved-files>
git cherry-pick --continue
```

**Verify the changes:**

```bash
# Check what files changed compared to v1.1.0
git diff v1.1.0..HEAD --name-only

# Should show ONLY the feature-specific files
# If you see unexpected files, you cherry-picked too much!

# View the actual changes
git diff v1.1.0..HEAD
```

### Step 4: Prepare Release

Update version numbers and documentation.

```bash
# Update DESCRIPTION file
# Change version from 1.1.0 to 1.2.0

# Update CHANGELOG.md
cat >> CHANGELOG.md << 'EOF'

## v1.2.0 (2025-11-03)

### Added
- Fishmeal species prioritization logic

### Changed  
- Updated FMFO allocation function

### Notes
- Cherry-picked from develop-fm-species-list
- Base: v1.1.0 (commit 83ed281)
- Maintenance release on v1.x line while v2.0 is in development
EOF

# Commit version bump
git add DESCRIPTION CHANGELOG.md
git commit -m "chore: Prepare release v1.2.0"
```

### Step 5: Merge to Main and Tag

```bash
# Update and merge to main
git checkout main
git pull origin main
git merge --no-ff release/1.2.0 -m "Release v1.2.0: Add fishmeal prioritization

Maintenance release on v1.x line.
Cherry-picked from develop-fm-species-list.
Base: v1.1.0"

# Tag the release
git tag -a v1.2.0 -m "Release v1.2.0

Added fishmeal species prioritization feature to v1.1.0 base.

Changes:
- Enhanced FMFO allocation logic
- Cherry-picked from develop-fm-species-list

Data: Same v1.1.0 input data
Purpose: AWS rerun with updated fishmeal logic

Base: v1.1.0 (commit 83ed281)
Feature commits: <commit-sha-1>, <commit-sha-2>"

# Push main and tags
git push origin main --tags
```

### Step 6: Tag AWS Run

Create a separate tag for reproducibility of the AWS run.

```bash
# Tag for AWS run reproducibility
git tag -a run/ARTIS_1.2.0_SAU_2025_11 -m "AWS production run: v1.2.0 with SAU data

Run date: 2025-11-03
Data: v1.1.0 input data (1996-2023)
Instance: c5.9xlarge
Purpose: Production run with updated fishmeal logic"

git push origin run/ARTIS_1.2.0_SAU_2025_11
```

### Step 7: **Do NOT Back-Merge to Develop**

This is the key difference from a standard Gitflow release.

**Why skip the back-merge?**
- `develop` is working toward v2.0.0 (intentionally diverged)
- v1.2.0 is a maintenance release on the v1.x line
- Merging would unexpectedly pull v1.2.0 changes into v2.0.0
- The two release lines should remain independent

### Step 8: Optional - Create Maintenance Branch

If you anticipate more v1.x releases (v1.2.1, v1.3.0, etc.):

```bash
# Create a v1.x maintenance branch from v1.2.0
git checkout v1.2.0
git checkout -b maint/1.x

# Push it
git push origin maint/1.x
```

### Step 9: Cleanup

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

## What About the Feature in Develop?

You have two options for `develop-fm-species-list`:

### Option A: Feature Eventually Goes to v2.0

If the fishmeal feature is also needed in v2.0:

```bash
# Later, when ready for v2.0:
git checkout develop
git merge --no-ff develop-fm-species-list -m "Merge fishmeal feature for v2.0"

# The feature will be in BOTH v1.2.0 and v2.0.0
# They arrived via different paths (cherry-pick vs. merge) - this is OK!
```

### Option B: Feature Only in v1.x Line

If the feature is **only** relevant to v1.x:

```bash
# Don't merge develop-fm-species-list to develop
# The feature lives only in the v1.2.0 release line
```

## Future Releases

### For v2.0.0 (from develop)

```bash
# When v2.0.0 is ready
git checkout develop
# ... finish v2.0 work ...

# Create release branch
git checkout -b release/2.0.0
# ... version bump, changelog ...

# Merge to main
git checkout main
git merge --no-ff release/2.0.0 -m "Release v2.0.0: Major rewrite"
git tag -a v2.0.0 -m "Release v2.0.0"

# Back-merge to develop (for v2.x line)
git checkout develop
git merge --no-ff main

# Push
git push origin main develop --tags

# Now v1.2.0 and v2.0.0 both coexist on main
```

### For Future v1.x Patches

If you need v1.2.1 or v1.3.0 later:

```bash
# Start from maint/1.x or v1.2.0
git checkout maint/1.x
git checkout -b release/1.2.1

# Make changes
git commit -m "fix: Critical bug in v1.x"

# Merge to main (skip back-merge to develop)
git checkout main
git merge --no-ff release/1.2.1
git tag -a v1.2.1 -m "Hotfix for v1.x line"
git push origin main --tags

# Merge back to maint/1.x
git checkout maint/1.x
git merge --no-ff main
git push origin maint/1.x
```

## Key Principles

### ✅ DO:
- Create maintenance releases from older stable tags (v1.1.0)
- Cherry-pick specific features rather than merging entire branches
- Keep v1.x and v2.x development independent
- Tag AWS runs separately from version releases
- Document which commits were cherry-picked

### ❌ DON'T:
- Back-merge maintenance releases (v1.2.0) to divergent develop
- Merge entire feature branches that include v2.0 changes
- Assume develop and main should always be in sync

## Summary

This workflow enables **parallel release lines**:

✅ **v1.2.0 releases on main** - maintenance release with specific feature  
✅ **v2.0.0 development continues in develop** - unaffected by v1.2.0  
✅ **Both coexist on main** - main contains history of all releases  
✅ **Independent lifecycles** - v1.x and v2.x can evolve separately  
✅ **Clean reproducibility** - AWS run tags preserve exact states  

Your `main` branch becomes the **historical record of all releases**, regardless of which development line they came from. Users can check out `main` and see the complete release history:

```bash
git log --oneline --graph main
# Shows both v1.x and v2.x releases merging into main
```

This is a standard practice for **long-lived support** of major versions while developing the next generation.