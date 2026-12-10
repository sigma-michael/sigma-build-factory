---
name: sg-tdd
description: Test-driven development. Use /sg-tdd when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests.
user-invocable: false
---

# /sg-tdd

Source: Adapted from mattpocock/skills (MIT).

TDD is the red → green loop. This skill is the reference that makes that loop produce checks worth keeping: what a good test is, the Sigma verification ladder, where seams sit, the anti-patterns, and the rules of the loop. Every section applies on every cycle: consult them before and during the loop, not after.

Sigma work repos author YAML/JSON code representations rather than application code:

- Workbooks in `workbooks/<slug>/` via `/sg-workbooks`
- Data models in `data-models/<slug>/spec.json` via `/sg-data-models`
- Authenticated against Sigma via `/sg-api` (`SIGMA_BASE_URL`, `SIGMA_API_TOKEN`)
- Optional helper and oracle scripts in `scripts/`

When exploring the repo, read `GLOSSARY.md` (if it exists) so element names, metrics, and check descriptions match the project's domain language, and respect ADRs in the area you're touching.

## What a good test is

Tests verify observable behavior through public contracts, not internal spec formatting. Internal helper columns or layout placement can change entirely; tests shouldn't. A good check reads like a specification: "Regional Revenue table compiles cleanly and exports 4 regions totaling $125,000" tells you exactly what capability exists, and it survives refactors because it doesn't care about incidental YAML structure.

See [tests.md](tests.md) for concrete Sigma examples and [mocking.md](mocking.md) for boundary and fixture rules.

## The 3-tier Sigma verification ladder

Climb as high up this ladder as each vertical slice's acceptance criteria require:

- **Tier 1 — Offline spec checks:** Run `validate-spec.sh`, `wb-rep.rb lint`, and structural assertions against local spec files (`workbooks/<slug>/`, `data-models/<slug>/spec.json`)—confirming the element exists, its source points to the named data model or table, and every control, action, and filter reference is valid.
- **Tier 2 — Live dry-run & compile checks:** Run `wb-rep.rb verify` (`dryRun: true`) before pushing to catch schema and dependency errors with zero persistence. When publishing is allowed (standalone `/sigma-implement` or the serialized publish owner), run `wb-rep.rb push` followed by `verify-workbook.sh <workbook-id>` (per-element SQL compile check) for workbooks, or `GET /v2/dataModels/{id}/spec` read-back for data models.
- **Tier 3 — Data & behavioral oracles:** When acceptance depends on returned rows, non-empty results, grain/cardinality, or aggregate values, run `POST /v2/workbooks/{workbookId}/export` + `GET /v2/query/{queryId}/download` (see `/sg-workbooks` `reference/workflows/runtime-verification.md`) or a small oracle script in `scripts/` that checks exported values against independent expected results.

Pick the tier that actually proves the slice. A passing Tier 1 lint does not prove formulas compile; a passing Tier 2 push does not prove a join returns the expected row count or totals.

## Seams: where tests go

A **seam** is the public boundary you verify at: the interface where you observe behavior without reaching into private details. Checks live at seams, never against incidental internals.

**Test only at pre-agreed seams.** Before writing any check or oracle script, write down the seams under test and confirm them with the user. No test is written at an unconfirmed seam. Agreeing the seams up front focuses verification on critical paths, semantic contracts, and complex formulas instead of every edge case.

Ask: "What's the public interface, and which seams should we verify?" Give each proposed seam a one-line note on what it catches and what it misses.

When the shape of that interface is itself in question (what belongs in the data model as a **deep module** vs. in the workbook as its **caller**, where a seam belongs, or what metrics and columns the model should expose), call the Skill tool with `/sg-codebase-design` for the vocabulary. It is the shared source of module, interface, depth, seam, adapter, leverage, and locality terms, and it is a reference to consult, not a session to run.

## Anti-patterns

- **Implementation-coupled:** asserts on incidental spec details (exact YAML serialization, layout whitespace, auto-generated IDs) or mocks Sigma HTTP responses instead of exercising the real API. The tell: the check breaks when you reorganize without changing behavior, or stays green while Sigma rejects a formula at compile time.
- **Tautological:** asserts that a YAML/JSON file equals the exact string you just wrote, or computes the expected value from the same unverified workbook output, so it passes by construction and can never disagree with the spec. Expected values must come from an independent source of truth: pre-build warehouse evidence, a worked example, or the ticket spec.
- **Horizontal slicing:** authoring an entire multi-page workbook or full data model up front and only validating at the end, or writing bulk checks before verifying one working slice. Work in **vertical slices** instead: one failing check → one minimal spec change → verify green → repeat, each slice a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** Write or run the failing check first, confirm it fails for the expected reason, then make only the minimal spec edit needed to pass it. Don't anticipate future slices or add speculative elements.
- **One slice at a time.** One seam, one check, one minimal implementation per cycle.
- **Visual screenshot verification and refactoring belong in `/sg-review`.** Keep visual rendering review (`wb-rep.rb render`) and structural cleanup out of the red → green implementation cycle; defer them to `/sg-review`.
