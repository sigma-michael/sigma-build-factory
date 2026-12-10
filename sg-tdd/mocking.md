# Boundary and Fixture Rules (No Mocking Sigma)

**Never mock the Sigma REST API.**

Sigma is the runtime under test. Its spec validator, canonicalizer, formula compiler, source resolver, and permission model *are* the behavior your tests exist to verify. Mocking or stubbing Sigma HTTP calls (`/v2/workbooks`, `/v2/dataModels`, `/elements/{id}/query`, `/export`) hides the exact bugs that break builds in practice:

- Rejected or silently stripped spec fields
- Unresolved or circular column formulas
- Broken data-model, control, action, or filter references
- Mismatched workbook, element, or folder IDs
- Missing folder, connection, or data-entry permissions

## Safe Non-Mutating Checks (Instead of Mocking)

When you want fast feedback without mutating a shared or published asset, use Sigma's own safe verification paths:

1. **Offline structural validation (Tier 1):** Run `validate-spec.sh` and `wb-rep.rb lint` on local files in `workbooks/<slug>/` before making any API call.
2. **Server-side dry-run (Tier 2):** Run `wb-rep.rb verify <spec-file>` (`POST /v2/workbooks` with `dryRun: true`). Sigma runs its real schema and dependency checks with zero persistence.
3. **Scratch or cloned workbook (Tier 2 & Tier 3):** When a check needs live persistence, SQL compilation (`verify-workbook.sh`), or CSV export (`POST .../export`), push to a dedicated scratch or cloned workbook rather than mocking the API or editing a production workbook in place.

## What You May Fixture: Upstream Data Inputs Only

The only legitimate boundary to fixture or stub is **upstream warehouse data**—and only when live warehouse data is unavailable, unprovisioned, or too volatile/non-deterministic for a repeatable Tier 3 oracle.

When you use a data fixture (for example, a small warehouse seed table or fixture dataset):

- **Match the real schema:** Keep column names, data types, and declared grain identical to the production table so formula and join errors still fail loudly.
- **Cover the meaningful cases:** Include rows that exercise the acceptance criteria (e.g., multiple groups, null values, negative adjustments, boundary dates) with small, hand-verifiable expected totals.
- **Document the fixture:** Note where the seed table or fixture dataset lives, how its expected values were computed independently, and what it misses compared to production data (such as full row cardinality, skew, or warehouse role permissions).

## Quick Reference

| Target | Mock or Fixture? | What to do instead |
|---|---|---|
| Sigma REST API (`/v2/workbooks`, `/v2/dataModels`, `/export`) | **Never mock** | Use `wb-rep.rb verify` (`dryRun: true`) or a scratch/cloned workbook |
| Sigma formula compiler / SQL generation | **Never mock** | Run `verify-workbook.sh <workbook-id>` against the pushed workbook |
| Upstream warehouse table (available & stable) | **Don't fixture** | Query and record pre-build source evidence, then assert exported CSV against it |
| Upstream warehouse table (unavailable or non-deterministic) | **Fixture allowed** | Use a documented seed table or fixture dataset with matching schema and independent expected values |
