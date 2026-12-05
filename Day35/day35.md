# Day 35: 1204. Last Person to Fit in the Bus

**Difficulty:** Medium  
**Topic:** Advanced Select and Joins  
**Result:** Accepted, 29/29 test cases, 1080 ms, beats 40.59%

## Problem Statement

People board a bus one at a time in the order given by `turn`. The bus can carry at most 1000 kg. Find the `person_name` of the last person who can board without exceeding the limit.

**Table: `Queue`** (`person_id`, `person_name`, `weight`, `turn`)

## Real-Life Analogy

Think of a conductor at the bus door with a notebook. As each person steps in, the conductor adds their weight to the total. The last person who gets in while the total is still 1000 kg or less is the answer.

## Example Walkthrough

| turn | person_name | weight | total_weight | Boards? |
|---|---|---|---|---|
| 1 | Alice | 250 | 250 | Yes |
| 2 | Alex | 350 | 600 | Yes |
| 3 | John Cena | 400 | 1000 | Yes (last) |
| 4 | Marie | 200 | 1200 | No |
| 5 | Bob | 175 | 1375 | No |
| 6 | Winston | 500 | 1875 | No |

**Output:** `John Cena`

## Solution

```sql
SELECT person_name
FROM (
    SELECT person_name, turn,
    SUM(weight) OVER (ORDER BY turn) AS total_weight
    FROM Queue
) t
WHERE total_weight <= 1000
ORDER BY turn DESC
LIMIT 1;
```

## Step-by-Step Build

1. **Running total:** `SUM(weight) OVER (ORDER BY turn)` adds the weights in boarding order and keeps every row.
2. **Subquery `t`:** wrapping it lets the outer query filter on `total_weight`.
3. **Filter:** `WHERE total_weight <= 1000` keeps only the people who fit.
4. **Reverse order:** `ORDER BY turn DESC` puts the last boarder on top.
5. **Pick one:** `LIMIT 1` takes that row, and only `person_name` is selected.

## Common Mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Typing `total_wight` | Unknown column error | Spell it `total_weight` |
| Using `>= 1000` | Keeps the wrong rows | Use `<= 1000` |
| Stopping after `WHERE` | Returns every person who fits | Add `ORDER BY turn DESC LIMIT 1` |
| Leaving out `DESC` | Returns the first person (Alice) | Sort descending |

## Key Takeaway

Running total, filter by the limit, sort in reverse, take the first row.