This guide covers how to remove stale local branches that no longer exist on the remote (GitHub).

Over time, local git repositories accumulate branches that have already been merged
and deleted on the remote. They can cause problems when the user forgets their status, they diverge from the origin version, and they create clutter.

The commands below help you identify and remove them.

## Step 1: Fetch and Prune Remote Tracking Refs

First, sync your local knowledge of the remote and remove any references to
branches that no longer exist there:

```bash
git fetch --prune
```

This does **not** delete your local branches — it only updates remote tracking
refs (e.g., `origin/my-branch`).

## Step 2: Identify Stale Local Branches

List local branches whose remote counterpart is gone:

```bash
git branch -vv | grep ': gone]'
```

Branches marked `gone` had a remote tracking branch that no longer exists.

## Step 3: Delete Stale Local Branches

### Safe delete (only deletes fully merged branches)

```bash
git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -d
```

### Force delete (deletes regardless of merge status)

```bash
git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -D
```

> **Caution:** Use `-D` carefully — it will delete branches with unmerged commits.

## Delete Stale Remote (GitHub) Branches

```bash
git branch -a
```

```bash 
git push origin --delete develop-feature-branch-name
```

```bash
git fetch --prune
```


## Notes

- Your **current branch** will never be deleted by these commands.
- Purely local branches you never pushed will **not** appear as `gone` and will
  be unaffected.
- Run `git branch -vv` at any time to see the full status of all local branches
  and their remote counterparts.

## When to Do This

Good times to run this cleanup:

- After a sprint ends
- After a pull request is merged
- Periodically as part of repository maintenance