# Day 34: 1164. Product Price at a Given Date

**Difficulty:** Medium
**Topic:** Advanced Select and Joins
**Pattern:** Subquery + Self Join + UNION
**Result:** Accepted, 16/16 testcases, 1014 ms, Beats 13.80%

---

## Problem Summary

The `Products` table records price changes: `(product_id, new_price, change_date)`.
Every product starts with a price of **10**. Find the price of every product on **2019-08-16**.

---

## Real-Life Analogy

A shop changes its prices from time to time. You walk in on the 16th and want today's price.

- Changes made **after** the 16th have not happened yet, so ignore them.
- Among the changes up to the 16th, the **latest one** is the price on the shelf.
- If the shop never changed the price on or before the 16th, the price is still the **original 10**.

---

## Step-by-Step Build

### Step 1: Ignore changes after the date

```sql
WHERE change_date <= '2019-08-16'
```

### Step 2: Latest change date per product

```sql
SELECT product_id, MAX(change_date) AS last_date
FROM Products
WHERE change_date <= '2019-08-16'
GROUP BY product_id;
```

| product_id | last_date |
|---|---|
| 1 | 2019-08-16 |
| 2 | 2019-08-14 |

This gives dates only, not prices.

### Step 3: Join back to get the price

Match on both `product_id` and the date to find the exact row.

```sql
SELECT p.product_id, p.new_price AS price
FROM Products p
JOIN (
    SELECT product_id, MAX(change_date) AS last_date
    FROM Products
    WHERE change_date <= '2019-08-16'
    GROUP BY product_id
) t
ON p.product_id = t.product_id AND p.change_date = t.last_date;
```

This returns products 1 and 2, but **product 3 is missing** (Wrong Answer, 2/16).

### Step 4: Products with no change on or before the date

Product 3 changed only on 2019-08-18, so its price on the 16th is still 10.
A product belongs here when its **earliest** change is after the date:

```sql
SELECT product_id, 10 AS price
FROM Products
GROUP BY product_id
HAVING MIN(change_date) > '2019-08-16';
```

### Step 5: Combine with UNION

---

## Final Solution

```sql
SELECT p.product_id, p.new_price AS price
FROM Products p
JOIN (
    SELECT product_id, MAX(change_date) AS last_date
    FROM Products
    WHERE change_date <= '2019-08-16'
    GROUP BY product_id
) t
ON p.product_id = t.product_id AND p.change_date = t.last_date

UNION

SELECT product_id, 10 AS price
FROM Products
GROUP BY product_id
HAVING MIN(change_date) > '2019-08-16';
```

### Sample Output

| product_id | price |
|---|---|
| 1 | 35 |
| 2 | 50 |
| 3 | 10 |

---

## Why It Works

| Part | Handles | Products |
|---|---|---|
| First query | Has a change on or before the date, take the latest price | 1, 2 |
| `UNION` | Stacks both result lists | - |
| Second query | All changes are after the date, so the price is 10 | 3 |

Every product falls into exactly one group, so no product is missed or duplicated.

---

## Common Mistakes

1. **Wrong answer from forgetting product 3.** A `WHERE change_date <= ...` filter removes products with no earlier change, so they need a separate query returning 10.
2. **Using `MAX` instead of `MIN` in the second query.** `MIN(change_date) > date` means *all* changes are after the date. `MAX` would wrongly include products that changed both before and after.
3. **Typing a column name wrong.** `chnage_date` gives `Unknown column` instead of a logic error. Column names must match exactly.
4. **Joining on `product_id` only.** That returns every price row of the product. Join on the date too.
5. **Using `<` instead of `<=`.** A change made on the 16th itself counts, so use `<=`.

---

## Interview Explanation

> "I first filter out changes after 2019-08-16, then find each product's latest remaining change date with `MAX` and `GROUP BY`. I join that back to the table on product and date to get the price. Products whose first change is after the date never appear in that result, so I add them with a second query that returns the default price of 10, using `HAVING MIN(change_date) > date`, and combine both with `UNION`."

---

## Alternative Approach (to revisit)

A single query with `LEFT JOIN` and `IFNULL(price, 10)`, or a window function (`ROW_NUMBER() OVER (PARTITION BY product_id ORDER BY change_date DESC)`), avoids the `UNION`.

---

## Key Takeaways

- `MAX(date)` with `<=` gives "the latest value as of a date".
- `MIN(date)` with `>` gives "everything happened after this date".
- Aggregates return dates only, so join back to the table to fetch other columns.
- `UNION` merges two result sets that cover different cases.