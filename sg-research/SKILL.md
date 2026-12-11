---
name: sg-research
description: /sg-research. Run a multi-turn interactive research session in an isolated `.worktrees/research/<slug>` worktree against high-trust primary sources, maintaining a living cited Markdown evidence file across follow-up turns until the user types `done`. Use when the user wants a topic researched, docs or API facts gathered, or reading legwork delegated to a background agent.
---

# /sg-research

Source: Adapted from mattpocock/skills (MIT).

Run research as a **multi-turn interactive session** inside an isolated git worktree so follow-up questions build on the same evidence without polluting the main checkout.

## 1. Set up the session worktree

When inside a git repository:

1. Find the main checkout path `<main>` via `git worktree list` (the path not under `.worktrees/`). Run all worktree management commands with `git -C <main>`.
2. Fetch remote refs (`git -C <main> fetch --prune`) and resolve `<default>` (`origin/HEAD` or `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`).
3. Pick a short kebab-case `<slug>` for the research topic.
4. Create `.worktrees/research/<slug>` on a new branch `research/<slug>` from `origin/<default>` (or reuse it if continuing this slug in the current session):

```bash
git -C <main> worktree add -b research/<slug> .worktrees/research/<slug> origin/<default>
```

When **no git repository exists**, fall back to a dedicated directory in the OS temp directory (for example, `${TMPDIR:-/tmp}/sg-research-<slug>/`) and keep `research-<slug>.md` there.

## 2. Delegate heavy reading to a background sub-agent

Spin up a **background sub-agent** with a fresh context window for heavy reading legwork so the main session stays responsive.

Its job:

1. Investigate the question against **high-trust primary sources** (official documentation, source code, specs, first-party APIs), not secondary write-ups. Follow every claim back to the source that owns it.
2. Write or update the living cited Markdown evidence file `.worktrees/research/<slug>/research-<slug>.md` (or `<temp-dir>/research-<slug>.md` outside git), citing the exact primary source (URL, file path, symbol, or endpoint) for every claim.
3. Separate verified facts, open questions, and gaps where no primary source confirmed the answer.

## 3. Stay alive across follow-up turns

- **Do NOT delete the worktree or close the session after the first answer.**
- Assume follow-up turns in the same chat: the user may narrow the question, challenge a finding, or ask to dig deeper.
- On follow-up turns, run additional background sub-agent passes as needed and update `research-<slug>.md` in place inside `.worktrees/research/<slug>/`.
- End **every non-final reply** with this short status footer:

```text
Worktree: .worktrees/research/<slug>
Branch: research/<slug>
Type `done` when you want me to finalize the evidence and clean up the worktree.
```

(When running in the non-git temp-dir fallback, show the temp directory path and omit the branch line.)

## 4. Cleanup — ONLY on `done` (or `done --discard`)

Cleanup triggers **only** when the user explicitly types `done` or `done --discard` (or when an AFK caller such as `/wayfinder` finishes its autonomous research ticket run).

### On `done`

1. Finalize the conclusions, citations, and open questions in `.worktrees/research/<slug>/research-<slug>.md`.
2. Stage and commit cleanly on `research/<slug>`:
   ```bash
   git -C .worktrees/research/<slug> add research-<slug>.md
   git -C .worktrees/research/<slug> commit -m "research(<slug>): finalize evidence"
   ```
3. Record the exact commit pointer `<branch>@<full-sha>` (`git -C .worktrees/research/<slug> rev-parse HEAD`). If an owning issue or ticket was named (for example from `/wayfinder`), post a concise evidence pointer (`research/<slug>@<full-sha>` plus a brief summary) to that issue.
4. Remove the worktree from `<main>` **without `--force`**:
   ```bash
   git -C <main> worktree remove .worktrees/research/<slug>
   ```
   If uncommitted or untracked files block removal, **stop and report them** rather than forcing removal.
5. **Keep the unmerged evidence branch `research/<slug>` by default** so downstream `/sigma-plan`, `/sigma-to-spec`, or `/wayfinder` can reference it. (If invoked by a `/wayfinder` AFK subagent, push `research/<slug>` to `origin` and open no PR.)

### On `done --discard`

1. Remove `.worktrees/research/<slug>` from `<main>`.
2. Delete the local `research/<slug>` branch (`git -C <main> branch -D research/<slug>`).
3. Outside git, delete the session temp directory.

## Guardrails

- **Never touch sibling worktrees** — leave `.worktrees/implement-*`, `.worktrees/factory-*`, `.worktrees/prototype/*`, `.worktrees/review/*`, and any other `.worktrees/research/<other-slug>` untouched.
- **Never merge `research/<slug>` into `main`/`master`** and never open a PR for a research branch.
