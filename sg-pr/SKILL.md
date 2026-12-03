---
name: sg-pr
description: >
  /sg-pr <issue-number> opens or updates one pull request for the pushed
  agent/{N}-{slug} branch. The worker that followed /sg-tdd hands that
  branch. Do not merge.
argument-hint: "<issue-number>"
user-invocable: false
allowed-tools: [Bash, Read]
---

# /sg-pr

## Overview

`/sg-pr` opens or updates one pull request for TICKET `<N>` and returns the URL and the number.

## When to Use

- **Use when:** the worker that followed `/sg-tdd` hands the issue number and the pushed branch.
- **Do NOT use when:** the remote branch is missing. Return that fact to the worker. Do not create a branch. A review belongs to `/sg-review`. A merge belongs to `/sigma-merge`.

## Input

`$ARGUMENTS` is one issue number `<N>`. A missing number stops the run. Ask once for the issue number. Do not guess `<N>` from a file name.

The TICKET body holds the acceptance ids, the script paths, and the `agent/{N}-{slug}` line.

## Steps

### Step 1 - Take the handed branch

The worker hands the issue number and the pushed branch. Do not ask whether review is done. Do not mark acceptance ids. Do not write a verdict. Judging the diff is `/sg-review`.

Done:

- The issue number is recorded.
- The branch is recorded.

Continue at Step 2.

### Step 2 - Confirm the pushed branch

Read the TICKET with `gh issue view <N> --json title,body`. Copy the `agent/{N}-{slug}` line, the acceptance ids, and the script paths from that body. Do not invent an id. Do not invent a path. Do not invent a slug.

Confirm the branch is on the remote:

```bash
git ls-remote --heads origin <branch>
```

Stop when that command prints nothing. Stop when the TICKET has no `agent/{N}-{slug}` line. Return that fact to the worker. Do not create a branch. Do not commit. Do not push.

When the body lists more than one `agent/<N>-` branch, ask once which branch.

Done:

- `git ls-remote --heads origin <branch>` prints one branch.
- This command creates no commit.

### Step 3 - Open or update one pull request

Writes are the pull request title and body only.

When the handoff names a factory branch, `factory/<YYYY-MM-DD>-<slug>`, open or update one pull request for that head. The base is the repo default branch. Pass `--base <default>`. The title is the factory branch name. The body lists each ticket title from the handoff. Use one paragraph per title. Do not write `Closes #<N>`. Do not open a pull request for an `agent/` branch in that same handoff. When an open pull request for the factory head exists, edit it. Do not open a second one. Return the URL and the number. Stop this step.

Done:

- A factory pull request does not write `Closes #<N>`.

When the head is `agent/{N}-{slug}`, list open pull requests for that head:

```bash
gh pr list --head <branch> --state open --json number
```

When the list has zero rows, run `gh pr create --head <branch> --title "<issue title>" --body-file <temp>`. When the list has one row, return that URL. Edit that same pull request with `gh pr edit <number> --title "<issue title>" --body-file <temp>`. The body still matches the ticket. Do not open a second pull request. When the list has more than one row, stop. Report the numbers.

The title is the TICKET title. Omit `--base`. The repo default applies. Do not pass `--fill`. A `--body` string drops line 1 when quotes break. Write the body to a temp file outside the repo. Pass `--body-file`.

The body is these three parts, in this order. It ends there:

```text
Closes #<N>

## Summary
<one short paragraph from the issue title and the script paths>

## What to look at
Acceptance: <ids copied from the TICKET, or "none in the issue">
Scripts: <script paths copied from the TICKET, or "none named in the issue">
```

Done:

- `gh pr view <number> --json number,body,state` shows state `OPEN`.
- An agent pull request starts with `Closes #<N>`.
- Line 1 of `body` is `Closes #<N>`.
- The summary and What to look at follow.

### Step 4 - Return the URL and stop

Return the pull request URL and number to the worker. Do not wait for a ready verdict. Do not merge. A merge here skips `/sigma-merge`. Do not enable auto-merge. Do not name a next command for the user.

Done:

- The return is one open pull request URL and number.
- The pull request state is `OPEN`.
- This command does not merge.
