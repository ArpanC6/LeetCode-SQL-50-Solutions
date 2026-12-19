# Day 41: 602. Friend Requests II: Who Has the Most Friends

**Difficulty:** Medium
**Topic:** Subqueries
**Concepts:** `UNION ALL`, CTE (`WITH`), `GROUP BY`, `COUNT(*)`, `ORDER BY ... DESC`, `LIMIT`

---

## Problem

Table: `RequestAccepted`

| Column Name  | Type |
|--------------|------|
| requester_id | int  |
| accepter_id  | int  |
| accept_date  | date |

`(requester_id, accepter_id)` is the primary key.

Each row means `requester_id` sent a friend request to `accepter_id`, and it was accepted on `accept_date`.

Write a solution to find the person with the most friends, and the number of friends they have. Only one person has the most friends in the test cases.

**Follow-up:** In the real world, several people could share the highest count. Can you return all of them?

### Example

Input:

| requester_id | accepter_id | accept_date |
|--------------|-------------|-------------|
| 1            | 2           | 2016/06/03  |
| 1            | 3           | 2016/06/08  |
| 2            | 3           | 2016/06/08  |
| 3            | 4           | 2016/06/09  |

Output:

| id | num |
|----|-----|
| 3  | 3   |

Person 3 is friends with 1, 2 and 4, so they have 3 friends, the most of anyone.

---

## Approach

The key idea: **friendship works in both directions.** If 1 sent a request to 2 and it was accepted, then 1 is a friend of 2 **and** 2 is a friend of 1.

So a person can appear in either column:

- as `requester_id` (they sent the request)
- as `accepter_id` (they accepted the request)

Counting only one column misses half of the friendships.

1. Stack both columns into one single-column list of ids (`UNION ALL`). Every row of the original table now contributes two ids, one per person.
2. Group by `id` and count the rows. The count is the number of friends.
3. Sort by the count, largest first, and keep the top row.

---

## Solution

```sql
WITH all_ids AS (
    SELECT requester_id AS id FROM RequestAccepted
    UNION ALL
    SELECT accepter_id AS id FROM RequestAccepted
)
SELECT id, COUNT(*) AS num
FROM all_ids
GROUP BY id
ORDER BY num DESC
LIMIT 1;
```

---

## Walkthrough

### Step 1: Stack both columns (`all_ids`)

Requester column:

| id |
|----|
| 1  |
| 1  |
| 2  |
| 3  |

Accepter column:

| id |
|----|
| 2  |
| 3  |
| 3  |
| 4  |

After `UNION ALL` (8 rows, 4 + 4):

| id |
|----|
| 1  |
| 1  |
| 2  |
| 3  |
| 2  |
| 3  |
| 3  |
| 4  |

### Step 2: Group and count

| id | num |
|----|-----|
| 1  | 2   |
| 2  | 2   |
| 3  | 3   |
| 4  | 1   |

### Step 3: Sort and keep one row

`ORDER BY num DESC` puts the biggest count first, and `LIMIT 1` keeps only that row.

| id | num |
|----|-----|
| 3  | 3   |

---

## Key Concepts

| Concept | What it does |
|---------|--------------|
| `UNION ALL` | Stacks two result sets and keeps every row, including duplicates |
| `WITH ... AS` (CTE) | Gives a query a name so it can be reused below |
| `GROUP BY id` | Puts all rows of the same person into one group |
| `COUNT(*)` | Counts the rows in each group |
| `ORDER BY num DESC` | Sorts from largest to smallest |
| `LIMIT 1` | Keeps only the first row after sorting |

`COUNT(*)` counts rows, while `SUM(amount)` (Day 40) adds up values.

---

## Common Mistakes

1. **Counting only `requester_id`.** Friendship goes both ways, so person 3 would get 1 friend instead of 3.
2. **Using `UNION` instead of `UNION ALL`.** `UNION` removes duplicates, so every id would appear once and every count would be 1. Here the duplicates are exactly what we want to count.
3. **Using `ORDER BY num ASC`.** That returns the person with the fewest friends.

---

## Follow-up: Ties

`LIMIT 1` returns only one person even if several share the top count. To return all of them:

```sql
WITH all_ids AS (
    SELECT requester_id AS id FROM RequestAccepted
    UNION ALL
    SELECT accepter_id AS id FROM RequestAccepted
),
counts AS (
    SELECT id, COUNT(*) AS num
    FROM all_ids
    GROUP BY id
)
SELECT id, num
FROM counts
WHERE num = (SELECT MAX(num) FROM counts);
```

`MAX(num)` finds the highest count, and `WHERE num = ...` keeps everyone who has it.

---

## Interview Explanation

"Friendship is mutual, so a person can appear as the requester or the accepter. I first combine both columns into one list of ids with `UNION ALL`, which keeps duplicates so each friendship is counted for both people. Then I `GROUP BY id` and use `COUNT(*)` to get each person's number of friends, sort in descending order and take the first row. For ties, I compute the maximum count in a CTE and filter on it instead of using `LIMIT 1`."

---

## Complexity

- **Time:** O(n) to build the list and count, plus O(k log k) to sort the `k` distinct people.
- **Space:** O(n) for the combined id list.