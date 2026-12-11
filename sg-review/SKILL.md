---
name: sg-review
description: >
  /sg-review reviews the changes since a fixed point (commit, branch, tag,
  or merge-base) along three axes: Standards (do changed workbooks, data
  models, and scripts follow repo docs and the Sigma spec baseline?), Spec
  (does the diff match what the originating issue/spec asked for?), and
  Verification (do CLI checks, live compile/read-back, and visual
  screenshots pass read-only against Sigma?). Runs all three reviews in
  parallel sub-agents and reports them side by side. Use when the user
  wants to review a branch, a PR, work-in-progress changes, or asks to
  "review since X".
user-invocable: false
---

# /sg-review

Source: Adapted from mattpocock/skills (MIT).

Three-axis review of the changes since a fixed point the user supplies:

- **Standards**: do changed `workbooks/`, `data-models/`, and `scripts/` conform to this repo's documented standards (`CODING_STANDARDS.md`, `GLOSSARY.md`, ADRs) and the Sigma spec baseline?
- **Spec**: does the diff faithfully implement the originating issue / spec?
- **Verification**: do mechanical spec checks, live compile/read-back checks, and visual screenshot inspections pass against the pushed/published Sigma artifacts?

All three axes run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window. Never merge Verification into Standards or Spec. `/sg-review` never edits code and never mutates Sigma (`PUT`/`POST` are forbidden).

The issue tracker should have been provided to you.

## Worktree Isolation under `.worktrees/review/<slug>`

`/sg-review` must never disturb the user's primary checkout or sibling worktrees:

- **Already-checked-out worktree from a build skill:** When reviewing a worktree handed over by `/sigma-implement` or `/sigma-build-factory` (e.g. `.worktrees/implement-ticket-<N>` or `.worktrees/factory-<slug>`), inspect that worktree directly read-only without modifying it.
- **Any other branch, commit, or GitHub PR:** When reviewing a ref that is **not** the current active checkout, fetch it first (e.g. `git fetch origin <ref>` or `gh pr checkout` ref fetch `git fetch origin pull/<N>/head`) and create a read-only detached worktree at **`.worktrees/review/<slug>`**:
  ```bash
  git worktree add --detach .worktrees/review/<slug> <ref>
  ```
  Run all diff commands, spec lookups, and sub-agent read-only checks against `.worktrees/review/<slug>` so the primary checkout and any parallel worktrees stay completely untouched.
- **Cleanup:** After all three review sub-agents return and the aggregated report is written, remove `.worktrees/review/<slug>` cleanly:
  ```bash
  git worktree remove .worktrees/review/<slug>
  ```
  Keep `.worktrees/review/<slug>` open **only** if the user explicitly asks to keep it for interactive follow-up, and remove it as soon as they say `done`. Never remove or touch sibling worktrees (such as `.worktrees/implement-ticket-*` or `.worktrees/factory-*`).

## Process

### 1. Pin the fixed point and review worktree

Resolve the target checkout per **Worktree Isolation under `.worktrees/review/<slug>`** above (use the handed-over build worktree read-only, or create `.worktrees/review/<slug>` for a non-active branch, commit, or PR).

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

Run the git commands inside the review target path: the diff is `git diff --merge-base <fixed-point>` plus the untracked files (`git ls-files --others --exclude-standard`). List the commits with `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside three parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, etc.), fetched from GitHub (via `gh issue view` or `/sg-create-ticket` read).
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how workbooks, data models, and scripts should be written. When `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, or ADRs (e.g., under `docs/adr/`, `adr/`, or `docs/`) exist, they must be on the list.

On top of whatever the repo documents, the Standards axis always carries the **Sigma spec baseline** below: a fixed set of Sigma artifact smells that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard, glossary term, or ADR always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each baseline item is a labelled heuristic ("possible Spec Bloat"), never a hard violation. Skip anything `validate-spec.sh` or `wb-rep.rb lint` already checks mechanically.

Each smell reads *what it is* → *how to fix*; match it against changed `workbooks/`, `data-models/`, and `scripts/` in the diff:

- **Duplicated Formulas / Metrics**: identical or near-identical calculated columns, KPIs, or business metrics repeated across workbooks (or workbook elements) instead of defined once in a shared data model. → promote the shared metric or column into the data model and bind workbooks to it.
- **Orphan / Unreferenced Controls or Elements**: controls, helper tables, hidden queries, or elements that nothing consumes, filters, or displays in layout/formulas/actions. → wire them to their intended targets or delete them.
- **Layout Collisions / Overflows**: overlapping placements, cramped spans, mismatched row heights, or container overflow risks that won't trip structural schema validation. → adjust grid spans, container sizing, or page splits so elements breathe cleanly.
- **Hardcoded IDs / Missing Source Bindings**: raw environment-specific IDs, literal workbook/connection/folder UUIDs baked into specs or scripts, or elements left with dangling/unparametrized source bindings. → bind through canonical data-model/source references or repo-standard configuration.
- **Glossary Naming Drift**: page titles, element names, metric labels, or column/control names that diverge from canonical terms in `GLOSSARY.md`. → rename to match `GLOSSARY.md`, or update the glossary if the term intentionally changed.
- **Noisy / Bloated Specs**: redundant defaults, unused styling/formatting overrides, dead branches, copy-pasted boilerplate, or oversized monolithic pages/scripts that obscure intent. → prune redundant fields and decompose into clean, minimal specs.

### 4. Gather verification targets

Before spawning sub-agents, collect the changed paths under `workbooks/` and `data-models/`, plus any workbook IDs, published workbook URLs, and data model IDs referenced in the diff, repo metadata, or originating issue/spec so the Verification sub-agent can run read-only checks without guessing.

### 5. Spawn all three sub-agents in parallel

Issue all three sub-agent calls together, in the foreground, and aggregate the reports they return.

**Standards sub-agent (Sub-agent 1) prompt** should include:

- Both diff commands and the commit list.
- The list of standards-source files you found in step 3 (`CODING_STANDARDS.md`, `GLOSSARY.md`, ADRs, etc.), **plus the Sigma spec baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The brief: "Review changed `workbooks/`, `data-models/`, and `scripts/`. Report, per file/hunk where relevant, (a) every place the diff violates a documented standard (`CODING_STANDARDS.md`, `GLOSSARY.md`, ADRs): cite the file and rule; and (b) any Sigma spec baseline smell you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, while baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything `validate-spec.sh` or `wb-rep.rb lint` already checks mechanically. Under 400 words."

**Spec sub-agent (Sub-agent 2) prompt** should include:

- Both diff commands and the commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong; (d) when the ticket includes a `### Blast Radius` / sibling-update checklist, verify the diff covers every listed site (e.g., repeated `insert-rows` triggers) and flag any missed sibling site as partial implementation. Quote the spec line for each finding. Under 400 words."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

**Verification sub-agent (Sub-agent 3) prompt** should include:

- Both diff commands, the commit list, the spec/acceptance criteria (if available), and the verification targets gathered in step 4 (changed workbook/data-model paths, workbook IDs, published workbook URLs, data model IDs).
- The brief:
  "Run read-only verification against local specs and live Sigma — **never** run `PUT`/`POST` or mutate Sigma or edit repo files. Perform both checks below and report concrete pass/fail evidence, exact workbook URL(s), and every screenshot path with what you visually observed:
  1. **Mechanical & live compile**:
     - Run `validate-spec.sh` and `wb-rep.rb lint` on every changed workbook spec.
     - Run `verify-workbook.sh <workbook-id>` on each pushed/published workbook and confirm zero unknown-column or circular-column errors.
     - For changed data models, read back `GET /v2/dataModels/{id}/spec` (via `/sg-api`) and confirm the live spec matches the intended changes cleanly.
  2. **Visual screenshot verification (hybrid rule)**:
     - For static pages, charts, tables, and layout changes: run `ruby scripts/wb-rep.rb render [dir] [--page|--element]` (from `/sg-workbooks`) and inspect the rendered PNGs for empty charts, SQL/formula error banners, clipped labels, broken layout, or missing elements.
     - Whenever the ticket touches interactive UI, controls, filters, modals, actions, or writeback (or whenever server render cannot prove the interaction): open the published workbook URL in the browser, perform a **full refresh**, confirm you are viewing the **latest published version** (dismiss or choose the latest published version if prompted), exercise or view the named page/element, and take a screenshot to verify acceptance.
     - If acceptance names an element and no page, locate and screenshot that element in the published workbook before calling it unseen.
     - Never use a passing script log as a substitute for a missing visual check; if a visual check could not be completed, report it as an unverified failure/blocker.
  Under 500 words."

### 6. Aggregate

Present the three reports under `## Standards`, `## Spec`, and `## Verification` headings, verbatim or lightly cleaned. Under `## Verification`, ensure the workbook URL(s), mechanical/compile outcomes, and screenshot paths with visual observations are preserved.

Do **not** edit code, do **not** mutate Sigma, and do **not** merge or rerank findings across axes, because the three axes are deliberately separate (see _Why three axes_).

End with a one-line tally across all three axes: total findings per axis (`Standards`, `Spec`, `Verification`), and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

### 7. Clean up review worktree

If this review created `.worktrees/review/<slug>`, remove it cleanly (`git worktree remove .worktrees/review/<slug>`) once the report is written — unless the user explicitly asked to keep it open for interactive follow-up (in which case remove it when they say `done`). Never touch sibling worktrees.

## Why three axes

A change can pass two axes and still fail the third:

- A clean, spec-faithful workbook change that ships with a formula error banner, clipped chart labels, or broken interactive filter → **Standards pass, Spec pass, Verification fail.**
- A published workbook that compiles and renders cleanly while duplicating data-model metrics or drifting from `GLOSSARY.md` → **Verification pass, Spec pass, Standards fail.**
- Clean, rendered Sigma artifacts that miss an acceptance criterion or add unrequested scope → **Standards pass, Verification pass, Spec fail.**

Reporting all three axes separately stops any one axis from masking another.
