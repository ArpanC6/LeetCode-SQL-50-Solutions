# Day 33: 180. Consecutive Numbers

**Difficulty:** Medium
**Topic:** Self Join
**Date:** 30/11/2026

## Problem

Table `Logs`:

| Column | Type    |
|--------|---------|
| id     | int     |
| num    | varchar |

`id` is the primary key and an autoincrement column starting from 1.

Find all numbers that appear at least three times consecutively. The output column is `ConsecutiveNums`.

## Example

Input:

| id | num |
|----|-----|
| 1  | 1   |
| 2  | 1   |
| 3  | 1   |
| 4  | 2   |
| 5  | 1   |
| 6  | 2   |
| 7  | 2   |

Output:

| ConsecutiveNums |
|-----------------|
| 1               |

## Approach

1. Take three copies of `Logs`: `a`, `b` and `c`.
2. Line up three consecutive rows: `b.id = a.id + 1` and `c.id = a.id + 2`.
3. Keep only the groups where all three `num` values are the same.
4. Print the number once using `DISTINCT`.

## Solution

```sql
SELECT DISTINCT a.num AS ConsecutiveNums
FROM Logs a
JOIN Logs b ON b.id = a.id + 1
JOIN Logs c ON c.id = a.id + 2
WHERE a.num = b.num
  AND b.num = c.num;
```

## Line by Line

| Line | Meaning |
|------|---------|
| `FROM Logs a` | First row of the group |
| `JOIN Logs b ON b.id = a.id + 1` | The row right after `a` |
| `JOIN Logs c ON c.id = a.id + 2` | The row two places after `a` |
| `WHERE a.num = b.num AND b.num = c.num` | All three numbers match |
| `SELECT DISTINCT a.num` | Show each matching number only once |

## Dry Run

| a.id | b.id | c.id | nums    | Kept? |
|------|------|------|---------|-------|
| 1    | 2    | 3    | 1, 1, 1 | Yes   |
| 2    | 3    | 4    | 1, 1, 2 | No    |
| 3    | 4    | 5    | 1, 2, 1 | No    |
| 4    | 5    | 6    | 2, 1, 2 | No    |
| 5    | 6    | 7    | 1, 2, 2 | No    |

Rows with `a.id` 6 or 7 have no third row, so the inner join drops them.

## Key Points

- **Self join:** the same table is used more than once with different aliases.
- **Why no `a.num = c.num`:** if `a = b` and `b = c`, then `a = c`.
- **Why `DISTINCT`:** five 1s in a row make three matching groups, so 1 would appear three times without it.
- **Assumption:** this method relies on consecutive rows having ids that differ by exactly 1. If ids had gaps, the rows would need to be numbered first (for example with `ROW_NUMBER()`).

## Interview Explanation

"I joined the table with itself twice to place three consecutive ids in one row. Then I kept the rows where all three numbers are equal, and used DISTINCT so each number appears only once."

## Result

- **Status:** Accepted
- **Testcases:** 23 / 23
- **Runtime:** 507 ms
- **Beats:** 88.05%