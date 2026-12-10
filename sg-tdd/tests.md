# Good and Bad Tests

## Good Tests

**Contract-level verification**: Check observable behavior through Sigma's real interfaces—offline spec validators, live read-back and SQL compilation, and exported data oracles—rather than internal formatting.

```bash
# GOOD (Tier 2): Verifies every workbook element compiles to valid SQL on Sigma
./scripts/verify-workbook.sh "$WB_ID"
# Exit 0 => zero unknown-column or circular-reference errors
```

```bash
# GOOD (Tier 2): Verifies through live read-back that the workbook element binds
# to the data model source and the data model exposes the expected metric
curl -sf -H "Authorization: Bearer $SIGMA_API_TOKEN" \
  "$SIGMA_BASE_URL/v2/workbooks/$WB_ID/spec" \
  | jq -e '.contents.elements[] | select(.name == "Regional Revenue" and .source.dataModelId == "'"$DM_ID"'")'

curl -sf -H "Authorization: Bearer $SIGMA_API_TOKEN" \
  "$SIGMA_BASE_URL/v2/dataModels/$DM_ID/spec" \
  | jq -e '.pages[].elements[] | select(.name == "Orders" and (.metrics | map(.name) | index("Net Revenue")))'
```

```bash
# GOOD (Tier 3): Exports element CSV and checks independent expected grain & total
# (expected row count = 4 regions, total = 125000.00 from pre-build warehouse evidence)
QUERY_ID=$(curl -sf -X POST \
  -H "Authorization: Bearer $SIGMA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"elementId\":\"$ELEM_ID\",\"format\":{\"type\":\"csv\"}}" \
  "$SIGMA_BASE_URL/v2/workbooks/$WB_ID/export" | jq -r '.queryId')

./scripts/assert-regional-revenue.rb "$QUERY_ID" --expected-rows 4 --expected-total 125000.00
```

Characteristics:

- Tests behavior callers and end users actually care about (compiles, binds to the right model, returns accurate rows)
- Uses public Sigma contracts only (`validate-spec.sh`, `wb-rep.rb`, `/spec`, `/elements/{id}/query`, `/export`)
- Survives internal layout or helper-column refactors
- Describes WHAT must hold, not HOW the YAML is formatted
- One logical assertion per vertical slice

## Bad Tests

**Implementation-detail and mocked-API tests**: Coupled to exact file serialization or faking Sigma's HTTP responses so real schema, formula, and permission failures never surface.

```bash
# BAD: Asserts the YAML file equals the exact string you just wrote
diff -u workbooks/revenue/elements/020-regional-table.yaml - <<'EOF'
id: el-regional
kind: table
name: Regional Revenue
...
EOF
# Passes even if the formula has an unknown column or the source ID doesn't exist in Sigma.
```

```ruby
# BAD: Mocks Sigma's HTTP response instead of exercising Sigma
stub_request(:post, %r{/v2/workbooks}).to_return(status: 200, body: '{"workbookId":"fake"}')
result = push_workbook("workbooks/revenue")
assert_equal "fake", result["workbookId"]
# Proves nothing about whether Sigma accepts the spec or compiles its formulas.
```

Red flags:

- Mocking Sigma REST API responses (`POST /v2/workbooks`, `PUT .../contents`, `/export`, `/spec`)
- Asserting exact YAML key order, layout XML whitespace, or server-generated IDs
- Checking only local file text and claiming a workbook or data model works live
- Test breaks when you move an element on a page without changing its contract
- Test name describes YAML structure instead of user-visible behavior

**Bypassing the live contract vs. verifying through read-back and compile**:

```bash
# BAD: Greps local spec text to claim a metric is live and working
grep -q 'Net Revenue' workbooks/revenue/elements/020-regional-table.yaml

# GOOD: Dry-runs, pushes (when allowed), reads back, and compile-checks on Sigma
ruby scripts/wb-rep.rb assemble workbooks/revenue -o /tmp/revenue.yaml
./scripts/validate-spec.sh /tmp/revenue.yaml
ruby scripts/wb-rep.rb verify /tmp/revenue.yaml
ruby scripts/wb-rep.rb push workbooks/revenue
./scripts/verify-workbook.sh "$WB_ID"
```

**Tautological tests**: Expected values restate the spec or echo the unverified output back to itself, so the check passes by construction and can never catch a wrong formula or broken join.

```bash
# BAD: Derives expected total from the exact same unverified CSV export
ACTUAL=$(awk -F, 'NR>1 {s+=$2} END {print s}' /tmp/regional.csv)
EXPECTED=$(awk -F, 'NR>1 {s+=$2} END {print s}' /tmp/regional.csv)
test "$ACTUAL" = "$EXPECTED"
```

```bash
# GOOD: Compares exported CSV against an independent source of truth
# (known literal established from warehouse query or worked fixture before building)
ACTUAL_ROWS=$(($(wc -l < /tmp/regional.csv) - 1))
ACTUAL_TOTAL=$(awk -F, 'NR>1 {s+=$2} END {printf "%.2f", s}' /tmp/regional.csv)
test "$ACTUAL_ROWS" -eq 4
test "$ACTUAL_TOTAL" = "125000.00"
```

Expected values must always come from an independent source of truth: a pre-build warehouse grain/aggregate query, a worked example from a documented fixture dataset, or explicit numbers from the ticket specification. Never invent expected counts or totals after looking at the workbook's output.
