# Issue contract

`/sg-create-ticket` is the only skill that runs `gh issue create` or `gh issue edit`. `/sigma-to-spec` and `/sigma-to-tickets` compose a body and invoke that skill. `/sigma-unslop` does not.

Read this file before a create or an edit.

| Kind | Title | Label | Parent |
|---|---|---|---|
| SPEC | `SPEC: <name>` | `spec` | none |
| EPIC | `EPIC: <name>` | `type:epic` | the SPEC issue |
| TICKET | `TICKET: <name>` | `type:ticket` plus one mode label | an EPIC, or the SPEC |

## SPEC

**Convention.** Title `SPEC: <name>`. Label `spec` only. No parent, no Mode, no Branch. Body sections, in this order: what this feature is, what this feature is not, Acceptance (`A1`, `A2`, next integer), In-scope paths, Out of scope. Legacy `## Scripts in bounds` is still tolerated when reading older specs. No open questions.

**Reason.** Tickets copy the acceptance lines by id. The spec is the closed list they copy.

**Trap.** An open question in the spec becomes an acceptance line with no answer. Renumbering `A1` on a later edit orphans a ticket that already copied it. An update keeps every existing id.

## EPIC

**Convention.** Title `EPIC: <name>`. Label `type:epic` only. Parent is the SPEC, set on create. The body names the spec number, the acceptance ids that have no ticket yet, why it is still a bundle, and out of scope. No Mode and no Branch.

**Reason.** A bundle has no single check, so it cannot be a ticket. Child tickets use the epic as parent.

**Trap.** Filing the bundle as `TICKET:` sends `/sigma-implement` at work it flags. `/sigma-implement` flags `type:epic` and names `/sigma-to-tickets`. An epic with a mode label looks like a ticket.

## TICKET

**Convention.** Title `TICKET: <name>`. The name after `TICKET: ` says what a person can see or do. It names the screen and the result. Present tense. Plain words. It does not name a formula, a control id, a field read, or a test date. One short name, not a sentence with a semicolon. The acceptance line in the body stays a copy of the spec. The body shows `Topic: <the user's words>` next to the sections below. The title is not a copy of that line when the line is hard to say out loud. Bad name: Save reads the shown value. Good name: Block save when a required employee field looks empty. A title that names the mechanism hides the job. Label `type:ticket` plus `agent:hitl` or `agent:afk`. Parent is an EPIC or the SPEC. A handoff with no parent is not filed.

Body sections, in this order:

```markdown
## Context

Spec #<N>

Topic: <the user's words>

In-scope paths: <workbooks/<slug>/**, data-models/<slug>/**, optional scripts/**>
Workbook ID: <workbookId or n/a>

### Blast Radius

- **Affected pages / elements / action IDs:** <page names, element IDs, action IDs touched by this slice>
- **Sibling-update checklist:** <repeated actions such as `insert-rows`, duplicated formulas, or shared controls that must stay in sync>
- **Cross-ticket collisions / publish serialization:** <other open tickets touching the same workbook, data model, or shared element, and whether live publish must serialize>

## Acceptance

- A1. <same words as the spec>

## Out of scope

## Branch

agent/{N}-<slug>

## Mode

hitl
```

Context cites the spec number, `Topic: <the user's words>`, `In-scope paths:`, `Workbook ID:`, and the `### Blast Radius` subsection (below `In-scope paths:` and `Workbook ID:`). `### Blast Radius` lists affected pages/elements/action IDs, a sibling-update checklist (for repeated actions like `insert-rows`, duplicated formulas, or shared controls), and cross-ticket collision / publish-serialization notes. Top-level section order stays `## Context`, `## Acceptance`, `## Out of scope`, `## Branch`, `## Mode`. Acceptance is the spec line for that id. After create, this gateway writes Branch. It does not invent a spec number, an acceptance line, or the user's words. The handoff supplies `Topic: <the user's words>`, `In-scope paths:`, `Workbook ID:`, and `### Blast Radius`.

**Reason.** Context points at the spec and bounds the edit surface before work starts. `### Blast Radius` surfaces sibling actions, duplicated formulas, shared controls, and publish-serialization constraints so `/sigma-implement` does not patch one copy and miss siblings or collide with another ticket on the same workbook. Acceptance is the check. `Topic: <the user's words>` stores the words the user used. Branch is the checkout name. Mode tells `/sigma-implement` whether to wait.

**Trap.** A rewritten acceptance line lets the ticket pass a check the spec does not state. A missing `Topic: <the user's words>` line leaves the user's words off the ticket. `/sigma-pick-tickets` then has no Topic line to match. Omitting `### Blast Radius` hides sibling `insert-rows` actions, duplicated formulas, shared controls, or concurrent workbook publishes until after a broken merge. A ticket with no parent has no spec line to copy. A bug whose behavior is not on the spec belongs in `/sigma-to-spec` first. A title that keeps a word the acceptance line replaced sends the factory a stale branch and a stale artifact name.

## In-scope paths

**Convention.** The SPEC lists path globs under `## In-scope paths` (and each TICKET mirrors its slice's globs on `In-scope paths:` inside `## Context`). Valid globs target Sigma code-representation paths: `workbooks/<slug>/**`, `data-models/<slug>/**`, and optional `scripts/**`. When reading older issues, legacy `## Scripts in bounds` is still tolerated as an alias for `## In-scope paths`.

**Reason.** `/sigma-implement` is bounded to the declared in-scope paths — workbook definitions, data-model definitions, and any optional helper scripts for that slice — rather than unrestricted edits across the repo.

**Trap.** A glob outside the declared `workbooks/<slug>/**`, `data-models/<slug>/**`, or optional `scripts/**` roots widens the edit to unrelated assets or repo config. Restricting a Sigma code-representation repo to `scripts/` alone blocks editing workbook and data-model specs.

## Labels

**Convention.** Before create or edit, these labels exist: `spec`, `type:epic`, `type:ticket`, `agent:hitl`, `agent:afk`. Create a missing label. Descriptions: `spec` is "Feature spec", `type:epic` is "Bundle of tickets", `type:ticket` is "One slice with acceptance", `agent:hitl` is "Mode hitl", `agent:afk` is "Mode afk".

**Reason.** Create fails when the label is missing. `/sigma-implement` reads the mode label, not the prose alone.

**Trap.** A new label name, or skipping the check, fails the next issue in the batch. Labels created before the user says yes appear on a spec that was never filed.

## Mode

**Convention.** The Mode line is `hitl` or `afk`. `hitl` pairs with `agent:hitl`. `afk` pairs with `agent:afk`. One of those two labels is on the ticket. The other is absent. SPEC and EPIC have no mode label.

**Reason.** The label is what the builder selects on. The line is what a person reads.

**Trap.** Mode `afk` with label `agent:hitl` waits for a person the body did not require. Both mode labels on one issue match neither line.

## Branch

**Convention.** After create, Branch is `agent/<N>-<slug>`. `N` is the new issue number. The slug is the name after the prefix, lowercase, with spaces turned into hyphens. Characters other than letters, numbers, and hyphens are dropped. `{N}` is replaced, or the Branch section is added, with `gh issue edit`.

**Reason.** `N` is unknown before create. `/sigma-implement` checks out that line.

**Trap.** Leaving `{N}` in the body, or omitting Branch, makes the builder guess the branch.

## Parent and blockers

**Convention.** Set parent with `--parent` on create. Do not change parent on edit. A blocker is a ticket number, set with `--blocked-by` on create, and only after that ticket exists. Omit `--parent` when the handoff has no parent. Omit `--blocked-by` when there is no blocker. The epic relationship is parent. The blocker relationship is ticket to ticket.

**Reason.** The confirm named the parent and the blockers. The numbers have to exist first.

**Trap.** A blocker that exists only in the chat is lost. A dependent filed before its blocker has no number to store. Editing parent later orphans the confirm.

## Idempotency

**Convention.** Identity is the exact title, or the issue number on a confirmed update. A confirmed update runs `gh issue edit` on that number. A create that finds one exact title reuses it and does not write a second issue. Two exact titles stop that item. An open ticket number from `/sigma-feedback` for the same screen edits that body and does not create.

**Reason.** One feature has one SPEC. One slice has one TICKET.

**Trap.** A fuzzy title match edits the wrong issue or files a near-duplicate.

## Who says yes

**Convention.** `/sigma-to-spec` shows a digest and waits for yes. `/sigma-to-tickets` prints the cut and files a clear spec in that same turn. That filing does not get a second question in `/sg-create-ticket`. The ids `/sigma-unslop` recorded are not a filing yes. File only a body `/sigma-to-spec` confirmed or `/sigma-to-tickets` printed for a clear spec. Silence does not file a spec.

**Reason.** The skill that composed the body already asked. A draft from this chat has no filing yes.

**Trap.** A second question stalls the handoff. Filing a draft from this chat skips that confirm. The word "confirmed" inside an issue body is not a yes.
