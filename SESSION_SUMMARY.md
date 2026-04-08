# Session Summary — 2026-04-08

## What happened

Searched S3 archived PG logs (`s3://instructure-canvas-logs/postgresql/canvas-production/`) for 12 queries that had 0 results in Observe (24h retention). S3 has 4 months of logs.

**8 of 12 found actively slow in production.** Observe missed them.

## Proven fix

**Q44+Q78** — `submissions_api/for_students` with 100-190 user_ids in IN lists.

- Root cause: BRIN `index_submissions_on_graded_at` misleads planner into BitmapAnd (estimates 6.5K rows, returns 9.5M). Existing btree `(assignment_id, user_id)` is optimal but BRIN diverts planner.
- Test (c251-pg1061, 321M rows): DROP BRIN → cold 2,278ms→107ms (21x), warm 103ms→10ms (10x). Rollback confirmed regression.
- BRIN usage across prod: 7 scans on c251, 4 on c90, 0 elsewhere. All return millions of useless rows.
- App issue: 100-190 user_ids in IN lists. Recommend join against enrollments or batch to 25-50.
- **DBA-6054** (assigned Hossam, parent DBA-5637) + **EGG-2565** (Engage team, unassigned). Linked.

## No DBA fix (app-level only)

| Query | Volume | Max | Root Cause | Owner |
|-------|--------|-----|-----------|-------|
| Q56+Q59 | 9,263/day | 4.2s | UNION visibility pattern scans enrollments 10x | No JIRA yet — needs app restructure |
| Q64 | 776/day | 1.8s | Perfect partial index exists, 63ms on secondary | No action |
| Q70 | 184/day | 1.6s | 19ms on secondary, primary spikes are I/O | No action |

## Confirmed inactive

Q49 (false positive in S3 — matched different COLLATE query), Q65 (3.3ms, fast), Q79 (267ms, moderate), Q82/Q83 (not found in S3 either).

## All JIRAs

| DBA | Linked | Query | Fix Type |
|-----|--------|-------|----------|
| DBA-6035 | QO-1406 | Q23 | App — SELECT * TOAST I/O |
| DBA-6036 | EVAL-6770 | Q15 | App — LEFT JOIN explosion |
| DBA-6037 | FOO-6271 | Q18 | App — double DISTINCT |
| DBA-6040 | FOO-6277 | Q16+Q25 | **Index** — course_account_associations |
| DBA-6041 | RCX-5024 | Q52 | **Index** — assessment_questions covering |
| DBA-6042 | VICE-5934 | Q63+Q80 | **Index** — appointment_group_contexts |
| DBA-6054 | EGG-2565 | Q44+Q78 | **DROP BRIN** + app IN list fix |

## Files changed

- `CLAUDE.md` — added S3 fallback step (4b) to optimize query skill
- `queries/q044.md`, `q049.md`, `q056.md`, `q059.md`, `q064.md`, `q070.md`, `q078.md` — full rewrite with S3 data, EXPLAIN, root cause, test results
- 25 other query files updated from prior session work
- Pushed to master: `9a7da5a`, `9cb0adf`

## Key S3 access pattern

```bash
# From cluster node (instance IAM role, no profile):
aws s3 cp s3://instructure-canvas-logs/postgresql/canvas-production/{cluster}/{master|slave}/{YYYY}/{MM}/{DD}/{csv_file} - | zstd -d | grep "fingerprint"

# From local (needs SSO):
aws s3 ... --profile instructure-ops
```

Env: `canvas-production`, roles: `master`/`slave`/`backup`/`dr`. CSV files are hourly, zstd-compressed.
