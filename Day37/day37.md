# Day 37: 1978. Employees Whose Manager Left the Company

**Difficulty:** Easy  
**Section:** Subqueries  
**Database:** MySQL  
**Status:** Accepted (13/13 test cases)

---

## Problem Statement

**Table: `Employees`**

| Column      | Type    |
|-------------|---------|
| employee_id | int     |
| name        | varchar |
| manager_id  | int     |
| salary      | int     |

`employee_id` is the primary key. Some employees have no manager (`manager_id` is `NULL`).

Find the IDs of employees whose salary is **strictly less than 30000** and whose **manager left the company**. When a manager leaves, their row is deleted, but their reports still keep the old `manager_id`.

Return the result ordered by `employee_id`.

---

## Real-Life Analogy

You have your boss's employee number written on your ID card. You check the current office register for that number. If it is not there, your boss has left.

---

## Example Walkthrough

| employee_id | name      | manager_id | salary |
|-------------|-----------|------------|--------|
| 3           | Mila      | 9          | 60301  |
| 12          | Antonella | NULL       | 31000  |
| 13          | Emery     | NULL       | 67084  |
| 1           | Kalel     | 11         | 21241  |
| 9           | Mikaela   | NULL       | 50937  |
| 11          | Joziah    | 6          | 28485  |

Current employee IDs: `3, 12, 13, 1, 9, 11`

Only two employees earn less than 30000:

| employee_id | manager_id | Is the manager in the list? | In output? |
|-------------|------------|-----------------------------|------------|
| 1           | 11         | Yes                         | No         |
| 11          | 6          | No                          | Yes        |

**Output**

| employee_id |
|-------------|
| 11          |

---

## Step-by-Step Build

**Step 1: List everyone who is still in the company**

```sql
SELECT employee_id FROM Employees;
```

**Step 2: Keep employees earning less than 30000**

```sql
SELECT employee_id
FROM Employees
WHERE salary < 30000;
```

**Step 3: Keep only those whose manager is not in the list**

```sql
AND manager_id NOT IN (SELECT employee_id FROM Employees)
```

**Step 4: Sort the result**

```sql
ORDER BY employee_id;
```

---

## Final Query

```sql
SELECT employee_id
FROM Employees
WHERE salary < 30000
  AND manager_id NOT IN (SELECT employee_id FROM Employees)
ORDER BY employee_id;
```

### Alternative: LEFT JOIN

```sql
SELECT e.employee_id
FROM Employees e
LEFT JOIN Employees m
  ON e.manager_id = m.employee_id
WHERE e.salary < 30000
  AND e.manager_id IS NOT NULL
  AND m.employee_id IS NULL
ORDER BY e.employee_id;
```

---

## Key Concepts

| Concept    | Meaning                                              |
|------------|------------------------------------------------------|
| Subquery   | A query inside another query                         |
| `IN`       | The value is in the list (manager is still there)    |
| `NOT IN`   | The value is not in the list (manager has left)      |
| `AND`      | Both conditions must be true                         |
| `ORDER BY` | Sorts the result, ascending by default               |

---

## Common Mistakes

| Mistake | Why it is wrong |
|---------|-----------------|
| Using `IN` instead of `NOT IN` | Returns employees whose manager is still in the company |
| Using `<= 30000` | The salary must be strictly less than 30000 |
| Treating a `NULL` manager as "left" | That employee never had a manager |
| Skipping `ORDER BY` | The problem asks for results sorted by `employee_id` |

---

## Interview Tips

**How to explain it:**

> I select employees earning less than 30000 whose `manager_id` does not appear among the current employee IDs, which means the manager has left. Then I sort by `employee_id`.

**About `NULL`:**

- `NULL NOT IN (non-empty list)` is not true, so employees without a manager are filtered out automatically.
- If the subquery itself returns even one `NULL`, `NOT IN` returns no rows. It is safe here because `employee_id` is a primary key and cannot be `NULL`.

---

## Revision Note

**Manager left = `manager_id` exists, but no matching `employee_id`.**