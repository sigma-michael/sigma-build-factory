---
name: sigma-merge
description: >
  /sigma-merge starts when the user invokes it and names pull request
  numbers. Ask in this chat when no number is named.
argument-hint: "<pr-numbers>"
user-invocable: true
disable-model-invocation: true
allowed-tools: [Bash, Read]
---

# /sigma-merge

## Overview

`/sigma-merge` merges only the pull request numbers named in this invocation.

## When to Use

- **Use when:** the user invokes `/sigma-merge` and names one or more pull request numbers in that invocation.
- **No numbers:** the invocation names none. Ask in this chat. When the answer names none, stop.
- **Do not use when:** the task is to build. Building is `/sigma-implement`.
- **Do not use when:** the task is to judge a diff. Judging the diff is `/sg-review`.
- **Browser-write comment:** a ticket comment that says `API write failed` is not a reason to skip a named pull request. Merge the numbers in this invocation.

## Input

`$ARGUMENTS` is the merge set. The merge set is the pull request numbers from this invocation. The number in `/sigma-merge` is the pull request number. Do not read that number as the issue number. An empty argument list is not a merge set.

When the invocation names no pull request numbers, run:

```bash
gh pr list --state open --json number,title,url
```

When that command prints no pull request, stop. When that command prints one or more pull requests, print in this chat, in this order. Print each candidate as its title and its URL. Under that text, a fenced code block contains only `/sigma-merge <number>`. One command per block. The last line asks which of these to merge. Ask in this chat. One question. Wait for the reply in this chat. Do not offer A, B, or C. When the answer names none, stop. Do not take numbers from `gh pr list` as permission. The user must name them in the reply.

Numbers in that reply are the merge set. Keep the order given.

## Steps

### Step 1 - View, then merge

`gh pr merge` has no `--delete-branch`. The merge does not delete the remote head.

For each named number, in order, save the view before the merge. Cleanup still needs the names.

```bash
gh pr view <n> --json number,state,url,headRefName,baseRefName
```

When `gh pr view` fails, stop. Report that the number is not a pull request. Do not look up an issue. Do not merge a different pull request.

When `headRefName` starts with `agent/`, merge it. That pull request is standalone. Do not invent a factory branch for it.

When `headRefName` starts with `factory/`, merge it. The base is main. This is the batch the user accepted.

When `state` is `MERGED`, skip `gh pr merge`. Keep the saved names for cleanup.

Otherwise read the repository default once. `gh repo view --json nameWithOwner --jq .nameWithOwner` prints `owner/name`. Use that owner and name in:

```bash
gh api graphql -f owner='<owner>' -f name='<name>' -f query='query($owner:String!,$name:String!){ repository(owner:$owner, name:$name) { viewerDefaultMergeMethod } }'
```

`SQUASH` passes `--squash`. `REBASE` passes `--rebase`. `MERGE` passes `--merge`.

```bash
gh pr merge <n> --squash
```

Replace `--squash` with the flag for the value above. When this invocation names one method, pass that flag instead. When it names two methods, print in this chat, in this order. Name the two flags. The last line asks which flag to pass. One question. Wait for the reply in this chat before `gh pr merge`. Do not offer A, B, or C. Pass that flag only. Do not pass `--admin` unless this invocation names `--admin`.

When the default query fails, stop. Report that error. Do not ask the user to name `--squash`, `--rebase`, or `--merge`.

When `gh pr merge` fails, run `gh pr view <n> --json number,state` on each earlier number in this invocation. Report which of those numbers are already `MERGED`. Then stop. Do not retry with `--admin` unless this invocation asked for `--admin`. Leave that pull request unmerged.

Done:

- Each named pull request is `MERGED`.
- A named standalone `agent/` head is merged into its base.
- A named `factory/` head is merged into its base.
- This command does not invent a factory branch.
- The sequence stops on the first merge error after it reports which earlier numbers are already `MERGED`.
- The failed pull request stays unmerged.
- `gh pr merge` has no `--delete-branch`.
- The method flag is the repository default.
- The method flag is the one method the user named.

### Step 2 - Fast-forward the base

Run git from the main checkout. The main checkout is the `git worktree list` path that is not under `.worktrees/`. A current directory under `.worktrees/` cannot remove that worktree.

When `git -C <main> status --porcelain` lists a tracked path other than `docs/requirements/REQUIREMENTS.md`, stop. Report those lines. Do not stash.

When the only tracked dirty path is `docs/requirements/REQUIREMENTS.md`, copy that file aside. Fast-forward. Copy it back so it stays uncommitted. Do not commit it. Do not stash any other path.

When every other dirty path is untracked, the merged diff is `git -C <main> diff --name-only HEAD...origin/<baseRefName>` after the fetch below. When none of those untracked paths is in that list, fast-forward. Leave those files untracked. Do not add them. An untracked path in that list stops the fast-forward. Do not stash.

After the fast-forward, Step 3 still removes a clean factory worktree.

```bash
git -C <main> fetch --prune
git -C <main> checkout <baseRefName>
git -C <main> merge --ff-only origin/<baseRefName>
```

Use `baseRefName` from Step 1. Fast-forward each distinct base once. When `--ff-only` refuses, stop. Report that refusal. Do not force-push. Force-push includes `--force-with-lease`.

Done:

- Each merged base matches `origin/<baseRefName>`.
- The reply says the main checkout is dirty.
- The reply says `--ff-only` refused.
- When the only tracked dirty path is `docs/requirements/REQUIREMENTS.md`, that file is copied aside for the fast-forward and put back uncommitted.
- Untracked paths outside the merged diff stay untracked.
- Untracked paths outside the merged diff do not stop `--ff-only`.
- A tracked dirty path other than the requirements file stops the fast-forward.
- An untracked path in the merged diff stops the fast-forward.

### Step 3 - Remove a clean worktree and the local branch

For each pull request that is `MERGED` in a factory batch, `headRefName` is `factory/<YYYY-MM-DD>-<slug>`. Outside a factory batch, `headRefName` is `agent/<N>-<slug>`.

Find the `git worktree list` row whose branch is `headRefName` and whose path is under `.worktrees/`. When `git -C <path> status --porcelain` is empty, run `git -C <main> worktree remove <path>` with no `--force`. When the status is not empty, stop. Report the path. Report the porcelain lines. Leave that worktree, its local branch, and the remote head in place. Do not continue cleanup after that stop.

When no `.worktrees/` path matches, continue to the branch delete. Do not `git worktree remove` the main checkout.

When local branch `headRefName` still exists and no worktree has it checked out, run `git -C <main> branch -d <headRefName>`. When `-d` refuses, stop. Report the branch. Do not run `git branch -D`. Do not delete the remote head.

After that worktree removal and that `git branch -d` both succeed, delete the remote head. When no `.worktrees/` path matches, delete the remote head only after `git branch -d` succeeds. When the worktree status is not empty, leave the worktree, the local branch, and the remote head in place.

```bash
git -C <main> push origin --delete <headRefName>
```

These three stay banned when the user asks for them: force-push, `git worktree remove --force`, and `git branch -D`. Stop. Report the request instead. `git push origin --delete` deletes that merged head. It is not a force-push.

Done:

- `git worktree list` no longer shows that clean path.
- The reply names the dirty path and cleanup stops.
- `git branch --list <headRefName>` is empty.
- The reply says `-d` refused.
- The remote head is gone only after that clean removal and that local delete.
- A dirty worktree still has its remote head.

### Step 4 - Report and stop

Print each named number, its URL, whether it merged, whether the worktree and the local branch were removed, and whether the remote head was deleted. Say the lane ends at `/sigma-merge`. Do not build. Do not review.

Done:

- The reply lists merged, removed, and retained.

## Hard rules

| Rule | Why / violation looks like |
|---|---|
| Merge the named pull request into its base. A standalone `agent/` head is that pull request. A `factory/` head is the batch. Do not invent a factory branch for a standalone pull request. | Refusing every `agent/` head leaves a standalone ticket unmerged. Inventing a factory branch splits a pull request that is already one ticket. |
| Merge only pull request numbers named in this invocation or in the reply in this chat. | `gh pr list` is not permission. |
| Fast-forward the main checkout with `--ff-only`. When the only tracked dirty path is `docs/requirements/REQUIREMENTS.md`, copy it aside. Fast-forward. Put it back uncommitted. When every other dirty path is untracked and outside the merged diff, fast-forward. Leave those files untracked. A tracked dirty path other than that file stops the fast-forward. An untracked path in the merged diff stops the fast-forward. Do not stash. | A tracked edit needs a human. Stashing hides work. An untracked file outside the diff leaves the checkout behind the merge. |
| Remove a `.worktrees/` path only when porcelain is empty. Delete the local branch with `git branch -d` only. Delete the remote head only after that clean removal and that local delete. | `--delete-branch` on the merge removes the local branch before the worktree check. `--force` drops uncommitted work. |
| Report the cleanup. Stop. Do not build. Do not review. | The next lane is not this command. |
