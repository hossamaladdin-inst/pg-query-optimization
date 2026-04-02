# Query Optimization Analysis Summary

Analysis date: 2026-04-01. All 90 unassigned queries reviewed.

## Actionable Findings

### Tested & Proven Fixes (all verified: identical data before/after on prod secondaries)

| Query | Fix | Before | After | Improvement | JIRA | Covers |
|-------|-----|--------|-------|-------------|------|--------|
| **Q15** | Lateral subquery (LEFT JOIN LATERAL count) | 127s cold / 1.4s warm | 1.5s cold / 347ms warm | **85x cold, 4x warm** | DBA-6036, EVAL-6770 | Q15 + 3 duplicates |
| **Q26** | CTE MATERIALIZED (force account_id start) | 7,884ms warm | 452ms warm | **17x** | — | Q1, Q9, Q21, Q26 + ~11 variants |
| **Q23** | Drop TOAST columns from SELECT | 33,794ms | 90ms | **375x** | DBA-6035, QO-1406 | Q23 |
| **Q18** | Remove double DISTINCT | 2,241ms | 53ms | **42x** | — | Q18 + 10 duplicates |

### High Severity (fix proven but needs app code change)

| Query | Observe Worst | Root Cause | Team | JIRA |
|-------|-------------|------------|------|------|
| Q1, Q9, Q21, Q26 + 11 variants | 146s c1 | Users scanned by sortable_name — CTE MATERIALIZED fix proven (17x) | Engage | — |
| Q18 + 10 duplicates | 80s c2 | Double DISTINCT on mega-courses — removal proven (42x) | Engage | — |
| Q23 | 163s c1 | SELECT * with TOAST blobs — column reduction proven (375x) | Quest | DBA-6035, QO-1406 |
| Q16, Q25 | 103s c1 | LIKE without trigram + mega-account EXISTS | ? | — |
| Q32, Q37, Q39, Q75 | 72s c1 | Global COUNT users x enrollments x courses (parallel seq scans) | ? | — |

### Lock Contention (no query fix)

Q12, Q14, Q20, Q30, Q51, Q57, Q61, Q66, Q67 — all UPDATEs/DELETEs by PK that are slow due to row locks, not plan issues.

### Batch Jobs / Reports (expected slow)

Q33, Q38, Q40, Q41, Q42, Q45, Q62, Q91 — SIS imports, course copies, enrollment state invalidation, account reports. Slow by nature for large datasets.

## Duplicate Clusters

Most of the 90 queries fall into a few root cause patterns:

| Pattern | Root Cause | Queries | Count |
|---------|-----------|---------|-------|
| **Sortable name scan** | Users scanned by sortable_name, probing user_account_associations | Q1, Q9, Q21, Q26 + variants | ~15 |
| **Enrollments + users** | DISTINCT users from enrollments by course_id | Q18 + 10 duplicates | ~11 |
| **Submissions LEFT JOIN** | Row explosion from submissions join | Q15 + 3 duplicates | ~4 |
| **Courses API** | LIKE search or mega-account EXISTS | Q16 + variants | ~4 |
| **GraphQL COUNT** | Global count across users/enrollments/courses | Q32 + variants | ~3 |
| **Planner index** | Content participations + submissions count | Q24 + variants | ~4 |
| **Lock contention** | Write by PK, waiting on locks | Q12, Q14, Q20, etc. | ~9 |

## Remaining

- 30 queries classified as NEEDS_REVIEW — all under 500ms in spreadsheet, low priority
- 4 queries MODERATE — Q34, Q36, Q74, Q76 need dedicated investigation if resources allow
