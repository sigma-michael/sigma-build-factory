---
name: sigma-build-factory
description: "/sigma-build-factory: Build a Sigma spec or picked set of tickets onto one integration branch with serialized live publishes, verification, review, and PR handoff."
user-invocable: true
disable-model-invocation: true
---

# /sigma-build-factory

Source: Adapted from mattpocock/skills (MIT).

Build a Sigma spec (from `/sigma-to-spec` + `/sigma-to-tickets`) or an explicit set of ticket numbers (from `/sigma-pick-tickets`, e.g. `/sigma-build-factory 12 15 19`) onto a single **`factory/<slug>` integration branch** inside its own linked worktree **`.worktrees/factory-<slug>`**, without touching the primary checkout or introducing live-Sigma publish race conditions.

The tickets are not a linear checklist. They are a **task graph** with blocking relationships between them, so there is always a **frontier** of ready tickets that can run concurrently.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets (including each ticket's `### Blast Radius` sibling-update checklist), research notes, target Sigma workbook/data-model IDs, worktree paths, and previous commits. Do not duplicate information already available via pointers.

**Implementer subagents** run in the background in parallel linked worktrees under `.worktrees/` for maximum concurrency, while **live Sigma publishes are strictly serialized per workbook ID / data-model ID** after merging into `factory/<slug>` inside `.worktrees/factory-<slug>`.

## Inputs

Accept either:

1. **A spec issue** (with its associated child tickets and blocking edges from `/sigma-to-tickets`), or
2. **Explicit ticket numbers** passed by the user or fenced by `/sigma-pick-tickets` (e.g. `/sigma-build-factory 12 15 19`).

Fetch the spec (if any) and every target ticket from the issue tracker, and map each ticket to the files, `### Blast Radius` sibling-update checklist, and Sigma resource IDs (`workbookId` / `dataModelId`) it touches.

## Parallel-Safe Worktree Layout

Never switch the primary checkout off `main`/`master` and never run git operations that mutate another skill's worktree. Every worktree for a factory run lives under `.worktrees/`:

- **Integration worktree:** `.worktrees/factory-<slug>` on branch `factory/<slug>`, branched from `origin/<default>`. All baseline pulls, merges, serialized live publishes, `/sg-review` checks, in-scope fixes, and PR pushes happen here.
- **Per-ticket implementer worktrees:** `.worktrees/implement-ticket-<N>-<slug>` (or `.worktrees/implement-ticket-<N>`) on branch `agent/<N>-<slug>`, branched from `factory/<slug>`.
- **Run-scoped ownership:** Track the exact set of `.worktrees/implement-ticket-*` paths and `agent/<N>-<slug>` branches spawned by THIS factory run. Cleanup removes only those entries — never `.worktrees/factory-<slug>` and never sibling worktrees (`.worktrees/implement-*`, `.worktrees/research/*`, `.worktrees/prototype/*`, `.worktrees/review/*`, or other `.worktrees/factory-*`).

## Live-Publish Concurrency Model

Sigma's workbook (`PUT /v2/workbooks/{id}/contents`) and data-model (`PUT /v2/dataModels/{id}/spec`) APIs replace the full representation. Two concurrent pushes to the same ID clobber each other. Prevent race conditions with three rules:

1. **Fresh baseline onto `.worktrees/factory-<slug>` before fan-out:** Authenticate via `/sg-api` (`SIGMA_BASE_URL`, `SIGMA_API_TOKEN`) and pull the latest live state into `.worktrees/factory-<slug>` (`factory/<slug>`) before spawning any implementer subagent:
   - Workbooks (`/sg-workbooks`): `wb-rep.rb pull <workbook-id> workbooks/<slug>`
   - Data models (`/sg-data-models`): `GET /v2/dataModels/{id}/spec` saved to `data-models/<slug>/spec.json`
   Commit any baseline drift to `factory/<slug>` inside `.worktrees/factory-<slug>` so every ticket worktree starts from the same synchronized state.
2. **Parallel implementers never mutate live Sigma:** Implementer subagents work concurrently in isolated worktrees (`.worktrees/implement-ticket-<N>-<slug>` or `.worktrees/implement-ticket-<N>`, on branch `agent/<N>-<slug>`, branched from `factory/<slug>`) on disjoint files (`workbooks/<slug>/...`, `data-models/<slug>/spec.json`, `scripts/`). Inside a worktree, implementers run **offline validation + live `dryRun` checks only** (`validate-spec.sh`, `wb-rep.rb lint`, `wb-rep.rb verify`) — never `wb-rep.rb push` or `PUT` against a shared live workbook or data model.
3. **Serialize live publishes per workbook ID / data-model ID:** Only the **merger subagent** operating in `.worktrees/factory-<slug>` (one active publish per target ID at a time) pushes to live Sigma after merging into `factory/<slug>` and checking every ticket's `### Blast Radius` sibling-update checklist. **Never allow two concurrent subagents to `wb-rep.rb push` to the same workbook ID or `PUT /v2/dataModels/{id}/spec` to the same data-model ID simultaneously.** If two frontier tickets target the same single-file `data-models/<slug>/spec.json`, merge and publish them one at a time so server-assigned IDs stay intact.

## Steps

### 1. Read the task graph and map Sigma targets

Read the spec (when provided) and all target tickets to build the dependency task graph, identify the initial **frontier** of unblocked tickets, and record every ticket's:

- Affected `workbookId` / `dataModelId`
- Repo paths (`workbooks/<slug>/...`, `data-models/<slug>/spec.json`, `scripts/`)
- `### Blast Radius` sibling-update checklist

### 2. (Optional) Run an exploration subagent

If the tickets require upfront discovery (warehouse paths, column names, existing element IDs, codebase conventions, or external docs), run one **exploration subagent** that saves markdown notes outside the repo where all subsequent subagents can read them by path pointer.

### 3. Create the integration worktree and sync the Sigma baseline

Fetch `origin` and determine `<default>` (`main` or `master`). Without switching the primary checkout off `main`/`master`, create the linked integration worktree from `origin/<default>`:

```bash
git fetch origin
git worktree add -b factory/<slug> .worktrees/factory-<slug> origin/<default>
```

Authenticate via `/sg-api` to obtain `SIGMA_BASE_URL` and `SIGMA_API_TOKEN`, then inside `.worktrees/factory-<slug>` pull the latest live state onto `factory/<slug>` for every existing target resource so all ticket worktrees start from a fresh baseline:

- **Workbooks:** `wb-rep.rb pull <workbook-id> workbooks/<slug>`
- **Data models:** `GET /v2/dataModels/{id}/spec` → `data-models/<slug>/spec.json`

Commit the synced baseline on `factory/<slug>` inside `.worktrees/factory-<slug>` if it changed.

If the issue tracker closes work through PRs, or the user asks for one, delegate opening a **draft PR** for `factory/<slug>` → `<default>` to `/sg-pr` right after the first ticket merges in Step 5 (a branch with no commits ahead of `<default>` cannot open one), marked as closing the spec (if applicable) and every built ticket (`Closes #<n>`).

### 4. Fan out frontier tickets to parallel implementer subagents

For each ready ticket `<N>` on the frontier, create a linked worktree at `.worktrees/implement-ticket-<N>-<slug>` (or `.worktrees/implement-ticket-<N>`) on branch `agent/<N>-<slug>` branched from `factory/<slug>`, and record the exact worktree path and branch name in this run's manifest for Step 8 cleanup. Spawn a fresh background **implementer subagent** inside that worktree with sparse context pointers (ticket #, spec pointer, `### Blast Radius` checklist, exploration notes, target paths/IDs).

Each implementer subagent:

- Confirms its worktree is based on the latest `factory/<slug>` tip before starting, and resets onto it if not.
- Calls the Skill tool with `/sg-tdd` (which uses `/sg-api`, `/sg-workbooks`, and `/sg-data-models` as needed) to build the ticket against disjoint files (`workbooks/<slug>/...`, `data-models/<slug>/spec.json`, `scripts/`), updating any in-ticket items from its `### Blast Radius` sibling-update checklist.
- Runs **offline validation + live `dryRun` checks only** — no live mutation of shared Sigma assets:
  - Workbooks: `validate-spec.sh`, `wb-rep.rb lint`, `wb-rep.rb verify` (`dryRun: true`)
  - Data models: JSON schema/ID checks against the pulled `data-models/<slug>/spec.json` (preserving server-assigned IDs)
  - Scripts/code: unit and integration tests per `/sg-tdd`
- Merges the latest `factory/<slug>` tip into `agent/<N>-<slug>`, re-runs validation/tests, commits, and reports done with its changed files, blast-radius checklist status, and dry-run output.

### 5. Merge and serialize live publishes per resource ID

As each implementer subagent completes, hand its branch `agent/<N>-<slug>` to a **merger subagent** operating in `.worktrees/factory-<slug>`. Serialize merges and live publishes per `workbookId` / `dataModelId` (at most one active publish per ID at any time):

1. Merge `agent/<N>-<slug>` into `factory/<slug>` inside `.worktrees/factory-<slug>` and resolve any conflicts.
2. Verify and complete every item in the ticket's `### Blast Radius` sibling-update checklist across the integrated tree before publishing.
3. Re-run validation on the integrated tree: `validate-spec.sh` + `wb-rep.rb lint` (and any script/code tests).
4. Execute a **single serialized live publish + verification** for each Sigma resource ID touched by the ticket:
   - **Workbooks:** run `wb-rep.rb push workbooks/<slug>`, then `verify-workbook.sh <workbook-id>`. If the server assigned or normalized IDs/prefixes, pull read-back state and commit it on `factory/<slug>` so later frontier tickets inherit the canonical IDs.
   - **Data models:** run `PUT /v2/dataModels/{id}/spec`, then `GET /v2/dataModels/{id}/spec` read-back verification (confirming preserved IDs and expected elements/columns/metrics), and commit the read-back `data-models/<slug>/spec.json` on `factory/<slug>`.
5. Push `factory/<slug>` from `.worktrees/factory-<slug>`. After the first merged ticket, if a draft PR is not yet open, call the Skill tool with `/sg-pr` to create the draft PR for `factory/<slug>` → `<default>`.

### 6. Advance the frontier

Whenever a merged ticket unblocks downstream tickets in the task graph, immediately launch fresh implementer subagents in new `.worktrees/implement-ticket-<N>-<slug>` worktrees from the updated `factory/<slug>` tip. Repeat Steps 4–6 until every ticket in the run is merged and published.

### 7. Review, visually verify, and fix on `.worktrees/factory-<slug>`

Once all tickets are merged and published from `factory/<slug>`:

1. Call the Skill tool with `/sg-review` on `.worktrees/factory-<slug>` (`factory/<slug>`) pinned against `origin/<default>`, covering:
   - **Standards** (repo conventions and smell baseline)
   - **Spec** (requirements fidelity across the spec, all built tickets, and every `### Blast Radius` sibling-update checklist)
   - **Verification** of live Sigma artifacts:
     - Rendered page PNGs via `wb-rep.rb render workbooks/<slug>` (inspecting every affected page for `Invalid Query`, clipped text, empty visuals, or broken formulas)
     - Full-refresh browser screenshots for interactive UI, controls, actions, and published-view writeback / input tables
     - Data-model `GET /v2/dataModels/{id}/spec` read-back verification where data models changed
2. If `/sg-review` or verification raises any findings, fix all of them in **one fresh implementer subagent** inside `.worktrees/factory-<slug>` on `factory/<slug>`, then **re-push** (serialized per workbook/data-model ID) and **re-verify** (`validate-spec.sh`, `wb-rep.rb lint`, `verify-workbook.sh <id>`, `wb-rep.rb render`, browser check, or data-model `GET` read-back).

### 8. Publish the PR via `/sg-pr` and run scoped worktree cleanup

1. Call the Skill tool with `/sg-pr` to format the Sigma integration PR body **and** execute `gh pr create` / `gh pr edit` / `gh pr ready` for `factory/<slug>` → `<default>`. Do not run `gh pr create`, `gh pr edit`, or `gh pr ready` directly from `/sigma-build-factory`. Ensure `/sg-pr` includes:
   - All `Closes #<n>` references for the spec and built tickets
   - Sigma workbook and/or data-model URLs
   - Validation and verification logs (`validate-spec.sh`, `wb-rep.rb lint`, `verify-workbook.sh`, `GET` read-back)
   - Before/after screenshots (`wb-rep.rb render` PNGs and full-refresh browser captures)
   - `/sg-review` report summary/comment (or, if the tracker does not use PRs, resolve each ticket per the tracker workflow and report `factory/<slug>`)
2. **Scoped cleanup of THIS run's implementer worktrees only:**
   - Remove **only** the exact `.worktrees/implement-ticket-*` worktrees spawned by THIS factory run using `git worktree remove <path>` (without `--force`; report any dirty worktree instead of discarding uncommitted work).
   - After each worktree is removed, delete its temporary `agent/<N>-<slug>` branch **only if already merged** into `factory/<slug>` (`git branch -d agent/<N>-<slug>`; never `-D` an unmerged branch).
   - **Never** sweep all of `.worktrees/`. Leave `.worktrees/factory-<slug>` and `factory/<slug>` alive until `/sigma-merge-and-clean <pr-number>`, and never touch sibling `.worktrees/implement-*`, `.worktrees/research/*`, `.worktrees/prototype/*`, `.worktrees/review/*`, or other `.worktrees/factory-*` worktrees.

### 9. Closing loop: present, handle feedback, and hand off to `/sigma-merge-and-clean`

1. Present a concise **ticket summary table** (ticket #, title, target Sigma resource/URL, verification status) and the **PR link**, then **wait for user review**.
2. **If the user provides feedback:** invoke `/sigma-feedback` passing:
   `(note, tickets_built, branch: factory/<slug>, worktree: .worktrees/factory-<slug>, mode: factory)`
   where `tickets_built` lists each ticket number and the behavior it covers:
   - **In-scope fixes** run inside `.worktrees/factory-<slug>` on the existing `factory/<slug>` branch (never open a second branch and never touch the primary checkout), then loop back through serialized live publish + verification (`wb-rep.rb push` + `verify-workbook.sh <id>` or `PUT` + `GET` for data models) → `/sg-review` → `/sg-pr` (to update the PR), and return to waiting for user review.
   - **Out-of-scope feedback** is filed by `/sigma-feedback` via `/sg-create-ticket` as a separate ticket whose next command is `/sigma-plan`.
3. **Once the user accepts:** do **not** merge into `main`/`master` inside `/sigma-build-factory`. Output a fenced code block containing only the merge command:

```text
/sigma-merge-and-clean <pr-number>
```

## Hard Rules

- **Primary checkout stays untouched:** Never switch the primary checkout off `main`/`master`; build `factory/<slug>` in `.worktrees/factory-<slug>` from `origin/<default>` and per-ticket work in `.worktrees/implement-ticket-<N>-<slug>` (or `.worktrees/implement-ticket-<N>`) on `agent/<N>-<slug>`.
- **No concurrent live publishes to the same ID:** Never allow two subagents to run `wb-rep.rb push` against the same `workbookId` or `PUT /v2/dataModels/{id}/spec` against the same `dataModelId` at the same time.
- **Implementers stay dry-run:** Concurrent worktrees run offline validation and live `dryRun` checks (`validate-spec.sh`, `wb-rep.rb lint`, `wb-rep.rb verify`) only; live `push` / `PUT` happens serialized in `.worktrees/factory-<slug>` after merge onto `factory/<slug>` and `### Blast Radius` verification.
- **Scoped cleanup only:** Remove only the exact `.worktrees/implement-ticket-*` worktrees (and merged `agent/<N>-<slug>` branches) spawned by THIS run. Never sweep `.worktrees/`, leave `.worktrees/factory-<slug>` alive until `/sigma-merge-and-clean`, and never touch sibling `.worktrees/implement-*`, `.worktrees/research/*`, `.worktrees/prototype/*`, `.worktrees/review/*`, or other `.worktrees/factory-*` worktrees.
- **PR ownership belongs to `/sg-pr`:** Always delegate PR body formatting and `gh pr create` / `gh pr edit` / `gh pr ready` for `factory/<slug>` → `<default>` to `/sg-pr`.
- **Never merge to `main`/`master` here:** Merging and post-merge branch/worktree cleanup belong exclusively to `/sigma-merge-and-clean <pr-number>`.
- **Feedback goes through `/sigma-feedback`:** Pass `(note, tickets_built, branch: factory/<slug>, worktree: .worktrees/factory-<slug>, mode: factory)`; never silently fold out-of-scope requests into `factory/<slug>` or open a second branch for in-scope fixes.
