---
name: sigma-to-spec
description: "Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed."
user-invocable: true
---

# /sigma-to-spec

Source: Adapted from mattpocock/skills (MIT).

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

2. Sketch out the seams at which you're going to verify and test the feature. In a Sigma work repo, seams include existing data models (`data-models/<slug>/spec.json`), workbook element-rep specs (`workbooks/<slug>/`), `wb-rep.rb` validation and compile checks, and live Sigma pages/controls—not only software modules. Existing seams should be preferred to new ones. Use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the repo, the better - the ideal number is one.

Check with the user that these seams match their expectations.

3. Write the spec using the template below, confirm it with the user, then publish it as a GitHub `SPEC` issue by invoking `/sg-create-ticket` (`caller: sigma-to-spec`, `action: create`, `kind: spec`, title `SPEC: <name>`, label `spec`, no parent). Do NOT run `gh issue` directly in this skill. (Before creating, you may call `/sg-create-ticket` with `action: list-specs` to avoid duplicating an existing spec.)

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- Data models vs. workbook elements (what belongs in the semantic layer vs. workbook specs)
- Formulas, metrics, and grain ownership (which layer defines calculations and expected cardinality)
- Controls, filters, input tables, and actions (targeting, scope, and writeback behavior)
- Layout and pages (page structure, navigation, and visual hierarchy)
- Modules, scripts, or interfaces that will be built/modified
- Technical clarifications and architectural decisions
- API/schema contracts and schema changes
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good check (verify external user-visible behavior, data truth, and published contracts—not implementation details)
- Which seams (data models, workbook pages/controls, or modules) will be verified across Sigma's 3-tier verification:
  - **Tier 1 — Offline spec validation**: static schema and structural checks (`validate-spec.sh`, `wb-rep.rb lint`) before live submission
  - **Tier 2 — Live compile & read-back**: server compile verification and read-back diffing (`wb-rep.rb verify`, `verify-workbook.sh`, `GET /v2/dataModels/{id}/spec`)
  - **Tier 3 — Data oracles & visual/interactive review**: data exports (`export`/`download`) when numeric values or row grain matter, plus visual review (`wb-rep.rb render` PNGs and full-refresh browser screenshots for interactive controls or writeback)
- Prior art for verification (similar checks, fixtures, or grain assertions already in the repo)

## Acceptance

Numbered, verifiable acceptance sentences with stable IDs (`A1.`, `A2.`, ...) that downstream tickets in `/sigma-to-tickets` can copy verbatim.

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>

After `/sg-create-ticket` returns the new issue number and URL, print the URL and name the next command in a fenced code block:

```
/sigma-to-tickets <number>
```
