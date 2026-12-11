---
name: sg-prototype
description: /sg-prototype. Build and iterate on a throwaway prototype inside an isolated `.worktrees/prototype/<slug>` worktree across multiple turns until the user types `done`. Use for Sigma workbook/formula/layout experiments, logic/state spikes, or comparing 3-5 distinct UI structures before specifying production work.
---

# /sg-prototype

Source: Adapted from mattpocock/skills (MIT).

Build a **throwaway prototype** in an isolated git worktree to answer **one uncertain design question**, keeping the session alive across follow-up turns until the user types `done`.

## 1. Set up the session worktree

1. Find the main checkout path `<main>` via `git worktree list` (the path not under `.worktrees/`). Run all worktree management commands with `git -C <main>`.
2. Fetch remote refs (`git -C <main> fetch --prune`) and resolve `<default>` (`origin/HEAD` or `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`).
3. Pick a short kebab-case `<slug>` for the prototype.
4. Create `.worktrees/prototype/<slug>` on branch `prototype/<slug>` from `origin/<default>` (or reuse it if continuing this slug in the current session):

```bash
git -C <main> worktree add -b prototype/<slug> .worktrees/prototype/<slug> origin/<default>
```

## 2. Frame the one design question and choose the prototype shape

Before writing code or specs, state the **single design question** this prototype needs to answer, then pick the matching shape:

- **Logic / state spike:** A minimal runnable spike that exercises a state model, formula semantics, data shape, or interaction contract.
- **UI variations:** **3–5 genuinely distinct structural options** (different layouts, flows, or information hierarchies — not cosmetic tweaks to one layout) so the user can compare directions directly.
- **Sigma scratch workbook / spec experiment:** Test workbook layout, formulas, controls, or element-rep YAML structure using `wb-rep.rb verify` (`dryRun: true`) or a clearly marked **disposable scratch workbook ID**. **NEVER mutate a shared live production workbook.**

### Throwaway constraints

- **No production hardening:** skip edge-case scaffolding, abstractions, and polish that does not serve the design question.
- **No tests and no persistence by default:** use in-memory/mocked data or scratch-only specs unless persistence is the exact question being tested.
- Maintain a living `.worktrees/prototype/<slug>/prototype-notes.md` recording:
  - the design question,
  - the options/variations tried (and any scratch workbook ID or preview command),
  - key observations and tradeoffs from each iteration.

## 3. Stay alive across follow-up turns

- **Do NOT delete the worktree or stop after the first pass.**
- Keep the worktree, scratch files, local preview server (if any), and disposable scratch workbook alive across follow-up turns in the same chat so the user can inspect, react, and iterate.
- On each follow-up turn, modify the prototype in `.worktrees/prototype/<slug>/` and update `prototype-notes.md` in place.
- End **every non-final reply** with this short status footer:

```text
Worktree: .worktrees/prototype/<slug>
Branch: prototype/<slug>
Preview / Scratch Workbook: <local URL or disposable scratch workbook ID, or none>
Type `done` when you want me to finalize the prototype and clean up the worktree.
```

## 4. Cleanup — ONLY on `done` (or `done --discard`)

Cleanup triggers **only** when the user explicitly types `done` or `done --discard`.

### On `done`

1. Stop any local preview server started during this session.
2. If a disposable scratch Sigma workbook was used, remind the user of its ID and clean it up only if the user asks.
3. Write the final decision, winning direction (if any), and key observations into `.worktrees/prototype/<slug>/prototype-notes.md`.
4. Stage and commit cleanly on `prototype/<slug>`:
   ```bash
   git -C .worktrees/prototype/<slug> add -A
   git -C .worktrees/prototype/<slug> commit -m "prototype(<slug>): finalize notes and evidence"
   ```
5. Record `<branch>@<full-sha>` (`git -C .worktrees/prototype/<slug> rev-parse HEAD`). If an owning issue or ticket was named (for example from `/wayfinder`), post a concise pointer (`prototype/<slug>@<full-sha>` plus the decision summary) to that issue.
6. Remove the worktree from `<main>` **without `--force`**:
   ```bash
   git -C <main> worktree remove .worktrees/prototype/<slug>
   ```
   If uncommitted files remain, **stop and report them** instead of forcing removal.
7. **Keep the unmerged evidence branch `prototype/<slug>` by default** so downstream `/sigma-plan`, `/sigma-to-spec`, or `/wayfinder` can reference it.

### On `done --discard`

1. Stop any local preview server started during this session and remind/clean up any disposable scratch Sigma workbook if the user asks.
2. Remove `.worktrees/prototype/<slug>` from `<main>`.
3. Delete the local `prototype/<slug>` branch (`git -C <main> branch -D prototype/<slug>`).

## Guardrails

- **Never mutate a shared live production Sigma workbook** — use `wb-rep.rb verify` (`dryRun: true`) or an explicitly disposable scratch workbook ID.
- **Never touch sibling worktrees** — leave `.worktrees/implement-*`, `.worktrees/factory-*`, `.worktrees/research/*`, `.worktrees/review/*`, and any other `.worktrees/prototype/<other-slug>` untouched.
- **Never merge `prototype/<slug>` into `main`/`master`** and never open a PR for a prototype branch.
