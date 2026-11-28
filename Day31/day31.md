# Day 31: 1789. Primary Department for Each Employee

| Difficulty | Status | Testcases | Runtime | Beats | Date |
|---|---|---|---|---|---|
| Easy | Accepted | 23/23 | 465 ms | 96.90% | 28/11/2026 |

**Link:** [LeetCode 1789](https://leetcode.com/problems/primary-department-for-each-employee/)

---

## 1. What is the problem?

Report **one department** for each employee.

- If an employee belongs to **only one** department, report that department
- If an employee belongs to **multiple** departments, report the one with `primary_flag = 'Y'`

Output columns: `employee_id`, `department_id`

## 2. Table

`Employee`

| Column | Meaning |
|---|---|
| `employee_id` | the employee |
| `department_id` | the department |
| `primary_flag` | `Y` = primary department, `N` = not primary |

> **Note:** if an employee has only one department, its flag is `N`.

## 3. Example

| employee_id | department_id | primary_flag |
|---|---|---|
| 1 | 1 | N |
| 2 | 1 | Y |
| 2 | 2 | N |
| 3 | 3 | N |
| 4 | 2 | N |
| 4 | 3 | Y |
| 4 | 4 | N |

## 4. Approach

A row is selected in either of two cases:

1. Its flag is `Y`
2. It is the only row for that employee

### Case 1: rows with `Y`

```sql
WHERE primary_flag = 'Y'
```

This gives employees **2** and **4**.

### Case 2: employees with only one row

```sql
SELECT employee_id
FROM Employee
GROUP BY employee_id
HAVING COUNT(*) = 1;
```

| employee_id | `COUNT(*)` | Keep? |
|---|---|---|
| 1 | 1 | Yes |
| 2 | 2 | No |
| 3 | 1 | Yes |
| 4 | 3 | No |

This gives employees **1** and **3**.

## 5. Final Solution

```sql
SELECT employee_id, department_id
FROM Employee
WHERE primary_flag = 'Y'
   OR employee_id IN (
        SELECT employee_id
        FROM Employee
        GROUP BY employee_id
        HAVING COUNT(*) = 1
   );
```

## 6. Line by line

| Line | What it does |
|---|---|
| `SELECT employee_id, department_id` | shows these two columns in the output |
| `FROM Employee` | reads from the Employee table |
| `WHERE primary_flag = 'Y'` | picks primary department rows |
| `OR employee_id IN (...)` | or picks rows whose id is in the list |
| `SELECT employee_id` | the list contains only ids |
| `GROUP BY employee_id` | groups each employee's rows together |
| `HAVING COUNT(*) = 1` | keeps employees with exactly one row |

## 7. Output

| employee_id | department_id | Selected by |
|---|---|---|
| 1 | 1 | only one row |
| 2 | 1 | `Y` |
| 3 | 3 | only one row |
| 4 | 3 | `Y` |

## 8. Common Mistakes

| Mistake | What happens |
|---|---|
| Checking only `primary_flag = 'Y'` | employees with one department are missed |
| Using `AND` instead of `OR` | returns **0 rows** for this example |
| Writing `HAVING` in the outer query | the counting belongs inside the subquery |
| Writing `primary flag` | the underscore is required: `primary_flag` |
| Writing `employee` | the table name is `Employee` |

## 9. What I learned

- **Subquery:** a query inside another query, used here to build a list of ids
- **`IN`:** checks whether a value is in a list
- **`GROUP BY`:** groups rows that have the same value
- **`WHERE` vs `HAVING`:** `WHERE` filters rows, `HAVING` filters groups
- **`OR` vs `AND`:** `OR` needs at least one condition to be true, `AND` needs both

## 10. Interview explanation

> "I selected the rows where the primary flag is `Y`. Employees with only one department have the flag `N`, so I used a subquery with `GROUP BY` and `HAVING COUNT(*) = 1` to find their ids, and combined both conditions with `OR`."

## 11. Revision questions

1. Can `WHERE COUNT(*) = 1` be used instead of `HAVING`? Why or why not?
2. What does the subquery return?
3. Why is `OR` needed?