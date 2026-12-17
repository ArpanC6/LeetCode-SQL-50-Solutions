# Day 39: 1341. Movie Rating

**Difficulty:** Medium
**Topic:** Subqueries (SQL 50 study plan)
**Status:** Accepted, 20/20 test cases passed
**Runtime:** 1214 ms, beats 73.59%
**Date solved:** 17 Dec 2026

---

## Problem

Given three tables, `Movies`, `Users` and `MovieRating`, return a single column named `results` with two rows:

1. The **name of the user** who rated the greatest number of movies. If there is a tie, return the lexicographically smaller name.
2. The **title of the movie** with the highest average rating in **February 2020**. If there is a tie, return the lexicographically smaller title.

## Tables

| Table | Columns |
|---|---|
| `Movies` | `movie_id`, `title` |
| `Users` | `user_id`, `name` |
| `MovieRating` | `movie_id`, `user_id`, `rating`, `created_at` |

`MovieRating` stores only ids, so names and titles must be fetched with a `JOIN`.

---

## Approach

The problem is really two independent questions stitched together, so I solved each one on its own and joined the answers with `UNION ALL`.

### Part 1: Most active user

1. `JOIN` `MovieRating` with `Users` on `user_id` to get the name.
2. `GROUP BY` the user so each user becomes one group.
3. `COUNT(*)` gives the number of ratings per user.
4. `ORDER BY COUNT(*) DESC, u.name ASC` puts the busiest user first and breaks ties alphabetically.
5. `LIMIT 1` keeps only the winner.

### Part 2: Best movie in February 2020

1. `JOIN` `MovieRating` with `Movies` on `movie_id` to get the title.
2. `WHERE` keeps only the February 2020 ratings (a row-level filter, so it runs before grouping).
3. `GROUP BY` the movie.
4. `ORDER BY AVG(r.rating) DESC, m.title ASC` puts the best average first and breaks ties alphabetically.
5. `LIMIT 1` keeps only the winner.

### Combining the two

`UNION ALL` stacks the second result under the first. Each query is wrapped in its own brackets so its `ORDER BY` and `LIMIT` apply only to that query.

---

## Solution

```sql
(
    SELECT u.name AS results
    FROM MovieRating r
    JOIN Users u ON r.user_id = u.user_id
    GROUP BY u.user_id, u.name
    ORDER BY COUNT(*) DESC, u.name ASC
    LIMIT 1
)
UNION ALL
(
    SELECT m.title AS results
    FROM MovieRating r
    JOIN Movies m ON r.movie_id = m.movie_id
    WHERE r.created_at BETWEEN '2020-02-01' AND '2020-02-29'
    GROUP BY m.movie_id, m.title
    ORDER BY AVG(r.rating) DESC, m.title ASC
    LIMIT 1
);
```

### A safer date filter

2020 is a leap year, so `'2020-02-29'` works here. A filter that works for any year is:

```sql
WHERE r.created_at >= '2020-02-01' AND r.created_at < '2020-03-01'
```

This avoids counting the days in the month and also stays correct if the column ever becomes a `DATETIME`.

---

## Walkthrough on the example

**Part 1:** rating counts per user

| User | Ratings |
|---|---|
| Daniel | 3 |
| Monica | 3 |
| Maria | 2 |
| James | 1 |

Daniel and Monica tie at 3. `Daniel` comes first alphabetically, so the answer is **Daniel**.

**Part 2:** February 2020 averages

| Movie | February ratings | Average |
|---|---|---|
| Avengers | 4, 2 | 3.0 |
| Frozen 2 | 5, 2 | 3.5 |
| Joker | 3, 4 | 3.5 |

Frozen 2 and Joker tie at 3.5. `Frozen 2` comes first alphabetically, so the answer is **Frozen 2**.

**Output**

| results |
|---|
| Daniel |
| Frozen 2 |

---

## Key concepts

| Concept | What it does here |
|---|---|
| `JOIN` | Brings in names and titles from the lookup tables |
| `GROUP BY` | Turns many rating rows into one group per user or movie |
| `COUNT(*)` | Counts rows in each group |
| `AVG()` | Averages the ratings in each group |
| `WHERE` | Filters individual rows before grouping |
| `ORDER BY a DESC, b ASC` | Ranks by a metric, then breaks ties alphabetically |
| `LIMIT 1` | Keeps only the top row |
| `UNION ALL` | Stacks two result sets into one column |
| Brackets `( )` | Keep each query's `ORDER BY` and `LIMIT` separate |

### `WHERE` vs `HAVING`

| Filter | Clause | Reason |
|---|---|---|
| Date, name, a plain column value | `WHERE` | Can be decided by looking at one row |
| Anything using `COUNT`, `AVG`, `SUM` | `HAVING` | Needs the whole group first |

Clause order in SQL:

```
SELECT
FROM / JOIN
WHERE        -- filters rows
GROUP BY
HAVING       -- filters groups
ORDER BY
LIMIT
```

---

## Common mistakes

| Mistake | Why it goes wrong |
|---|---|
| `GROUP BY u.name` only | Two users with the same name would be merged into one group. Group by the id as well |
| Putting an aggregate such as `AVG()` in `WHERE` | Aggregates do not exist yet at the `WHERE` stage. Use `HAVING` |
| Putting the date filter in `HAVING` | Works against the intended order and fails without proper grouping. Use `WHERE` |
| Forgetting the brackets around each query | `ORDER BY` and `LIMIT` would apply to the whole `UNION`, not to each part |
| Using `UNION` instead of `UNION ALL` | `UNION` removes duplicates, so if a user name equals a movie title one row would disappear |
| Sorting by name only in the tie-break | The metric (`COUNT` or `AVG`) must be first, the name second |
| Hard-coding `'2020-02-29'` | Breaks for non-leap years. Prefer `< '2020-03-01'` |

---

## Interview explanation

"I split the problem into two independent queries. For the first, I join ratings to users, group by user, count the ratings, sort by count descending and name ascending to handle ties, and take the first row. For the second, I join ratings to movies, filter to February 2020 with `WHERE` before grouping, compute the average per movie, sort by average descending and title ascending, and take the first row. Then I combine both with `UNION ALL`, wrapping each query in brackets so its own `ORDER BY` and `LIMIT` are respected."

---

## What I learned

- `ORDER BY ... DESC, ... ASC` is the standard pattern for "highest value, ties broken alphabetically".
- `LIMIT 1` inside a bracketed query lets one `UNION ALL` return one row from each part.
- `WHERE` filters rows before grouping, `HAVING` filters groups after it.
- Always group by the id as well as the name.
- Prefer a half-open date range (`>=` start, `<` next start) over `BETWEEN` for dates.