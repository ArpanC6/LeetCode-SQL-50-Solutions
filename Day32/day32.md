# Day 32: 610. Triangle Judgement

| Difficulty | Status | Testcases | Runtime | Beats | Date |
|---|---|---|---|---|---|
| Easy | Accepted | 11/11 | 227 ms | 99.34% | 29/11/2026 |

**Link:** [LeetCode 610](https://leetcode.com/problems/triangle-judgement/)

---

## 1. What is the problem?

Each row has the lengths of **three line segments**. For every row, report whether they can form a triangle: `Yes` or `No`.

Output columns: `x`, `y`, `z`, `triangle`

## 2. Table

`Triangle`

| Column | Type | Meaning |
|---|---|---|
| `x` | int | first length |
| `y` | int | second length |
| `z` | int | third length |

`(x, y, z)` is the primary key.

## 3. Example

**Input**

| x | y | z |
|---|---|---|
| 13 | 15 | 30 |
| 10 | 20 | 15 |

**Output**

| x | y | z | triangle |
|---|---|---|---|
| 13 | 15 | 30 | No |
| 10 | 20 | 15 | Yes |

## 4. Idea

Three lengths form a triangle only if the sum of **any two sides is greater than the third side**. All three checks must pass.

| Check | (13, 15, 30) | (10, 20, 15) |
|---|---|---|
| `x + y > z` | 28 > 30, false | 30 > 15, true |
| `x + z > y` | 43 > 15, true | 25 > 20, true |
| `y + z > x` | 45 > 13, true | 35 > 10, true |
| **Result** | **No** | **Yes** |

> If the sum is **equal** to the third side, for example (5, 5, 10), it is a straight line, not a triangle. So use `>`, not `>=`.

## 5. Final Solution

```sql
SELECT x, y, z,
    CASE
        WHEN x + y > z AND x + z > y AND y + z > x THEN 'Yes'
        ELSE 'No'
    END AS triangle
FROM Triangle;
```

## 6. Line by line

| Line | What it does |
|---|---|
| `SELECT x, y, z,` | shows the three columns; the last comma adds one more column |
| `CASE` | starts the condition |
| `WHEN ... THEN 'Yes'` | if all three checks are true, give `Yes` |
| `ELSE 'No'` | otherwise give `No` |
| `END AS triangle` | ends the condition and names the new column |
| `FROM Triangle;` | reads from the `Triangle` table |

## 7. `CASE` is like if-else

```
if (x + y > z && x + z > y && y + z > x)
    "Yes"
else
    "No"
```

## 8. Common Mistakes

| Mistake | What happens |
|---|---|
| No comma after `z` (before `CASE`) | syntax error |
| Writing only `SELECT CASE ...` | `x`, `y`, `z` are missing, Wrong Answer |
| `z AS triangle` | `z` is renamed to `triangle` |
| Two queries in the editor without `;` between them | syntax error |
| Using `OR` instead of `AND` | (13, 15, 30) wrongly gives `Yes` |
| Using `>=` instead of `>` | a straight line is counted as a triangle |
| Leaving out `ELSE 'No'` | failing rows show `NULL` |
| Writing `'YES'` | output should be `Yes` |
| Writing `Traingle` | the table name is `Triangle` |

## 9. What I learned

- **`CASE`:** builds a value based on a condition
- **`AS`:** gives a name to a column
- **`AND` vs `OR`:** `AND` needs every condition to be true, `OR` needs at least one
- **`SELECT`:** only the columns listed here appear in the output
- **No `WHERE` needed:** every row must be shown

## 10. How to say it in an interview

> "For every row, I used `CASE` to check that the sum of any two sides is greater than the third. If all three checks pass, I return `Yes`, otherwise `No`."

## 11. Revision (answer yourself)

1. Why do we use `AND` and not `OR`?
2. What is the result for (3, 4, 5) and (1, 2, 5)?
3. What happens if `ELSE 'No'` is removed?