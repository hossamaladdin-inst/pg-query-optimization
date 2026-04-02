# SQL Optimization Targets (2/26)

Source: `Canvas Queries List.xlsx` — sheet 'SQL optimization targets (226)'

Queries with both fast and slow avg execution times across clusters.
Filtered out: COPY...TO STDOUT jobs, queries run <100 times in observation window.

## Summary

| Status | Count |
|--------|-------|
| Total queries | 100 |
| Won't fix | 2 |
| Assigned (has JIRA or owner) | 8 |
| **Unassigned (available)** | **90** |

## Assigned Queries

| Q# | JIRA | Who | Slowest (cluster/ms) | Fastest (cluster/ms) |
|-----|------|-----|---------------------|---------------------|
| 3 | DBA-6033 | Omer Khalil | c211 / 19741.2 | c70 / 1.0 |
| 4 | QO-1394 | Hossam Aladdin | c1 / 11676.7 | c67 / 1.0 |
| 5 | DBA-5690 | Hubert Lubaczewski | c3 / 11479.5 | c70 / 17.0 |
| 6 |  | Omer Khalil | c94 / 9509.8 | c11 / 1.2 |
| 8 | DBA-6015 | Hossam Aladdin | c227 / 6303.3 | c67 / 0.5 |
| 9 |  | Hossam Aladdin | c9 / 5785.4 | c89 / 3.1 |
| 10 |  | Omer Khalil | c8 / 5192.5 | c242 / 1.0 |
| 17 | DBA-5703 |  | c72 / 2314.5 | c60 / 1.4 |

## Won't Fix

| Q# | JIRA | Who |
|-----|------|-----|
| 2 | DBA-5709 | Hossam Aladdin |
| 7 |  | Hossam Aladdin |

## Unassigned Queries (by performance gap, descending)

| Q# | Range (ms) | Slowest (cluster/role/ms) | Fastest (cluster/role/ms) |
|----|-----------|--------------------------|--------------------------|
| 1 | 74478.6 | c4 / secondary / 74480.5 | c89 / secondary / 1.8 |
| 11 | 4693.4 | c94 / primary / 4695.5 | c62 / primary / 2.2 |
| 12 | 4252.4 | c251 / primary / 4252.9 | c213 / primary / 0.6 |
| 13 | 4111.3 | c51 / primary / 4112.1 | c67 / secondary / 0.8 |
| 14 | 3206.3 | c226 / primary / 3206.6 | c11 / primary / 0.4 |
| 15 | 3106.7 | c52 / primary / 3109.0 | c65 / secondary / 2.3 |
| 16 | 2591.8 | c52 / secondary / 2594.1 | c62 / secondary / 2.3 |
| 18 | 2193.0 | c213 / primary / 2193.9 | c210 / primary / 0.8 |
| 19 | 1947.1 | c100 / primary / 1947.8 | c11 / primary / 0.7 |
| 20 | 1882.7 | c227 / primary / 1882.9 | c38 / primary / 0.2 |
| 21 | 1866.0 | c236 / secondary / 1874.7 | c210 / secondary / 8.8 |
| 22 | 1701.6 | c92 / secondary / 1703.4 | c223 / secondary / 1.7 |
| 23 | 1642.1 | c1 / primary / 1645.3 | c70 / primary / 3.2 |
| 24 | 1385.6 | c52 / primary / 1387.9 | c11 / secondary / 2.3 |
| 25 | 1377.1 | c26 / secondary / 1377.8 | c94 / secondary / 0.6 |
| 26 | 1210.7 | c9 / secondary / 1214.0 | c210 / secondary / 3.2 |
| 27 | 1118.2 | c256 / secondary / 1119.2 | c62 / secondary / 1.1 |
| 28 | 1001.5 | c229 / primary / 1004.3 | c11 / secondary / 2.8 |
| 29 | 978.5 | c92 / secondary / 981.4 | c210 / secondary / 2.9 |
| 30 | 915.5 | c94 / primary / 922.1 | c62 / primary / 6.6 |
| 31 | 870.9 | c44 / primary / 871.1 | c17 / report / 0.2 |
| 32 | 802.2 | c211 / primary / 807.1 | c202 / primary / 4.9 |
| 33 | 748.9 | c5 / primary / 754.3 | c60 / primary / 5.4 |
| 34 | 735.0 | c49 / secondary / 738.9 | c62 / primary / 3.9 |
| 35 | 649.8 | c90 / secondary / 651.5 | c24 / secondary / 1.8 |
| 36 | 638.7 | c49 / secondary / 643.4 | c70 / secondary / 4.7 |
| 37 | 635.4 | c211 / primary / 640.5 | c202 / primary / 5.1 |
| 38 | 599.2 | c21 / primary / 599.7 | c17 / secondary / 0.5 |
| 39 | 574.3 | c12 / secondary / 578.0 | c62 / primary / 3.7 |
| 40 | 570.5 | c1 / primary / 575.7 | c67 / primary / 5.2 |
| 41 | 559.7 | c213 / primary / 566.1 | c66 / primary / 6.4 |
| 42 | 547.1 | c95 / primary / 549.1 | c66 / primary / 2.0 |
| 43 | 491.3 | c4 / secondary / 494.7 | c210 / secondary / 3.3 |
| 44 | 457.4 | c90 / primary / 457.8 | c64 / primary / 0.4 |
| 45 | 456.6 | c100 / report / 475.8 | c35 / report / 19.2 |
| 46 | 454.3 | c85 / secondary / 455.5 | c65 / secondary / 1.2 |
| 47 | 439.2 | c205 / secondary / 441.4 | c66 / secondary / 2.1 |
| 48 | 419.5 | c51 / secondary / 420.0 | c70 / secondary / 0.5 |
| 49 | 391.6 | c63 / secondary / 391.8 | c7 / secondary / 0.2 |
| 50 | 378.7 | c223 / secondary / 379.8 | c67 / secondary / 1.1 |
| 51 | 372.7 | c5 / primary / 375.9 | c66 / primary / 3.3 |
| 52 | 356.5 | c9 / primary / 357.0 | c17 / report / 0.5 |
| 53 | 325.9 | c100 / secondary / 326.9 | c70 / primary / 1.0 |
| 54 | 291.6 | c94 / secondary / 292.3 | c11 / secondary / 0.6 |
| 55 | 274.9 | c97 / secondary / 277.7 | c64 / secondary / 2.8 |
| 56 | 262.5 | c94 / secondary / 272.6 | c65 / secondary / 10.1 |
| 57 | 260.6 | c46 / primary / 261.0 | c17 / primary / 0.4 |
| 58 | 223.5 | c9 / primary / 225.4 | c11 / secondary / 1.9 |
| 59 | 217.8 | c40 / primary / 233.0 | c210 / primary / 15.2 |
| 60 | 214.0 | c25 / secondary / 215.8 | c57 / secondary / 1.7 |
| 61 | 195.6 | c201 / primary / 198.1 | c11 / primary / 2.5 |
| 62 | 182.0 | c32 / primary / 190.0 | c83 / primary / 8.0 |
| 63 | 181.3 | c63 / primary / 181.9 | c11 / primary / 0.6 |
| 64 | 175.3 | c201 / primary / 176.2 | c65 / primary / 0.9 |
| 65 | 164.2 | c3 / primary / 165.3 | c89 / primary / 1.0 |
| 66 | 159.9 | c43 / primary / 160.4 | c237 / primary / 0.5 |
| 67 | 143.8 | c211 / primary / 144.4 | c17 / primary / 0.7 |
| 68 | 139.3 | c1 / primary / 143.1 | c238 / primary / 3.8 |
| 69 | 127.3 | c80 / secondary / 185.4 | c204 / secondary / 58.1 |
| 70 | 125.5 | c21 / primary / 126.0 | c213 / primary / 0.4 |
| 71 | 113.6 | c207 / secondary / 114.8 | c209 / secondary / 1.2 |
| 72 | 108.3 | c223 / secondary / 110.2 | c202 / secondary / 1.8 |
| 73 | 105.2 | c207 / primary / 108.6 | c214 / primary / 3.4 |
| 74 | 95.6 | c94 / secondary / 96.7 | c70 / secondary / 1.1 |
| 75 | 93.4 | c207 / primary / 94.7 | c52 / primary / 1.3 |
| 76 | 91.9 | c94 / secondary / 92.9 | c210 / secondary / 0.9 |
| 77 | 75.0 | c31 / secondary / 88.2 | c96 / secondary / 13.2 |
| 78 | 74.1 | c251 / primary / 76.9 | c243 / primary / 2.8 |
| 79 | 73.3 | c47 / secondary / 158.4 | c38 / secondary / 85.1 |
| 80 | 72.5 | c29 / primary / 72.9 | c210 / primary / 0.5 |
| 81 | 71.2 | c96 / secondary / 80.0 | c53 / secondary / 8.8 |
| 82 | 68.4 | c230 / secondary / 68.5 | c237 / primary / 0.1 |
| 83 | 67.6 | c204 / secondary / 72.8 | c238 / secondary / 5.2 |
| 84 | 48.2 | c50 / secondary / 50.4 | c63 / secondary / 2.3 |
| 85 | 43.8 | c50 / secondary / 45.4 | c2 / secondary / 1.6 |
| 86 | 39.6 | c229 / secondary / 164.8 | c80 / secondary / 125.2 |
| 87 | 37.2 | c97 / primary / 38.6 | c1 / primary / 1.4 |
| 88 | 36.5 | c97 / primary / 38.9 | c60 / primary / 2.4 |
| 89 | 0.0 | c90 / primary / 8.3 | c90 / primary / 8.3 |
| 90 | 0.0 | c85 / secondary / 6097.0 | c85 / secondary / 6097.0 |
| 91 | 0.0 | c57 / primary / 145.6 | c57 / primary / 145.6 |
| 92 | 0.0 | c211 / primary / 50.5 | c211 / primary / 50.5 |
| 93 | 0.0 | c85 / secondary / 7188.9 | c85 / secondary / 7188.9 |
| 94 | 0.0 | c246 / primary / 3.3 | c246 / primary / 3.3 |
| 95 | 0.0 | c246 / primary / 6.1 | c246 / primary / 6.1 |
| 96 | 0.0 | c97 / report / 693.0 | c97 / report / 693.0 |
| 97 | 0.0 | c97 / report / 714.0 | c97 / report / 714.0 |
| 98 | 0.0 | c244 / secondary / 129.9 | c244 / secondary / 129.9 |
| 99 | 0.0 | c35 / secondary / 47.4 | c35 / secondary / 47.4 |
| 100 | 0.0 | c97 / report / 225.8 | c97 / report / 225.8 |
