---
name: sigma-implement
description: "/sigma-implement: Implement a Sigma workbook or data model ticket from YAML/JSON code representations."
user-invocable: true
disable-model-invocation: true
---

# /sigma-implement

Source: Adapted from mattpocock/skills (MIT).

Implement a Sigma workbook or data model ticket by editing its YAML/JSON code representation in a Sigma work repo, validating and verifying against the Sigma REST API, reviewing the diff, and handing off cleanly for feedback or merge.

## Workflow

### 1. Fetch the ticket and prepare the branch

- Fetch the ticket (and its parent spec, if linked) from the issue tracker and state its number and title before starting. If the reference is ambiguous, ask.
- Do **not** commit directly on `main`.
  - When working on a single ticket standalone, create or switch to a dedicated ticket branch (e.g., `agent/<ticket-slug>`) or worktree under `.worktrees/`.
  - When returning from `/sigma-feedback` with an in-scope note, continue on the existing ticket branch — do not open a second branch.
  - When invoked by `/sigma-build-factory`, work in the worktree/branch the factory assigned.

### 2. Authenticate to Sigma

Call the Skill tool with `/sg-api` first to ensure `$SIGMA_BASE_URL` and `$SIGMA_API_TOKEN` are set before running any Sigma API, workbook, or data-model commands.

### 3. Build vertical slices with `/sg-tdd`

Call the Skill tool with `/sg-tdd` to implement the ticket in vertical slices at pre-agreed seams:

- **Workbooks (`workbooks/<slug>/`):** `/sg-tdd` invokes `/sg-workbooks` (`wb-rep.rb pull/lint/verify/push`, `validate-spec.sh`, `verify-workbook.sh`).
- **Data models (`data-models/<slug>/spec.json`):** `/sg-tdd` invokes `/sg-data-models` (`GET` / `POST` / `PUT` `/v2/dataModels/.../spec` + read-back).
- **Helper / oracle scripts:** optional helper or oracle scripts live in `scripts/`.

### 4. Validate and verify

Run checks continuously across the build lifecycle:

1. **Offline (regularly during edits):** run `validate-spec.sh` and `wb-rep.rb lint` on workbook changes (and validate JSON syntax/schema on `data-models/<slug>/spec.json`).
2. **Pre-publish (dry run):** run `wb-rep.rb verify` (`dryRun: true`) before publishing workbook changes.
3. **Post-publish (live verification before closing out):**
   - For workbooks: after `wb-rep.rb push`, run `verify-workbook.sh <workbook-id>`.
   - For data models: after `POST` / `PUT` `/v2/dataModels/.../spec`, run `GET /v2/dataModels/<id>/spec` read-back to confirm the persisted spec.

### 5. Commit and review

- Commit the spec changes (and any `scripts/` helpers) on the ticket branch.
- Call the Skill tool with `/sg-review` against the base branch/fixed point. `/sg-review` checks **Standards**, **Spec**, and **Verification** (including screenshots).
- Fix any findings, re-run the relevant validation/verification checks, and commit the fixes on top of the ticket branch.

### 6. Open or update the pull request

When opening or updating a pull request (skip per-ticket PRs if invoked by `/sigma-build-factory` with no per-ticket PR), push the ticket branch and call the Skill tool with `/sg-pr` to format the PR description.

### 7. Closing handoff

After `/sg-review` passes:

1. Present a concise summary and wait for user review:
   - Built ticket (number and title)
   - Live workbook and/or data-model URL
   - `/sg-review` verdict
   - PR link (if opened)
2. **If the user gives feedback:** call the Skill tool with `/sigma-feedback`, passing the user's note and the built ticket (number and covered behavior).
   - In-scope feedback returns to this branch via `/sigma-implement` (do not open a second branch).
   - Out-of-scope feedback is filed by `/sigma-feedback` as a separate ticket for `/sigma-plan`.
3. **Once the user accepts:** output a fenced code block containing only the merge command:

```
/sigma-merge <pr-number>
```

Do **not** merge inside `/sigma-implement`.
