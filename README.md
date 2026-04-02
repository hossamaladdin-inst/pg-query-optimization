# PG Query Optimization

Canvas PostgreSQL query optimization tracking for the DBA team at Instructure.

## Results Summary

**4 proven rewrites** tested on prod secondaries with identical data verified:

| Query | Fix | Before | After | Improvement | Queries Covered |
|-------|-----|--------|-------|-------------|-----------------|
| Q15 | LEFT JOIN LATERAL (eliminate row explosion) | 127s cold | 1.5s cold / 347ms warm | **85x / 4x** | 4 queries |
| Q26 | CTE MATERIALIZED (force account_id start) | 7.9s warm | 452ms warm | **17x** | ~15 queries |
| Q23 | Drop TOAST columns from SELECT | 33.8s | 90ms | **375x** | 1 query |
| Q18 | Remove double DISTINCT | 2.2s | 53ms | **42x** | ~11 queries |

All 90 unassigned queries classified. See `docs/analysis-summary.md` for the full breakdown.

## Structure

```
CLAUDE.md                      # Workflow skill, Observe config, OPAL patterns
docs/
  analysis-summary.md          # Final analysis: proven fixes, severity, duplicates
  optimization-targets.md      # Overview of all 100 queries from 2/26 spreadsheet
queries/
  q001.md ... q100.md          # Per-query: SQL, Observe data, EXPLAIN, root cause
all_queries.json               # Full dataset from Excel
unassigned_queries.json        # Filtered: unassigned queries
```

## Workflow

1. Pick a query from `docs/optimization-targets.md`
2. Extract SQL fingerprint (tables, columns — ignore shard prefixes)
3. Build OPAL query, run against Observe US (dataset `42018865`)
4. EXPLAIN ANALYZE on the slowest node (SELECT on prod secondary, writes on test only)
5. Test rewrite on prod secondary — verify identical data before/after
6. Look up owning team via [Decoder Ring](https://instructure.atlassian.net/wiki/spaces/ENG/pages/85888598136)
7. Create JIRA tickets (DBA + team board), attach query + results

## JIRA Tickets

| DBA | Team | Board | Query | Status |
|-----|------|-------|-------|--------|
| DBA-6036 | EVAL-6770 | Evaluate | Q15 (assignment_groups LEFT JOIN) | Backlog |
| DBA-6037 | FOO-6271 | App Fundamentals | Q18 (courses#users double DISTINCT) | Backlog |
| DBA-6035 | QO-1406 | Quizzes.Old | Q23 (quiz_submissions TOAST blobs) | Backlog |

## Tools

- **Observe US**: Credentials at `~/.config/observe/us.json`, dataset `42018865` (Canvas Postgres DB Logs)
- **JIRA MCP**: `@aashari/mcp-server-atlassian-jira` configured in `~/.claude.json`
- **Confluence**: Decoder Ring at page ID `85888598136` (ENG space)
- **SSH**: `tsh ls` to find test servers, `ssh -o StrictHostKeyChecking=no` to connect
