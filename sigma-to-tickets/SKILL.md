---
name: sigma-to-tickets
description: >
  /sigma-to-tickets: Break a plan, spec, or the current conversation into a set of Sigma tracer-bullet vertical-slice tickets, each declaring its blocking edges, and publish them through /sg-create-ticket.
user-invocable: true
---

# /sigma-to-tickets

Source: Adapted from mattpocock/skills (MIT).

Break a plan, spec, or conversation into a set of **tickets**: Sigma tracer-bullet vertical slices, each declaring the tickets that **block** it.

All GitHub issue reads and writes go through `/sg-create-ticket`. Do NOT run `gh issue` directly in this skill.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number, or a URL) as an argument, fetch it and read its full body and comments. To read a GitHub spec or existing tickets, invoke `/sg-create-ticket` with `caller: sigma-to-tickets` and `action: view` or `action: list-tickets`.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the repo (`data-models/<slug>/spec.json`, `workbooks/<slug>/`, validation scripts, and tests). Ticket titles and descriptions should use the project's domain glossary vocabulary and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow, independently verifiable path across the Sigma layers it touches — data-model spec (`data-models/<slug>/spec.json`), workbook element-rep spec (`workbooks/<slug>/`), validation/compile checks, and visible workbook result (one page, section, control flow, or metric slice): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own through validation/compile checks and the visible workbook outcome
- Each slice is sized so one `/sigma-implement` agent can finish it in a single fresh context window
- Any prefactoring (shared data-model columns, base metrics, or scaffolding) should be done first
- When multiple tickets touch the same workbook ID, explicitly note that workbook ID on each ticket so `/sigma-build-factory` can serialize live publishes cleanly

</vertical-slice-rules>

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 3.5. Blast Radius Review (parallel read-only sub-agents)

**Mandatory before Step 4.** Do not present candidate slices to the user until parallel read-only sub-agents have audited the full blast radius across the repo and ticket tracker.

**Why this is mandatory in Sigma:** Workbook actions (`insert-rows`, `update-rows`, `delete-rows`, `set-control-value`, `clear-control`, `open-overlay`/`close-overlay`) are repeated inline on individual buttons, modals, drawers, and table triggers rather than called through a single shared function. Formulas, input-table `tableElementId` references, control bindings, and data-model columns also fan out across many pages and elements. Updating one site while missing sibling sites leaves the app inconsistent and produces misleading single-place tickets.

Launch parallel read-only sub-agents **partitioned by affected resource** (never rely on grep-only shortcuts or title-only scans):

1. **One sub-agent per affected workbook (`workbooks/<slug>/`):** reads every workbook, page, element, and action file **in full** — no grep-only shortcuts.
2. **One sub-agent per affected data model + `scripts/` (`data-models/<slug>/spec.json` and referenced scripts):** reads the full JSON and scripts to trace column, metric, grain, and downstream workbook fan-out.
3. **One tracker sub-agent:** invokes `/sg-create-ticket` (`caller: sigma-to-tickets`, `action: list-tickets` — never running `gh` directly) and reads the full bodies of open and recently closed tickets (no title-only scan) to catch overlapping work, reopened regressions, or shared `Workbook ID` collisions.

Each sub-agent returns, **per candidate ticket**:

- **Affected inventory:** every matching file path, page name, element ID, host trigger/modal/drawer, action ID, `tableElementId`, control ID, duplicated formula, and data-model column.
- **Cross-ticket collisions:** overlap between two candidate tickets or between a candidate ticket and an existing open ticket on the same element, input table, control, or `Workbook ID`.
- **Required slice adjustment:** expand ticket scope with a sibling-update checklist so changes land everywhere needed, split/merge slices, add a `blocked-by` edge, or flag serialized live-publish ordering for `/sigma-build-factory`.

Integrate all sub-agent findings into the candidate tickets **before** moving to Step 4: update in-scope paths, blocking edges, slice boundaries, and per-ticket sibling-update checklists so the user sees the full blast radius and every repeated site during approval.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket (and any epic), show:

- **Title**: short descriptive name (`TICKET: <name>` in plain present-tense words naming the screen/page and visible result, or `EPIC: <name>` for a bundle)
- **Kind & Mode**: `ticket` (`hitl` or `afk`) or `epic`
- **Blocked by**: which other tickets (if any) must complete first
- **Scope**: in-scope `workbooks/<slug>/` and/or `data-models/<slug>/spec.json` paths, plus the shared workbook ID when multiple tickets touch the same workbook
- **Blast radius**: every affected page, element ID, and action ID, every repeated sibling site requiring update, plus any cross-ticket collisions or serialized live-publish notes
- **What it delivers**: the end-to-end Sigma behavior and visible workbook result this ticket makes work

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Are all repeated sibling sites and cross-ticket collisions accurately captured in each ticket's blast radius?
- Should any tickets be merged, split further, or adjust their `hitl`/`afk` mode?

Iterate until the user approves the breakdown.

### 5. Publish the tickets through `/sg-create-ticket`

After the user approves the breakdown, publish every epic and ticket by invoking `/sg-create-ticket` in dependency order (epics before their child tickets, blockers before dependents) so every parent and `blocked-by` reference uses real issue numbers.

- Do **NOT** run `gh issue` directly in this skill.
- Do **NOT** write local ticket files to `.scratch/` or use `ready-for-agent` labels.
- Do **NOT** close or modify any parent spec issue.

Work the **frontier**: any ticket whose blockers are all created. For a purely linear chain that means top to bottom.

For each item, pass `/sg-create-ticket` the handoff fields it expects:

- `caller`: `sigma-to-tickets`
- `action`: `create` (or `reopen` with the existing number and updated acceptance sentence when reopening a closed ticket)
- `kind`: `ticket` or `epic`
- `title`: `TICKET: <name>` or `EPIC: <name>`
- `parent`: parent `SPEC` issue number (or parent `EPIC` issue number for child tickets), when present; note that `/sg-create-ticket` requires a parent issue for `kind: ticket`
- `blocked-by`: list of already-created blocking ticket numbers (omit when there are no blockers)
- Labels / Mode: `type:epic` for epics; `type:ticket` plus `agent:hitl` or `agent:afk` matching the ticket body's `Mode` line (`hitl` or `afk`)
- `body`: structured markdown following `/sg-create-ticket` conventions, preserving top-level section order (`## Context`, `## Acceptance`, `## Out of scope`, `## Branch`, `## Mode`), clear acceptance criteria, exact `workbooks/` or `data-models/` paths in scope, and the `### Blast Radius` subsection inside `## Context`

<ticket-body-template>

## Context

Spec #<spec-number>

Topic: <the user's words>

In-scope paths:
- `data-models/<slug>/spec.json`
- `workbooks/<slug>/`

Workbook ID: `<workbook-id>` (include whenever multiple tickets touch the same workbook so `/sigma-build-factory` can serialize live publishes)

### Blast Radius

Affected sites:
- `<file-path>` — page `<page-name>`, element `<element-id>` (`<host trigger/modal/drawer>`), action `<action-id>` / `tableElementId` / control `<control-id>` / data-model column `<column>`

Sibling-update checklist:
- [ ] Update `<site 1>` (e.g. primary `insert-rows` trigger on `<page>`)
- [ ] Update `<site 2>` (e.g. sibling `insert-rows` trigger in `<modal/drawer>`)

Cross-ticket collisions & publish serialization:
- <overlapping candidate or existing open tickets on the same element, input table, control, or `Workbook ID`, plus any required `blocked-by` edge or serialized live-publish ordering for `/sigma-build-factory`; write `None` if verified clean>

What to build: the end-to-end Sigma behavior and visible workbook result this slice makes work, from the user's perspective, not a layer-by-layer implementation list.

## Acceptance

- A1. <verifiable acceptance criterion — copied from the spec when sourced from a spec, covering compile/validation checks and visible workbook behavior>
- A2. <criterion 2>

## Out of scope

- <what this slice intentionally leaves out>

## Branch

agent/{N}-<slug>

## Mode

hitl

</ticket-body-template>

For an **epic** (`kind: epic`, label `type:epic`, parent set to the `SPEC`), name the spec number, the bundled acceptance IDs not yet split into tickets, why it is still a bundle, in-scope `workbooks/` or `data-models/` paths, and out of scope — omit `Branch` and `Mode`.

Keep the body focused on scope, blast radius, and behavior: always declare the in-scope `workbooks/<slug>/` and `data-models/<slug>/spec.json` paths (and shared workbook ID when applicable) along with the `### Blast Radius` inventory and sibling-update checklist, while avoiding volatile line numbers or boilerplate code snippets that go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (schema, formula, metric shape, or state machine), inline only the decision-rich parts and note briefly that it came from a prototype.

### 6. Report created tickets and hand off

After publishing completes, print every created (or reused) ticket's issue number and title (plus any failures reported by `/sg-create-ticket`), then fence `/sigma-pick-tickets` as the next command. Do not invoke `/sigma-pick-tickets` or `/sigma-implement`.

```
/sigma-pick-tickets
```
