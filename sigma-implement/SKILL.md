---
name: sigma-implement
description: "/sigma-implement: Implement a Sigma workbook or data model ticket from YAML/JSON code representations."
user-invocable: true
disable-model-invocation: true
---

# /sigma-implement

Source: Adapted from mattpocock/skills (MIT).

Implement a Sigma workbook or data model ticket by editing its YAML/JSON code representation in a Sigma work repo, validating and verifying against the Sigma REST API, reviewing the diff, and handing off cleanly for feedback, factory integration, or merge.

## Modes

- **`mode: standalone` (default):** Implement a single ticket in its own isolated `.worktrees/implement-ticket-<N>` (or `.worktrees/implement-ticket-<N>-<slug>`) worktree on branch `agent/<N>-<slug>`, run live verification and `/sg-review`, open/update the GitHub PR via `/sg-pr`, handle feedback via `/sigma-feedback`, and fence `/sigma-merge-and-clean <pr-number>` once accepted.
- **`mode: factory` (handoff from `/sigma-build-factory` or `/sigma-feedback`):** Invoked with an explicit `branch`, `worktree` (e.g., `.worktrees/factory-<slug>` or `.worktrees/implement-ticket-<N>-<slug>`), and `mode: factory`. Work directly inside that handed worktree and branch, do **not** create a second branch, do **not** open a standalone PR, do **not** fence `/sigma-merge-and-clean`, honor `/sigma-build-factory`'s serialized live-publish rule when dry-run-only is specified, and return control cleanly to `/sigma-build-factory`'s review/verification loop.

## Workflow

### 1. Fetch the ticket and prepare the worktree and branch

- Fetch the ticket (and its parent spec, if linked) from the issue tracker and state its number and title before starting. If the reference is ambiguous, ask.
- Check the ticket for a `### Blast Radius` section or sibling-update checklist and record every listed site before making edits.
- **NEVER commit directly to `main`/`master` and NEVER disturb the primary checkout or sibling `.worktrees/` sessions.**
  - **`mode: standalone`:**
    - Fetch `origin` and create or reuse the worktree at `.worktrees/implement-ticket-<N>` (or `.worktrees/implement-ticket-<N>-<slug>`) on branch `agent/<N>-<slug>`, branched from `origin/<default>`.
    - When returning from `/sigma-feedback` with `mode: standalone` and an in-scope note, reuse the existing `.worktrees/implement-ticket-<N>` (or `.worktrees/implement-ticket-<N>-<slug>`) worktree and `agent/<N>-<slug>` branch — do **not** open a second branch.
  - **`mode: factory`:**
    - Work directly inside the handed `worktree` (e.g., `.worktrees/factory-<slug>` or `.worktrees/implement-ticket-<N>-<slug>`) and `branch`.
    - Do **not** create a second branch and do **not** modify any other worktree or the primary checkout.

### 2. Authenticate to Sigma

Call the Skill tool with `/sg-api` first to ensure `$SIGMA_BASE_URL` and `$SIGMA_API_TOKEN` are set before running any Sigma API, workbook, or data-model commands.

### 3. Build vertical slices with `/sg-tdd`

Call the Skill tool with `/sg-tdd` to implement the ticket in vertical slices at pre-agreed seams inside the active worktree:

- **Workbooks (`workbooks/<slug>/`):** `/sg-tdd` invokes `/sg-workbooks` (`wb-rep.rb pull/lint/verify/push`, `validate-spec.sh`, `verify-workbook.sh`).
- **Data models (`data-models/<slug>/spec.json`):** `/sg-tdd` invokes `/sg-data-models` (`GET` / `POST` / `PUT` `/v2/dataModels/.../spec` + read-back).
- **Helper / oracle scripts:** optional helper or oracle scripts live in `scripts/`.
- **Blast Radius compliance:** When the ticket contains a `### Blast Radius` section or sibling-update checklist, ensure `/sg-tdd` updates and verifies **every** listed site (e.g., all repeated `insert-rows` triggers/elements), not just one site.
- **Factory dry-run-only compliance:** When invoked in `mode: factory` with dry-run-only specified, honor `/sigma-build-factory`'s serialized live-publish rule — run offline validation and live dry-runs only, and do **not** run `wb-rep.rb push` or `PUT /v2/dataModels/.../spec` against shared live Sigma resources.

### 4. Validate and verify

Run checks continuously across the build lifecycle, confirming every site listed in `### Blast Radius` (when present) is updated and verified:

1. **Offline (regularly during edits):** run `validate-spec.sh` and `wb-rep.rb lint` on workbook changes (and validate JSON syntax/schema on `data-models/<slug>/spec.json`).
2. **Pre-publish (dry run):** run `wb-rep.rb verify` (`dryRun: true`) before publishing workbook changes.
3. **Post-publish (live verification before closing out):**
   - **In `mode: factory` when dry-run-only is specified:** skip live publish (`wb-rep.rb push` / `PUT /v2/dataModels/.../spec`) so `/sigma-build-factory` can serialize live publishes per workbook ID / data-model ID.
   - **Otherwise:**
     - For workbooks: after `wb-rep.rb push`, run `verify-workbook.sh <workbook-id>`.
     - For data models: after `POST` / `PUT` `/v2/dataModels/.../spec`, run `GET /v2/dataModels/<id>/spec` read-back to confirm the persisted spec.

### 5. Commit and review

- Commit the spec changes (and any `scripts/` helpers) on the active worktree branch (never on `main`/`master`).
- **`mode: standalone`:**
  - Call the Skill tool with `/sg-review` against `origin/<default>` (or the base fixed point). `/sg-review` checks **Standards**, **Spec**, and **Verification** (including screenshots).
  - Fix any findings, re-run the relevant validation/verification checks, and commit the fixes on top of `agent/<N>-<slug>`.
- **`mode: factory`:**
  - Do not run a standalone merge/PR loop; proceed directly to Step 7 (`mode: factory`) and return control cleanly to `/sigma-build-factory`'s review/verification loop (serialized re-push, `/sg-review`, and integration PR update via `/sg-pr`).

### 6. Open or update the pull request (`mode: standalone` only)

- **`mode: factory`:** Skip — never open a standalone PR in `mode: factory`. `/sigma-build-factory` owns the integration PR.
- **`mode: standalone`:** Push `agent/<N>-<slug>` and call the Skill tool with `/sg-pr` to format the Sigma PR body **and** create or update the GitHub PR via `gh pr` (`gh pr create` / `gh pr edit`).

### 7. Closing handoff

#### In `mode: factory`

- Do **not** open a standalone PR and do **not** fence `/sigma-merge-and-clean`.
- Return control cleanly to `/sigma-build-factory`'s review/verification loop with the committed changes on the handed `branch`/`worktree`, Blast Radius site verification status, and validation/dry-run output.

#### In `mode: standalone`

After `/sg-review` passes and `/sg-pr` has created or updated the PR:

1. Present a concise summary and wait for user review:
   - Built ticket (number and title)
   - Live workbook and/or data-model URL
   - `/sg-review` verdict
   - PR link
2. **If the user gives feedback:** call the Skill tool with `/sigma-feedback`, passing `(note, tickets_built, branch, worktree, mode: standalone)` — where `tickets_built` names the built ticket number and covered behavior, `branch` is `agent/<N>-<slug>`, and `worktree` is `.worktrees/implement-ticket-<N>` (or `.worktrees/implement-ticket-<N>-<slug>`).
   - In-scope feedback returns to this worktree and branch via `/sigma-implement` (do not open a second branch; update the existing ticket PR via `/sg-pr`).
   - Out-of-scope feedback is filed by `/sigma-feedback` as a separate ticket for `/sigma-plan`.
3. **Once the user accepts:** output a fenced code block containing only the merge command:

```text
/sigma-merge-and-clean <pr-number>
```

Do **not** merge inside `/sigma-implement`.

## Hard Rules

- **Worktree isolation:** Standalone runs always use `.worktrees/implement-ticket-<N>` (or `.worktrees/implement-ticket-<N>-<slug>`) on branch `agent/<N>-<slug>` from `origin/<default>`. Never commit directly to `main`/`master` and never disturb the primary checkout or sibling `.worktrees/` sessions.
- **Factory handoff fidelity:** In `mode: factory`, work only inside the handed `worktree` and `branch`, honor dry-run-only serialized-publish constraints, never create a second branch, never open a standalone PR, never fence `/sigma-merge-and-clean`, and return control cleanly to `/sigma-build-factory`.
- **Complete Blast Radius coverage:** When a ticket specifies a `### Blast Radius` section or sibling-update checklist, update and verify every listed site — never stop after fixing only one site.
- **PR creation through `/sg-pr`:** Standalone runs push the branch and delegate PR body formatting plus `gh pr create` / `gh pr edit` to `/sg-pr`.
- **Never merge here:** Merging and post-merge cleanup belong exclusively to `/sigma-merge-and-clean <pr-number>`.
