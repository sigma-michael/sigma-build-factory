---
name: sg-diagnosing-bugs
description: Diagnosis loop for hard bugs and performance regressions. Use when the user says "/sg-diagnosing-bugs", "diagnose"/"debug this", or reports something broken/throwing/failing/slow.
---

# /sg-diagnosing-bugs

Source: Adapted from mattpocock/skills (MIT).

A discipline for hard bugs. Skip phases only when explicitly justified.

When exploring the codebase, read `GLOSSARY.md` (if it exists) to get a clear mental model of the relevant modules, and check ADRs in the area you're touching.

## Redact

This skill has you show commands, outputs and captured artifacts. **Redact every secret first**: write `<REDACTED>` in its place (including `SIGMA_API_TOKEN`, OAuth client secrets, and `Authorization: Bearer ...` headers). Build loops against env vars, so the credential stays in the environment rather than in what you show. Captured artifacts carry auth headers: quote only the lines that carry the signal.

If the redacted output is not enough to diagnose the bug, say so and ask the user.

## Phase 1: Build a feedback loop

**This is the skill.** Everything else is mechanical. If you have a **tight** pass/fail signal for the bug (one that goes red on _this_ bug), you will find the cause; bisection, hypothesis-testing, and instrumentation all just consume it. If you don't have one, no amount of staring at specs or code will save you.

Spend disproportionate effort here. **Be aggressive. Be creative. Refuse to give up.**

### Ways to construct one, in roughly this order (CLI/API first)

Default to Sigma CLI and API seams rather than assuming a local Node dev server or Jest unit test:

1. **Pull + static spec validation:** Run `wb-rep.rb pull` to fetch the live representation, then `validate-spec.sh` and `wb-rep.rb lint` to reproduce schema, binding, formula-syntax, or structural errors locally.
2. **Dry-run API verification:** Run `wb-rep.rb verify` (`dryRun: true`) to trigger server-side workbook/data-model validation and API rejection errors without mutating the live artifact.
3. **Live element SQL check:** Run `verify-workbook.sh <workbook-id>` to catch element SQL errors, broken source/column references, and warehouse query failures.
4. **Direct Sigma REST API `curl` via `/sg-api`:** Call `GET .../spec` to inspect exact definitions and API error payloads, or `POST .../export` + download to assert on computed rows, values, or export failures (keep credentials in env vars and redact tokens/headers).
5. **Visual render check:** Run `wb-rep.rb render` to capture PNGs and inspect layout, formatting, chart, or visual regressions directly.
6. **Replay a captured payload / spec:** Save a failing spec JSON, API request/response, or export artifact to disk and replay it through the CLI/API seam in isolation.
7. **Differential / bisection loop:** Compare two workbook versions, data models, or configs against the same CLI/API check, or automate `git bisect run` across spec commits.
8. **Property / stress loop:** If the bug is intermittent ("sometimes wrong data", sporadic 5xx/timeouts), loop the API/export/verify trigger across repeated runs or varied inputs to surface the failure mode.
9. **HITL browser reproduction (browser-only UI / control / writeback bugs):** Last resort when the bug only happens in the Sigma web UI (interactive controls, actions, input-table writeback, or browser-only rendering). Drive the human against the **published workbook URL** with a **full refresh of the latest published version** via `scripts/hitl-loop.template.sh` rather than assuming headless Playwright against `localhost`. Captured observations feed back to you.

Build the right feedback loop, and the bug is 90% fixed.

### Tighten the loop

Treat the loop as a product. Once you have _a_ loop, **tighten** it:

- Can I make it faster? (Prefer `validate-spec.sh` / `wb-rep.rb lint` / `wb-rep.rb verify` with `dryRun: true` over full publish-and-reload cycles; target one workbook element or export instead of the whole workbook.)
- Can I make the signal sharper? (Assert on the specific error code, element SQL message, spec path, or exported value—not "command returned non-zero".)
- Can I make it more deterministic? (Pin filters/controls, target a fixed snapshot or scratch workbook, avoid shared mutable state.)

A 30-second flaky loop is barely better than no loop; a 2-second deterministic one is tight, a debugging superpower.

### Non-deterministic bugs

The goal is not a clean repro but a **higher reproduction rate**. Loop the trigger 100×, parallelise, vary control/filter inputs, or stress the failing query/endpoint. A 50%-flake bug is debuggable; 1% is not, so keep raising the rate until it's debuggable.

### When you genuinely cannot build a loop

Stop and say so explicitly. List what you tried. Ask the user for: (a) access to the Sigma org/workbook/data model or warehouse environment that reproduces it, (b) a redacted captured artifact (redacted `GET .../spec` response, HAR file, error payload, screenshot/recording with timestamps), or (c) permission to clone into a scratch workbook for safe probing. Do **not** proceed to hypothesise without a loop.

### Completion criterion: a tight loop that goes red

Phase 1 is done when the loop is **tight** and **red-capable**: you can name **one command** (a Sigma CLI/verify invocation, a `scripts/` check, or a `/sg-api` `curl`) that you have **already run at least once** (show the invocation and its output, redacted), and that is:

- [ ] **Red-capable**: it drives the actual bug path (spec, formula, element SQL, API call, or rendered output) and asserts the **user's exact symptom**, so it can go red on this bug and green once fixed. Not "runs without erroring"; it must be able to _catch this specific bug_.
- [ ] **Deterministic**: same verdict every run (flaky bugs: a pinned, high reproduction rate, per above).
- [ ] **Fast**: seconds, not minutes.
- [ ] **Agent-runnable**: you can run it unattended via CLI/API; a human in the loop only via `scripts/hitl-loop.template.sh` against the published workbook URL when the bug is browser-only.

If you catch yourself reading specs or code to build a theory before this command exists, **stop: jumping straight to a hypothesis is the exact failure this skill prevents.** No red-capable command, no Phase 2.

## Phase 2: Reproduce + minimise

Run the loop. Watch it go red as the bug appears.

Confirm:

- [ ] The loop produces the failure mode the **user** described, not a different failure that happens to be nearby. Wrong bug = wrong fix.
- [ ] The failure is reproducible across multiple runs (or, for non-deterministic bugs, reproducible at a high enough rate to debug against).
- [ ] You have captured the exact symptom (API error payload, element SQL error, wrong exported value, rendered PNG defect, or slow query timing) so later phases can verify the fix actually addresses it.

### Minimise

Once it's red, shrink the repro to the **smallest scenario that still goes red**. Cut inputs, pages, elements, formulas, controls, sources, and steps **one at a time**, re-running the loop after each cut, and keep only what's load-bearing for the failure.

Sigma-specific minimisation moves:

- **Isolate the single failing piece:** Copy into a **cloned/scratch workbook** or a **minimal `dryRun: true` spec** and strip unrelated pages, elements, sources, formulas, and controls until only the failing element, formula, or control remains.
- **Bisect spec commits with `git`:** If the bug appeared after recent changes, run `git bisect` across spec commits using your Phase 1 command (`validate-spec.sh`, `wb-rep.rb lint`, `wb-rep.rb verify`, or `verify-workbook.sh`) to isolate the exact spec diff that broke it.

Why bother: a minimal repro shrinks the hypothesis space in Phase 3 (fewer moving parts left to suspect) and becomes the clean regression check in Phase 5.

Done when **every remaining element is load-bearing**: removing any one of them makes the loop go green.

Do not proceed until you have reproduced **and** minimised.

## Phase 3: Hypothesise

Generate **3–5 ranked hypotheses** before testing any of them. Single-hypothesis generation anchors on the first plausible idea.

Each hypothesis must be **falsifiable**: state the prediction it makes.

> Format: "If <X> is the cause, then <changing Y> will make the bug disappear / <changing Z> will make it worse."

If you cannot state the prediction, the hypothesis is a vibe: discard or sharpen it.

**Show the ranked list to the user before testing.** They often have domain knowledge that re-ranks instantly ("we just changed that data model column"), or know hypotheses they've already ruled out. Cheap checkpoint, big time saver. Don't block on it; proceed with your ranking if the user is AFK.

## Phase 4: Instrument

Each probe must map to a specific prediction from Phase 3. **Change one variable at a time.**

Tool preference:

1. **Direct inspection / minimal diff** (`GET .../spec`, `wb-rep.rb pull` diff, `verify-workbook.sh` SQL output, or a single isolated formula/control tweak in a scratch workbook or `dryRun: true` spec).
2. **Targeted logs or debug probes** at the boundaries that distinguish hypotheses.
3. Never "dump everything and grep".

**Tag every temporary debug log, probe, or scratch element** with a unique prefix, e.g. `[DEBUG-a4f2]`. Cleanup at the end becomes a single grep. Untagged debug artifacts survive; tagged ones die.

**Perf branch.** For performance regressions, guesswork is usually wrong. Instead: establish a baseline measurement (timed API/export call, element query duration, warehouse query plan), then bisect. Measure first, fix second.

## Phase 5: Fix + regression test

Write the regression check **before the fix**, but only if there is a **correct seam** for it.

A **Sigma regression check** is one of:

- A committed **structural spec assertion** (asserting required spec fields, control targets, bindings, or formula invariants),
- A **`validate-spec.sh`** or **`wb-rep.rb lint`** check,
- A **`verify-workbook.sh`** check (catching element SQL or runtime query errors), or
- A **data-oracle script in `scripts/`** (e.g., querying or exporting via `/sg-api` and asserting expected rows, aggregates, or error-free status).

A correct seam is one where the check exercises the **real bug pattern** as it occurs in the workbook, data model, or API call. If the only available seam is too shallow (for example, a static lint check for a runtime warehouse SQL error or a browser-only writeback interaction), a regression check there gives false confidence.

**If no automated/correct seam exists, that itself is the finding.** Record it explicitly (e.g., browser-only UI/control/writeback behaviour requiring manual/HITL verification). Do not pretend a shallow check locks the bug down. Flag this for the next phase.

If a correct seam exists:

1. Turn the minimised repro into a failing regression check at that seam.
2. Watch it fail. If you forced the red by mutating a spec or fixture, `diff` against a pristine copy to prove the mutation landed before you trust it.
3. Apply the fix.
4. Watch the regression check pass.
5. Re-run the Phase 1 feedback loop against the original (un-minimised) workbook, data model, or API endpoint.

## Phase 6: Cleanup

Required before declaring done:

- [ ] Original repro no longer reproduces (re-run the Phase 1 loop)
- [ ] Regression check passes (or absence of an automated seam is recorded)
- [ ] All `[DEBUG-...]` instrumentation removed (`grep` the prefix)
- [ ] Throwaway scratch workbooks, minimal specs, and prototype scripts deleted (or moved to a clearly-marked debug location)
- [ ] The hypothesis that turned out correct is stated in the commit / PR message, so the next debugger learns
