# PG Query Optimization

## Project Purpose

Optimize slow Canvas PostgreSQL queries identified in the "SQL optimization targets (2/26)" spreadsheet. 90 of 100 queries are unassigned and need investigation.

## Skill: Optimize Query

When asked to optimize a query (e.g. "do Q25", "next query", "optimize query 30"), follow these steps:

1. **Load query** from `all_queries.json` — get SQL, slowest/fastest cluster, performance range
2. **Extract fingerprint** — table names, distinctive columns, functions (ignore `clusterN_shard_NNNN` prefixes, avoid common terms like `users`, `workflow_state`)
3. **Run Observe US** — build OPAL filter from fingerprint, query dataset `42018865`, sort by `duration_ms` desc, limit 50. Report top slowest runs with duration, cluster, node (host_fqdn), AZ
4. **Evaluate match** — compare Observe SQL to spreadsheet SQL. If match is high (same tables, columns, operations ignoring schema), proceed. If no results or low match, try broader/narrower filters
4b. **S3 fallback** — if Observe returns 0 results, search S3 archived logs (4 months retention vs Observe's 24h). SSH to the slowest cluster's node and stream CSV logs from S3:
   ```bash
   ssh -o StrictHostKeyChecking=no <host> "bash -c 'aws s3 cp s3://instructure-canvas-logs/postgresql/canvas-production/<cluster>/<master|slave>/<YYYY>/<MM>/<DD>/<csv_file> - | zstd -d | grep \"<fingerprint>\" | head -5'"
   ```
   Path: `s3://instructure-canvas-logs/postgresql/canvas-production/{cluster_number}/{master|slave}/{YYYY}/{MM}/{DD}/postgresql-{date}_{time}.csv-{hostname}.zst`
   Use `instructure-ops` AWS profile from local machine, or instance IAM role from cluster nodes (no profile needed).
5. **EXPLAIN ANALYZE on prod** — SSH to the slowest node from Observe. For SELECT: run `EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)` directly. For UPDATE/DELETE/INSERT: use plain `EXPLAIN` only (NEVER ANALYZE on writes). Connect as `sudo -u postgres LC_ALL=C psql -d canvas`. Write query to `/tmp/qNN.sql` to avoid quoting issues
6. **Diagnose** — identify the bottleneck (seq scan, disk spill, join explosion, lock contention, TOAST I/O). Check existing indexes on relevant tables
7. **Test fix on test server** (if DBA-fixable):
   - Find test server: `tsh ls -c iad --search="canvas,standalone,test,c<N>"`
   - Run BEFORE on test (cold + warm)
   - Apply fix (create index, rewrite query)
   - Run AFTER on test (cold + warm)
   - **Rollback** — DROP test index or discard rewrite
   - Run BEFORE again to confirm regression (proves fix was the cause)
8. **Write findings** to `queries/qNNN.md` — read file first, then overwrite with: Observe results, OPAL query, EXPLAIN output (summarized), root cause, recommendation, test results if applicable
9. **Classify verdict**:
   - **Index fix** — DBA can deploy an index (tested with before/after/rollback)
   - **App fix** — needs Canvas code change (identify team via Decoder Ring)
   - **Lock contention** — UPDATE/DELETE by PK that's slow due to locks, not query plan
   - **Low priority** — improved since spreadsheet, <2s, or inactive in Observe
10. **Create JIRA** if actionable — use DBA project, Task type, assign to Hossam. Look up owning team and Slack channel via Decoder Ring for app-level fixes

## Workflow

### 1. Pick a Query

Select from `docs/optimization-targets.md` (sorted by performance gap) or `queries/qNNN.md`.

### 2. Extract Fingerprint

From the example SQL in the query file, extract **structural identifiers** — ignoring schema/shard prefixes like `cluster44_shard_10706`:

- **Table names**: e.g., `rubric_assessments`, `submission_drafts`
- **Column names** (distinctive ones): e.g., `rubric_association_id`, `sortable_name`
- **Functions/operators**: e.g., `COLLATE`, `COUNT(*)`, `MAX(current_login_at)`
- **Controller/action** from the comment header: e.g., `controller:graphql`, `action:execute`

Avoid overly common terms (`users`, `workflow_state`, `id`) — they match thousands of unrelated queries.

### 3. Build OPAL Query

Use `filter query ~ //` syntax with extracted fingerprints to find the query in Observe US:

```opal
filter query ~ /rubric_assessments/ and query ~ /rubric_association_id/
```

For controller-based filtering:
```opal
filter query ~ /controller:search/ and query ~ /sortable_name/ and query ~ /user_account_associations/
```

Multiple filters narrow results. Start with the most unique element, broaden only if no results.

### 4. Run in Observe US

The Observe API pattern (from rundmc scripts):

1. **Auth**: Credentials stored in Vault on dba-toolbox (`vault read --format=json "${observe_secrets_prefix}us" | jq -c .data`)
2. **Dataset**: "Instructure/Canvas/Canvas Logs" — look up ID via `/v1/dataset/?match=...`
3. **Query API**: POST to `/v1/meta/export/query?interval=24h&endTime=...&paginate=true` with JSON body:
   ```json
   {
     "rowCount": "100000",
     "query": {
       "stages": [{
         "input": [{"inputName": "main", "datasetId": "<id>"}],
         "stageID": "search",
         "pipeline": "<opal query>"
       }]
     }
   }
   ```
4. **Headers**: `Authorization: Bearer <customerid> <apitoken>`, `Accept: application/x-ndjson`
5. **Pagination**: Follow `x-observe-next-page` header for additional pages

Reference scripts in rundmc:
- `playbooks/dba/toolbox/roles/singleton-canvas/files/probably_paid_explorers.observe.sh`
- `playbooks/dba/toolbox/roles/singleton-canvas/files/gather_observed_users.sh`

### 5. Evaluate Match

Compare Observe results to the spreadsheet query. A match is **high confidence** when:
- Same table names (ignoring `clusterN_shard_NNNN` prefix)
- Same column names and operations
- Same controller/action from comment header

Schema/shard names will differ between clusters — **always ignore them** when matching.

### 6. Test on Slow Clusters

If the match is high, test the query on the **slow clusters identified from Observe**:
- Run `EXPLAIN ANALYZE` on a **secondary** to confirm the plan — NEVER on a primary
- Document the plan, bottlenecks, and proposed optimization
- Update the query file in `queries/qNNN.md`

### 6b. Test Fixes (indexes, rewrites)

**NEVER test on production primaries.** Always use the cluster's test server:

1. Find test server: `tsh ls -c iad --search="canvas,standalone,test,c<N>"`
2. SSH to the test host: `ssh -o StrictHostKeyChecking=no <hostname>`
3. Connect as postgres: `sudo -u postgres LC_ALL=C psql -d canvas`
4. Create the index, run EXPLAIN ANALYZE, compare before/after
5. **Always rollback** — DROP the test index when done

**NEVER EXPLAIN ANALYZE on UPDATE/DELETE/INSERT on production** — it executes the statement. Use plain `EXPLAIN` (no ANALYZE) for write queries on prod. Only use `EXPLAIN ANALYZE` for SELECT queries on prod, or any query on test servers.

### 7. Create JIRA Ticket

Create two linked stories: one DBA story under epic DBA-5637, one in the owning team's project (look up via Decoder Ring). Link with type "Relates" (id 10003). See the pg-query-hunt skill for full JIRA creation workflow and team mappings.

## Observe Config

- **Credentials**: `~/.config/observe/us.json` (customerid, apitoken, host)
  - Sourced from Vault on dba-toolbox, cached locally
- **Host**: `https://103443579803.observeinc.com`
- **Dataset**: `42018865` — Instructure/Database/Canvas Postgres DB Logs
  - NOT "Canvas Logs" (41999019) — that's web request logs, no SQL
- **API**: POST `/v1/meta/export/query?interval=24h&endTime=<ISO>&paginate=true`
- **Accept**: `application/x-ndjson` (required, no JSON)
- **Auth header**: `Authorization: Bearer <customerid> <apitoken>`
- **Pagination**: Initial POST returns HTTP 202 + `x-observe-next-page` header. Poll that URL until HTTP 200 with data.

## Dataset Fields (Canvas Postgres DB Logs)

| Field | Type | Description |
|-------|------|-------------|
| `query` | str | Full SQL with schema prefix (e.g. `cluster44_shard_7006`) |
| `n_query` | str | Normalized SQL — shard replaced with `SOME_SHARD`, params with `?` |
| `duration` | str | Duration in **nanoseconds** (divide by 1,000,000 for ms) |
| `cluster` | str | Cluster number as string (e.g. `"95"`) |
| `hostname` | str | Short hostname (e.g. `c95-pg2510`) |
| `event.host_fqdn` | str | Full hostname (e.g. `c95-pg2510.canvas-prod.us-east-1.insops.net`) |
| `event.marginalia_action` | str | Controller action from SQL comment |
| `event.marginalia_controller` | str | Controller name |
| `az` | str | AWS AZ |
| `database_name` | str | Always `canvas` |
| `error_severity` | str | `LOG` for normal queries |

## OPAL Query Pattern (for slow query hunting)

```opal
# 1. Filter by structural fingerprint (ignore shard prefix)
filter query ~ /table_name/ and query ~ /distinctive_column/ and query ~ /KEYWORD/

# 2. Ensure duration exists
filter not is_null(duration)

# 3. Convert nanoseconds to ms
make_col duration_ms: float64(duration) / 1000000.0

# 4. Sort by slowest first
sort desc(duration_ms)

# 5. Limit results
limit 50
```

Focus on node (host_fqdn) and duration to identify slow clusters. No need to aggregate — individual slow runs reveal the problem nodes.

## Decoder Ring (Team Ownership)

Confluence page: [Decoder Ring | 2026](https://instructure.atlassian.net/wiki/spaces/ENG/pages/85888598136) (page ID: 85888598136)

Maps Canvas features/controllers to owning teams, Slack channels, JIRA projects, and on-call. Use it to find who to notify about slow queries.

Fetch via Confluence API: `GET /wiki/rest/api/content/85888598136?expand=body.storage`

## File Structure

- `queries/qNNN.md` — per-query files with SQL, performance data, analysis
- `docs/optimization-targets.md` — overview table of all 100 queries
- `all_queries.json` / `unassigned_queries.json` — machine-readable data
- `scripts/` — analysis and Observe query tooling
