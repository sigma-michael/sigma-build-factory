---
name: sigma-build-factory
description: "/sigma-build-factory: Build a Sigma spec or picked set of tickets onto one integration branch with serialized live publishes, verification, review, and PR handoff."
user-invocable: true
disable-model-invocation: true
---

# /sigma-build-factory

Source: Adapted from mattpocock/skills (MIT).

Build a Sigma spec (from `/sigma-to-spec` + `/sigma-to-tickets`) or an explicit set of ticket numbers (from `/sigma-pick-tickets`, e.g. `/sigma-build-factory 12 15 19`) onto a single **`factory/<slug>` integration branch**, without live-Sigma publish race conditions.

The tickets are not a linear checklist. They are a **task graph** with blocking relationships between them, so there is always a **frontier** of ready tickets that can run concurrently.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, target Sigma workbook/data-model IDs, and previous commits. Do not duplicate information already available via pointers.

**Implementer subagents** run in the background in parallel worktrees for maximum concurrency, while **live Sigma publishes are strictly serialized per workbook ID / data-model ID** after merging into the integration branch.

## Inputs

Accept either:

1. **A spec issue** (with its associated child tickets and blocking edges from `/sigma-to-tickets`), or
2. **Explicit ticket numbers** passed by the user or fenced by `/sigma-pick-tickets` (e.g. `/sigma-build-factory 12 15 19`).

Fetch the spec (if any) and every target ticket from the issue tracker, and map each ticket to the files and Sigma resource IDs (`workbookId` / `dataModelId`) it touches.

## Live-Publish Concurrency Model

Sigma's workbook (`PUT /v2/workbooks/{id}/contents`) and data-model (`PUT /v2/dataModels/{id}/spec`) APIs replace the full representation. Two concurrent pushes to the same ID clobber each other. Prevent race conditions with three rules:

1. **Fresh baseline before fan-out:** Authenticate via `/sg-api` (`SIGMA_BASE_URL`, `SIGMA_API_TOKEN`) and pull the latest live state onto `factory/<slug>` before spawning any implementer subagent:
   - Workbooks (`/sg-workbooks`): `wb-rep.rb pull <workbook-id> workbooks/<slug>`
   - Data models (`/sg-data-models`): `GET /v2/dataModels/{id}/spec` saved to `data-models/<slug>/spec.json`
   Commit any baseline drift to `factory/<slug>` so every ticket worktree starts from the same synchronized state.
2. **Parallel implementers never mutate live Sigma:** Implementer subagents work concurrently in isolated worktrees (`.worktrees/agent-<ticket-slug>` on branch `agent/<ticket-slug>`) on disjoint files (`workbooks/<slug>/...`, `data-models/<slug>/spec.json`, `scripts/`). Inside a worktree, implementers run **offline validation + live dry-run only** (`validate-spec.sh`, `wb-rep.rb lint`, `wb-rep.rb verify`) — never `wb-rep.rb push` or `PUT` against a shared live workbook or data model.
3. **Serialize live publishes per workbook ID / data-model ID:** Only the **merger subagent** (or a single queued publish step per target ID after merging into `factory/<slug>`) pushes to live Sigma. **Never allow two concurrent subagents to `wb-rep.rb push` to the same workbook ID or `PUT /v2/dataModels/{id}/spec` to the same data-model ID simultaneously.** If two frontier tickets target the same single-file `data-models/<slug>/spec.json`, merge and publish them one at a time so server-assigned IDs stay intact.

## Steps

### 1. Read the task graph and map Sigma targets

Read the spec (when provided) and all target tickets to build the dependency task graph, identify the initial **frontier** of unblocked tickets, and list every affected `workbookId`, `dataModelId`, and repo path (`workbooks/<slug>/...`, `data-models/<slug>/spec.json`, `scripts/`).

### 2. (Optional) Run an exploration subagent

If the tickets require upfront discovery (warehouse paths, column names, existing element IDs, codebase conventions, or external docs), run one **exploration subagent** that saves markdown notes outside the repo where all subsequent subagents can read them by path pointer.

### 3. Create the integration branch and sync the Sigma baseline

Create the integration branch `factory/<slug>` from `main`.

Authenticate via `/sg-api` to obtain `SIGMA_BASE_URL` and `SIGMA_API_TOKEN`, then pull the latest live state onto `factory/<slug>` for every existing target resource so all worktrees start from a fresh baseline:

- **Workbooks:** `wb-rep.rb pull <workbook-id> workbooks/<slug>`
- **Data models:** `GET /v2/dataModels/{id}/spec` → `data-models/<slug>/spec.json`

Commit the synced baseline on `factory/<slug>` if it changed.

If the issue tracker closes work through PRs, or the user asks for one, open a **draft PR** from `factory/<slug>` against `main` right after the first ticket merges in Step 5 (a branch with no commits ahead of `main` cannot open one), marked as closing the spec (if applicable) and every built ticket (`Closes #<n>`).

### 4. Fan out frontier tickets to parallel implementer subagents

For each ready ticket on the frontier, spawn a fresh background **implementer subagent** in its own git worktree under `.worktrees/agent-<ticket-slug>` on branch `agent/<ticket-slug>`. Pass sparse context pointers (ticket #, spec pointer, exploration notes, target paths/IDs).

Each implementer subagent:

- Confirms its worktree is based on the latest `factory/<slug>` tip before starting, and resets onto it if not.
- Calls the Skill tool with `/sg-tdd` (which uses `/sg-api`, `/sg-workbooks`, and `/sg-data-models` as needed) to build the ticket against disjoint files (`workbooks/<slug>/...`, `data-models/<slug>/spec.json`, `scripts/`).
- Runs **offline validation + live dry-run only** — no live mutation of shared Sigma assets:
  - Workbooks: `validate-spec.sh`, `wb-rep.rb lint`, `wb-rep.rb verify`
  - Data models: JSON schema/ID checks against the pulled `data-models/<slug>/spec.json` (preserving server-assigned IDs)
  - Scripts/code: unit and integration tests per `/sg-tdd`
- Merges the latest `factory/<slug>` tip into `agent/<ticket-slug>`, re-runs validation/tests, commits, and reports done with its changed files and dry-run output.

### 5. Merge and serialize live publishes per resource ID

As each implementer subagent completes, hand its branch to a **merger subagent**. Serialize merges and live publishes per `workbookId` / `dataModelId` (at most one active publish per ID at any time):

1. Merge `agent/<ticket-slug>` into `factory/<slug>` and resolve any conflicts.
2. Re-run validation on the integrated tree: `validate-spec.sh` + `wb-rep.rb lint` (and any script/code tests).
3. Execute a **single serialized live publish + verification** for each Sigma resource ID touched by the ticket:
   - **Workbooks:** run `wb-rep.rb push workbooks/<slug>`, then `verify-workbook.sh <workbook-id>`. If the server assigned or normalized IDs/prefixes, pull read-back state and commit it on `factory/<slug>` so later frontier tickets inherit the canonical IDs.
   - **Data models:** run `PUT /v2/dataModels/{id}/spec`, then `GET /v2/dataModels/{id}/spec` read-back verification (confirming preserved IDs and expected elements/columns/metrics), and commit the read-back `data-models/<slug>/spec.json` on `factory/<slug>`.
4. Push `factory/<slug>` (and open the draft PR after the first merged ticket if not yet open).

### 6. Advance the frontier

Whenever a merged ticket unblocks downstream tickets in the task graph, immediately launch fresh implementer subagents for the newly ready frontier tickets from the updated `factory/<slug>` tip. Repeat Steps 4–6 until every ticket in the run is merged and published.

### 7. Review, visually verify, and fix on the integration branch

Once all tickets are merged and published from `factory/<slug>`:

1. Call the Skill tool with `/sg-review` on `factory/<slug>` pinned against `main`, covering:
   - **Standards** (repo conventions and smell baseline)
   - **Spec** (requirements fidelity across the spec and all built tickets)
   - **Verification** of live Sigma artifacts:
     - Rendered page PNGs via `wb-rep.rb render workbooks/<slug>` (inspecting every affected page for `Invalid Query`, clipped text, empty visuals, or broken formulas)
     - Full-refresh browser screenshots for interactive UI, controls, actions, and published-view writeback / input tables
     - Data-model `GET /v2/dataModels/{id}/spec` read-back verification where data models changed
2. If `/sg-review` or verification raises any findings, fix all of them in **one fresh implementer subagent** on `factory/<slug>`, then **re-push** (serialized per workbook/data-model ID) and **re-verify** (`validate-spec.sh`, `wb-rep.rb lint`, `verify-workbook.sh <id>`, `wb-rep.rb render`, browser check, or data-model `GET` read-back).

### 8. Format the PR with `/sg-pr` and clean up worktrees

1. Call the Skill tool with `/sg-pr` to write (or rewrite) the `factory/<slug>` PR body, keeping all `Closes #<n>` references for the spec and tickets and including:
   - Sigma workbook and/or data-model URLs
   - Validation and verification logs (`validate-spec.sh`, `wb-rep.rb lint`, `verify-workbook.sh`, `GET` read-back)
   - Before/after screenshots (`wb-rep.rb render` PNGs and full-refresh browser captures)
2. Comment the `/sg-review` reports on the PR and mark the PR ready for review (or, if the tracker does not use PRs, resolve each ticket per the tracker workflow and report `factory/<slug>`).
3. Clean up all implementer subagent worktrees under `.worktrees/` using `git worktree remove <path>` (without `--force`; report any dirty worktree instead of discarding uncommitted work). Leave `factory/<slug>` intact for review and merge.

### 9. Closing loop: present, handle feedback, and hand off to `/sigma-merge`

1. Present a concise **ticket summary table** (ticket #, title, target Sigma resource/URL, verification status) and the **PR link**, then **wait for user review**.
2. **If the user provides feedback:** invoke `/sigma-feedback` with the user's note and the full list of tickets this run built (each ticket number and the behavior it covers):
   - In-scope feedback routes back to `/sigma-implement` on the existing `factory/<slug>` integration branch (do not open a second branch); re-validate, re-push serialized per ID, re-verify, update the PR, and return to waiting for user review.
   - Out-of-scope feedback is filed by `/sigma-feedback` via `/sg-create-ticket` as a separate ticket whose next command is `/sigma-plan`.
3. **Once the user accepts:** do **not** merge into `main` inside `/sigma-build-factory`. Output a fenced code block containing only the merge command:

```text
/sigma-merge <pr-number>
```

## Hard Rules

- **No concurrent live publishes to the same ID:** Never allow two subagents to run `wb-rep.rb push` against the same `workbookId` or `PUT /v2/dataModels/{id}/spec` against the same `dataModelId` at the same time.
- **Implementers stay dry-run:** Concurrent worktrees run offline validation and live dry-runs (`validate-spec.sh`, `wb-rep.rb lint`, `wb-rep.rb verify`) only; live `push` / `PUT` happens serialized after merge onto `factory/<slug>`.
- **Never merge to `main` here:** Merging and post-merge branch cleanup belong exclusively to `/sigma-merge <pr-number>`.
- **Feedback goes through `/sigma-feedback`:** Never silently fold out-of-scope requests into `factory/<slug>` or open a second branch for in-scope fixes.
