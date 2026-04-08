---
name: pg-query-hunt
description: Hunt for a specific PostgreSQL query across Canvas cluster hosts by analyzing its structural fingerprint in postgres logs. Use when investigating a query from the optimization spreadsheet.
argument-hint: <query number, e.g. Q16>
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - Agent
---

# PG Query Hunt

Investigate query: $ARGUMENTS

## Step 1: Load the exact spreadsheet SQL

```python
import json
with open('all_queries.json') as f:
    data = json.load(f)
for q in data:
    if q['query_num'] == <N>:
        print(q['example_sql'])
```

This is the source of truth. Every step below must reference this exact SQL.

## Step 2: Query Observe

Build OPAL from the spreadsheet SQL fingerprint (table names, distinctive columns, controller/action). Use dataset 42018865, credentials from ~/.config/observe/us.json.

```opal
filter query ~ /table_name/ and query ~ /distinctive_column/
filter not is_null(duration)
make_col duration_ms: float64(duration) / 1000000.0
sort desc(duration_ms)
limit 50
```

Record the OPAL in the query file. It must be reproducible.

## Step 3: Validate match

Compare the Observe SQL to the spreadsheet SQL field by field:
- Same tables (ignore clusterN_shard_NNNN prefix)
- Same joins (same JOIN conditions)
- Same WHERE conditions (same columns, same operators)
- Same controller/action from the SQL comment header

If the Observe SQL is a different query variant, do NOT attribute it to this query number. Search all_queries.json for the correct match, or flag it as a new finding.

## Step 4: EXPLAIN ANALYZE on prod

SSH to the slowest node from Observe. For SELECT queries:

```bash
ssh -o StrictHostKeyChecking=no <host> "cat > /tmp/qNN.sql" < /tmp/qNN.sql
ssh -o StrictHostKeyChecking=no <host> "sudo -u postgres LC_ALL=C psql -d canvas -f /tmp/qNN.sql"
```

Use `EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)` for SELECT only. Never ANALYZE on writes.

Record the full plan, execution time, and buffer counts.

## Step 5: Diagnose

Identify the bottleneck: seq scan, missing index, I/O amplification, join explosion. Check existing indexes on the relevant tables.

## Step 6: Test fix on test server

Only if you have a concrete fix (CREATE INDEX with exact DDL).

### Match validation

Before testing, confirm the Observe SQL matches the spreadsheet SQL. If not, stop and correct the attribution.

### Test server setup

```bash
tsh ls -c iad --search="canvas,standalone,test,c<N>"
ssh -o StrictHostKeyChecking=no <test-host>
sudo -u postgres LC_ALL=C psql -d canvas
```

Find the correct shard schema on the test server. Use real data from the shard (find rows with realistic cardinality).

### Cold/warm protocol

Every phase requires both cold and warm runs:
- Cold: run `DISCARD ALL` in psql before executing
- Warm: re-run immediately after cold without DISCARD ALL

Note: DISCARD ALL clears session cache but not OS page cache. True cold on prod would be slower.

### Required phases (all mandatory)

1. **BEFORE** (cold + warm)
   - Run EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) without the fix
   - Confirm the plan shows the expected bottleneck (e.g. seq scan, heap access)
   - Record execution time and buffer counts

2. **AFTER** (cold + warm)
   - CREATE INDEX CONCURRENTLY
   - Run the same EXPLAIN
   - Confirm the plan uses the new index
   - Record execution time and buffer counts

3. **ROLLBACK** (cold + warm)
   - DROP INDEX CONCURRENTLY
   - Run the same EXPLAIN
   - Confirm execution time and plan return to BEFORE levels
   - This proves the fix caused the improvement, not cache warming

Skipping any phase invalidates the test.

### Present results

```
| | Cold | Warm |
|---|---|---|
| BEFORE | Xs | Xs |
| AFTER | Xms | Xms |
| ROLLBACK | Xs | Xs |
```

### Boundaries to document

- Test server hostname
- Test data volume vs prod data volume
- Whether test data is representative (if not, explain which metric is the proof: plan change, buffer reduction, etc.)
- What the fix targets (which queries, which conditions)
- Limitations of the test (e.g. OS page cache not cleared)

## Step 7: Write findings

Write to `queries/qNNN.md` with these sections:
- Performance (from spreadsheet)
- Spreadsheet SQL (exact, from all_queries.json)
- Observe (OPAL used, dataset, interval, match validation)
- EXPLAIN ANALYZE on prod (full plan)
- Root cause
- Fix (exact DDL)
- Test (guidelines, boundaries, results table)
- Duplicates (other query numbers with same pattern)

## Step 8: Create JIRA

Create two linked stories when a fix is proven:

1. **DBA story** in project DBA, type Story, under epic DBA-5637
   - Summary: `Q<N>: <short description of fix>`
   - Description must include: spreadsheet SQL, OPAL, problem, root cause, fix DDL, test results (cold/warm before/after/rollback), duplicates, owning team
   - Assign to Hossam (accountId: 712020:bfc33eb2-4ef8-41eb-a93a-5352fc6c24a2)

2. **Team story** in the owning team's project, type Story
   - Look up owning team via Decoder Ring (Confluence page 85888598136)
   - Use fuzzy match on controller, action, feature name to find the team row
   - Verify the team's JIRA project is active (check recent tickets) before creating
   - Summary: short description of the slow query and that DBA will deploy a fix
   - Reference the DBA ticket in the description

3. **Link** both tickets with link type "Relates" (id: 10003)
   - Use `/rest/api/3/issueLink` with `inwardIssue` and `outwardIssue`
   - Verify links persisted (field name is `issuelinks` not `issueLinks`)

### Known team mappings (from Decoder Ring)

| Controller/feature | Team | JIRA project |
|---|---|---|
| controller:accounts, action:courses_api | App Fundamentals | FOO |
| CourseCopyWorker, Course Migration, Blueprint, Course Copy | Rich Content Experience (RCX) | RCX |
| Calendar, Planner, appointment_groups | Collaborate with AI | VICE |
| controller:appointment_groups | Collaborate with AI | VICE |

## Rules

- Only propose fixes that are concrete psql DDL (CREATE INDEX, etc.)
- Do not propose vague "app team should fix this" recommendations
- If a query cannot be fixed with an index, classify it honestly and move on
- Never test on prod primaries
- Never EXPLAIN ANALYZE writes on prod
- Always rollback test indexes
- Always attribute fixes to the correct spreadsheet query number
- JIRA descriptions: no em dashes, focus on psql, plain language
- Always verify Observe SQL matches spreadsheet SQL before attributing a fix to a query number
