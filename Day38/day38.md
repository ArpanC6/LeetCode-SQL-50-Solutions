# Day 38: 626. Exchange Seats

**Date:** December 10, 2026
**Difficulty:** Medium
**Topic:** Subqueries
**Study plan:** LeetCode SQL 50

## Problem

Table `Seat` has two columns: `id` and `student`. IDs start at 1 and increase continuously.

Swap the seat IDs of every two consecutive students. If the number of students is odd, the last student keeps the same seat. Return the result ordered by `id`.

## Approach

Students do not need to be moved. Only a new `id` is calculated for each row, and the result is sorted by it.

| Condition | New id |
|---|---|
| Odd `id` and last seat | `id` |
| Odd `id` | `id + 1` |
| Even `id` | `id - 1` |

The last-seat condition must come first, because the last seat is also odd.

## Solution

```sql
SELECT
    CASE
        WHEN id % 2 = 1 AND id = (SELECT COUNT(*) FROM Seat) THEN id
        WHEN id % 2 = 1 THEN id + 1
        ELSE id - 1
    END AS id,
    student
FROM Seat
ORDER BY id;
```

## Example

| Old id | Student | New id |
|---|---|---|
| 1 | Abbot | 2 |
| 2 | Doris | 1 |
| 3 | Emerson | 4 |
| 4 | Green | 3 |
| 5 | Jeames | 5 |

## What I learned

- `CASE WHEN` returns different values based on conditions.
- `id % 2` tells whether a number is odd (1) or even (0).
- `COUNT(*)` in a subquery gives the last seat ID, because IDs are continuous from 1.
- `ORDER BY id` sorts by the new `id` given in `AS id`.

## Result

- **Status:** Accepted (14/14 test cases)
- **Runtime:** 437 ms (beats 38.67%)