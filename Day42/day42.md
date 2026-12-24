# Day 42: 585. Investments in 2016

**Difficulty:** Medium
**Topic:** Subqueries
**Platform:** LeetCode (SQL 50)
**Status:** Accepted, 24 / 24 test cases passed

---

## Problem

Table: `Insurance`

| Column Name | Type  |
|-------------|-------|
| pid         | int   |
| tiv_2015    | float |
| tiv_2016    | float |
| lat         | float |
| lon         | float |

`pid` is the primary key. Each row is one policy. `lat` and `lon` are never NULL.

Report the sum of `tiv_2016` for all policyholders who:

1. have the same `tiv_2015` value as one or more other policyholders, and
2. are not located in the same city as any other policyholder (the `(lat, lon)` pair must be unique).

Round the result to two decimal places.

---

## Example

| pid | tiv_2015 | tiv_2016 | lat | lon |
|-----|----------|----------|-----|-----|
| 1   | 10       | 5        | 10  | 10  |
| 2   | 20       | 20       | 20  | 20  |
| 3   | 10       | 30       | 20  | 20  |
| 4   | 10       | 40       | 40  | 40  |

**Condition 1: `tiv_2015` shared with someone else**

| tiv_2015 | pids    | count | pass |
|----------|---------|-------|------|
| 10       | 1, 3, 4 | 3     | yes  |
| 20       | 2       | 1     | no   |

**Condition 2: `(lat, lon)` is unique**

| (lat, lon) | pids | count | pass |
|------------|------|-------|------|
| (10, 10)   | 1    | 1     | yes  |
| (20, 20)   | 2, 3 | 2     | no   |
| (40, 40)   | 4    | 1     | yes  |

**Both conditions**

| pid | Condition 1 | Condition 2 | Both | tiv_2016 |
|-----|-------------|-------------|------|----------|
| 1   | yes         | yes         | yes  | 5        |
| 2   | no          | no          | no   |          |
| 3   | yes         | no          | no   |          |
| 4   | yes         | yes         | yes  | 40       |

Answer: 5 + 40 = **45.00**

---

## Approach

Both conditions are "group and count" questions.

| Condition | Group by | Keep groups where |
|-----------|----------|-------------------|
| 1 | `tiv_2015` | count is greater than 1 |
| 2 | `lat, lon` | count is exactly 1 |

Keep only the rows that pass both, then `SUM(tiv_2016)` and `ROUND` to 2 decimals.

Two ways to do it:

- **Solution 1:** window functions put the group counts next to every row, then filter.
- **Solution 2:** `IN` subqueries with `GROUP BY ... HAVING` build the allowed values, then filter the main table.

---

## Solution 1: Window Functions

```sql
SELECT ROUND(SUM(tiv_2016), 2) AS tiv_2016
FROM (
    SELECT
        tiv_2016,
        COUNT(*) OVER (PARTITION BY tiv_2015) AS same_tiv,
        COUNT(*) OVER (PARTITION BY lat, lon) AS same_city
    FROM Insurance
) t
WHERE same_tiv > 1
  AND same_city = 1;
```

**Result:** Accepted, 24 / 24 test cases, runtime 534 ms (beats 77.76%)

| Part | What it does |
|------|--------------|
| `COUNT(*) OVER (PARTITION BY tiv_2015)` | adds a column with the size of each row's `tiv_2015` group, without removing rows |
| `COUNT(*) OVER (PARTITION BY lat, lon)` | adds a column with the size of each row's city group |
| `WHERE same_tiv > 1` | condition 1 |
| `AND same_city = 1` | condition 2 |
| `SUM(tiv_2016)` | adds up the rows that pass |
| `ROUND(..., 2)` | two decimal places |

---

## Solution 2: IN Subqueries

```sql
SELECT ROUND(SUM(tiv_2016), 2) AS tiv_2016
FROM Insurance
WHERE tiv_2015 IN (
        SELECT tiv_2015
        FROM Insurance
        GROUP BY tiv_2015
        HAVING COUNT(*) > 1
      )
  AND (lat, lon) IN (
        SELECT lat, lon
        FROM Insurance
        GROUP BY lat, lon
        HAVING COUNT(*) = 1
      );
```

**Result:** Accepted, 24 / 24 test cases, runtime 511 ms (beats 85.85%)

| Part | What it does |
|------|--------------|
| first subquery | all `tiv_2015` values that appear more than once |
| second subquery | all `(lat, lon)` pairs that appear exactly once |
| `tiv_2015 IN (...)` | keeps rows whose `tiv_2015` is shared |
| `(lat, lon) IN (...)` | keeps rows whose city is unique |

---

## Key Learnings

| Concept | Meaning |
|---------|---------|
| `WHERE` vs `HAVING` | `WHERE` filters rows before grouping. `HAVING` filters groups after grouping, so `COUNT(*) > 1` belongs in `HAVING`. |
| `COUNT(*) OVER (PARTITION BY ...)` | Group-style count that keeps every row, with the count as an extra column. |
| `GROUP BY lat, lon` | Two columns together form one group. Grouping by `lat` alone is wrong, because two different cities can share a latitude. |
| Row `IN` subquery | `(lat, lon) IN (SELECT lat, lon ...)` compares a pair of columns at once. |
| `ROUND(x, 2)` | Rounds to 2 decimal places. |

## Common Mistakes

- Using `GROUP BY lat` only. Both `lat` and `lon` are needed.
- Writing `WHERE COUNT(*) > 1`. Aggregates are not allowed in `WHERE`, use `HAVING`.
- Using `> 1` for the city condition. It must be exactly `1`, so the city is unique.
- Forgetting `ROUND(..., 2)`.

## Edge Case

If no row passes both conditions, `SUM` returns `NULL`, not 0.

---

## Pattern

**Filter rows by the size of their group.** Count how many rows share a value, then keep rows where that count is greater than 1 (shared) or equal to 1 (unique).

## Progress

Day 42 / 50 (84%). Subqueries: 6 / 7. Next: **185. Department Top Three Salaries** (Hard).