# Day 36: 1907. Count Salary Categories

**Difficulty:** Medium
**Topic:** Advanced Select and Joins
**Platform:** LeetCode (SQL 50)
**Result:** Accepted, 12/12 testcases passed (Runtime 1418 ms, beats 98.93%)

---

## Problem

Table: `Accounts`

| Column Name | Type |
|-------------|------|
| account_id  | int  |
| income      | int  |

`account_id` is the primary key. Each row holds the monthly income of one bank account.

Count the number of accounts in each salary category:

| Category | Condition |
|----------|-----------|
| Low Salary | income strictly less than 20000 |
| Average Salary | income in the inclusive range [20000, 50000] |
| High Salary | income strictly greater than 50000 |

The result must contain **all three categories**. If a category has no accounts, return `0` for it. Return the result in any order.

### Example

Input:

| account_id | income |
|------------|--------|
| 3 | 108939 |
| 2 | 12747 |
| 8 | 87709 |
| 6 | 91796 |

Output:

| category | accounts_count |
|----------|----------------|
| Low Salary | 1 |
| Average Salary | 0 |
| High Salary | 3 |

---

## Key Idea

The catch is that **Average Salary has no accounts, but its row must still appear with 0**.

If we derive the category from the data and use `GROUP BY`, a category with no matching rows never shows up in the output. `GROUP BY` only reports groups that exist in the data.

So instead we write **one small query per category**, each with its own fixed label, and stack them with `UNION ALL`. `COUNT(*)` returns `0` when nothing matches, so empty categories still produce a row.

```
Low query  +  Average query  +  High query   -->   one table with 3 rows
```

---

## Solution

```sql
SELECT 'Low Salary' AS category, COUNT(*) AS accounts_count
FROM Accounts
WHERE income < 20000

UNION ALL

SELECT 'Average Salary', COUNT(*)
FROM Accounts
WHERE income BETWEEN 20000 AND 50000

UNION ALL

SELECT 'High Salary', COUNT(*)
FROM Accounts
WHERE income > 50000;
```

---

## Step by Step

### Step 1: Low Salary

```sql
SELECT 'Low Salary' AS category, COUNT(*) AS accounts_count
FROM Accounts
WHERE income < 20000
```

- `'Low Salary' AS category` writes a fixed label into the output. It is not a table column.
- `COUNT(*) AS accounts_count` counts the matching rows.
- `income < 20000` is strict, so 20000 itself is not Low.

### Step 2: Average Salary

```sql
SELECT 'Average Salary', COUNT(*)
FROM Accounts
WHERE income BETWEEN 20000 AND 50000
```

- `BETWEEN a AND b` means `a <= income <= b`, so both 20000 and 50000 count as Average.
- Column names are not repeated here, because `UNION ALL` uses the names from the first query.

### Step 3: High Salary

```sql
SELECT 'High Salary', COUNT(*)
FROM Accounts
WHERE income > 50000
```

- `income > 50000` is strict, so 50000 itself is not High.

### Step 4: UNION ALL

`UNION ALL` places the result of one `SELECT` below the other and keeps every row. The final table has 3 rows.

| category | accounts_count |
|----------|----------------|
| Low Salary | 1 |
| Average Salary | 0 |
| High Salary | 3 |

---

## Boundary Values

| income | Category |
|--------|----------|
| 19999 | Low Salary |
| 20000 | Average Salary |
| 50000 | Average Salary |
| 50001 | High Salary |

```
Low        |  Average (both ends included)  |  High
<  20000   |  20000 ... 50000               |  > 50000
```

If `BETWEEN` were replaced with `> 20000 AND < 50000`, accounts with income exactly 20000 or exactly 50000 would fall into **no category** and disappear from every count.

---

## Why Not GROUP BY?

| Approach | Problem |
|----------|---------|
| `GROUP BY` on a computed category | A category with zero accounts produces no group, so its row is missing |
| Three queries + `UNION ALL` | Every category row is written by hand, and `COUNT(*)` gives 0 on empty |

---

## UNION vs UNION ALL

| | Behaviour |
|---|---|
| `UNION` | Joins results and removes duplicate rows (extra work) |
| `UNION ALL` | Joins results and keeps every row (faster) |

The three rows here always have different labels, so there are no duplicates. `UNION ALL` is the right choice.

---

## Mistakes and Learnings

- **Mixed up the direction while explaining.** The code was correct (`< 20000` for Low, `> 50000` for High), but in words I said it the wrong way round. Memory trick: **Low means small, so use `<`. High means big, so use `>`.**
- `BETWEEN` includes both ends. Low and High use strict comparisons.
- The reason for not using `GROUP BY` is the main lesson: when a result must include empty categories, build the categories yourself.

---

## Pattern to Remember

**Fixed labels + one query per label + `UNION ALL` = a row for every category, even empty ones.**

---

## Next Problem

Subqueries section: **1978. Employees Whose Manager Left the Company**