# Git Workflow: Reproducible AWS Run Tags with Feature Branch Rebasing

**Created by Anthropic AI Positron Assistant with @theamarks discussing software dev workflow** Needs clean up but generally outlines difference in tags and releases in ARTIS model development. 

## Overview
This workflow preserves exact reproducibility of AWS runs while maintaining clean Git history through rebasing. The key principle: **AWS run tags are "time capsules"** - they preserve the exact commit SHA that ran on AWS, even if that commit becomes dangling after rebasing.

## Workflow Steps

### 1. Development and AWS Run Tagging

```bash
# Create and work on feature branch
git checkout -b feature/add-s3-wrapper develop

# Make commits
git commit -m "Add S3 wrapper functionality"
git commit -m "Update data processing logic"

# Before AWS run, tag the exact commit state
git tag -a run/ARTIS_1.1.0_FAO_SAU_2025_08 -m "AWS run: FAO and SAU data, 1996-2023"
git push origin feature/add-s3-wrapper
git push origin run/ARTIS_1.1.0_FAO_SAU_2025_08

# Note: Tag now points to commit ABC123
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