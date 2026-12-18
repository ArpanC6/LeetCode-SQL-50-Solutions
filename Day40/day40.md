# Day 40: 1321. Restaurant Growth

**Difficulty:** Medium
**Topic:** Subqueries (CTE, window functions)
**Status:** Accepted (14/14 test cases, 281 ms, beats 98.09%)

---

## Problem

Table `Customer` stores restaurant visits.

| Column | Type |
|---|---|
| customer_id | int |
| name | varchar |
| visited_on | date |
| amount | int |

`(customer_id, visited_on)` is the primary key. There is at least one customer every day.

Compute the moving average of the amount paid over a seven-day window (the current day plus the 6 days before it). Round `average_amount` to two decimal places. Return the result ordered by `visited_on` ascending.

### Example

| visited_on | amount | average_amount |
|---|---|---|
| 2019-01-07 | 860 | 122.86 |
| 2019-01-08 | 840 | 120.00 |
| 2019-01-09 | 840 | 120.00 |
| 2019-01-10 | 1000 | 142.86 |

---

## Approach

1. **One row per day.** Several customers can visit on the same day (for example 2019-01-10 has 130 + 150). Group by `visited_on` and sum `amount` so each day becomes one row.
2. **Seven-day moving sum.** Use `SUM(total) OVER (ORDER BY visited_on ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)`. Each row now holds the sum of itself and the 6 rows before it.
3. **Drop the incomplete windows.** The first 6 days do not have 6 earlier days, so they must not appear in the output. Filter with `visited_on >= MIN(visited_on) + INTERVAL 6 DAY`.
4. **Average.** Divide the moving sum by 7 and round to 2 decimals.

### Why the filter goes in the outer query

`WHERE` runs before the window function is calculated. If the filter were placed inside the `daily` CTE, the first 6 days would be removed before the window sum, so 2019-01-07 would show 150 instead of 860. The filter must be applied after the window sum, in the outer query.

---

## Solution

```sql
WITH daily AS (
    SELECT visited_on, SUM(amount) AS total
    FROM Customer
    GROUP BY visited_on
),
windowed AS (
    SELECT visited_on,
           SUM(total) OVER (
               ORDER BY visited_on
               ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
           ) AS amount
    FROM daily
)
SELECT visited_on,
       amount,
       ROUND(amount / 7, 2) AS average_amount
FROM windowed
WHERE visited_on >= (SELECT MIN(visited_on) FROM Customer) + INTERVAL 6 DAY
ORDER BY visited_on;
```

---

## Walkthrough

After the `daily` CTE:

| visited_on | total |
|---|---|
| 2019-01-01 | 100 |
| 2019-01-02 | 110 |
| 2019-01-03 | 120 |
| 2019-01-04 | 130 |
| 2019-01-05 | 110 |
| 2019-01-06 | 140 |
| 2019-01-07 | 150 |
| 2019-01-08 | 80 |
| 2019-01-09 | 110 |
| 2019-01-10 | 280 |

After the `windowed` CTE:

| visited_on | amount | Rows included |
|---|---|---|
| 2019-01-01 | 100 | 1 |
| 2019-01-02 | 210 | 1 to 2 |
| 2019-01-03 | 330 | 1 to 3 |
| 2019-01-04 | 460 | 1 to 4 |
| 2019-01-05 | 570 | 1 to 5 |
| 2019-01-06 | 710 | 1 to 6 |
| 2019-01-07 | 860 | 1 to 7 |
| 2019-01-08 | 840 | 2 to 8 |
| 2019-01-09 | 840 | 3 to 9 |
| 2019-01-10 | 1000 | 4 to 10 |

After the `WHERE` filter (from 2019-01-07 onward) and the average, the output matches the expected result.

### How the window slides

When the window moves one row to the right, the oldest day leaves and the newest day enters:

```
1  [2  3  4  5  6  7  8]  9  10     2 to 8
1   2 [3  4  5  6  7  8  9] 10      3 to 9
1   2  3 [4  5  6  7  8  9  10]     4 to 10
```

---

## Key Concepts

| Concept | Purpose |
|---|---|
| `WITH ... AS` (CTE) | Name a query so the next query can build on it |
| `GROUP BY` + `SUM` | Collapse several rows of one day into one row |
| `SUM() OVER (...)` | Aggregate across neighbouring rows without collapsing them |
| `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` | A 7-row sliding window |
| Outer `WHERE` | Filter after the window is calculated |
| `ROUND(x, 2)` | Two decimal places |

---

## Common Mistakes

| Mistake | Why it is wrong |
|---|---|
| `GROUP BY customer_id` | Groups per customer, not per day |
| `SELECT amount` without `SUM` | Several rows on the same day are not added together |
| Filtering the first 6 days inside the CTE | Removes rows before the window is computed, so the first window is wrong |
| Skipping the daily `GROUP BY` | A day with two customers would count as two rows in the window |

### Note on `ROWS` vs `RANGE`

`ROWS BETWEEN 6 PRECEDING` counts 6 rows, not 6 calendar days. It is safe here because the problem guarantees at least one customer every day, so one row equals one day. If days could be missing, use `RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW`.

---

## Interview Explanation

First I group the table by `visited_on` and sum `amount`, so each day is a single row. Then I use `SUM() OVER` with `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` to get the seven-day moving sum. The first 6 days do not have a full window, so I remove them in the outer query with a `WHERE`, after the window is calculated. Finally I divide by 7 and round to 2 decimals.

---

## Complexity

- Time: O(n log n), dominated by the sort for `GROUP BY` and `ORDER BY`.
- Space: O(n) for the daily totals.