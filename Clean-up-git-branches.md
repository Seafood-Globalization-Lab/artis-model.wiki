This guide covers how to remove stale local branches that no longer exist on the remote (GitHub).

Over time, local repositories accumulate branches that have already been merged and deleted
on the remote. They create clutter and can cause confusion if you forget their status or they
diverge from the remote.

## Step 1: Review Current Branch State

Before making any changes, review the current state of all branches.

To see all local and remote tracking branches:

```bash
git branch -a
```

To see local branches only, with the last commit SHA and message for each:

```bash
git branch -v
```

To see local branches with remote tracking info (used in the steps below):

```bash
git branch -vv
```

## Step 2: Fetch and Prune Remote Tracking Refs

Sync your local knowledge of the remote and remove references to branches that no longer exist there:

```bash
git fetch --prune
```

This does not delete your local branches — it only updates remote tracking refs (e.g., `origin/my-branch`).

## Step 3: Identify Stale Local Branches

List local branches whose remote counterpart is gone:

```bash
git branch -vv | grep ': gone]'
```

Branches marked `gone` had a remote tracking branch that no longer exists on GitHub.

## Step 4: Delete Stale Local Branches

This project uses a rebase-and-merge workflow for all pull requests (feature branches
into `develop`, `develop` into `main`). Because rebasing rewrites commit SHAs, Git cannot
confirm that a rebased branch's original commits are present in the target branch's history,
even when all the changes are there. As a result, the safe-delete flag (`-d`) will often
refuse to delete branches that have been fully merged via rebase.

Force delete is the correct command for this workflow:

```bash
git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -D
```

If you want to be cautious, run the safe delete first and review any branches it refuses
before force-deleting them individually:

```bash
# Safe delete — skips branches with unrecognized commit history
git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -d

# Force delete a specific branch after confirming its PR was merged on GitHub
git branch -D branch-name
```

## Step 5 (Optional): Delete a Remote Branch on GitHub

If a branch was not automatically deleted after its PR was merged, remove it from GitHub manually:

```bash
git push origin --delete branch-name
```

Then re-run Step 2 to prune the now-stale remote tracking ref:

```bash
git fetch --prune
```

## Notes

- Your current branch is never affected by the cleanup commands above.
- Purely local branches that were never pushed will not appear as `gone` and will be unaffected.
- Run `git branch -vv` at any time to see the full status of all local branches and their remote counterparts.

## When to Do This

- After a pull request is merged
- After a sprint ends
- Periodically as part of repository maintenance