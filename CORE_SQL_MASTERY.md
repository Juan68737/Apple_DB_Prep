# Core SQL Mastery — Interview Reference

---

## Table of Contents
1. [Aggregation & GROUP BY](#1-aggregation--group-by)
2. [WHERE vs HAVING](#2-where-vs-having)
3. [JOIN Types](#3-join-types)
4. [Subqueries](#4-subqueries)
5. [Window Functions](#5-window-functions)
6. [DISTINCT vs GROUP BY](#6-distinct-vs-group-by)

---

## 1. Aggregation & GROUP BY

**Aggregation** = combining many rows into a single summary value (usually per group).

| Scenario | Result |
|---|---|
| No `GROUP BY` | One summary for the whole table |
| With `GROUP BY` | One summary per group |

### Common Aggregate Functions

| Function | Description |
|---|---|
| `COUNT()` | How many rows |
| `SUM()` | Total |
| `AVG()` | Average |
| `MIN()` / `MAX()` | Smallest / largest |

### Example

```sql
SELECT customer_id,
       COUNT(*)   AS num_orders,
       SUM(total) AS total_spent
FROM Orders
GROUP BY customer_id;
```

---

## 2. WHERE vs HAVING

| Clause | Filters | Can Use Aggregates? |
|---|---|---|
| `WHERE` | Rows **before** grouping | No |
| `HAVING` | Groups **after** grouping | Yes |

### Example — Customers with 2+ orders

```sql
SELECT customer_id,
       COUNT(*) AS num_orders
FROM Orders
GROUP BY customer_id
HAVING COUNT(*) >= 2;
```

### Example — Combined WHERE + HAVING

```sql
-- Only look at orders from 2024, then keep customers with 2+ orders
SELECT customer_id,
       COUNT(*) AS num_orders
FROM Orders
WHERE order_date >= '2024-01-01'
GROUP BY customer_id
HAVING COUNT(*) >= 2;
```

---

## 3. JOIN Types

### Setup Tables

```
Employees                       Departments
emp_id | name    | dept_id      dept_id | dept_name
-------|---------|--------      --------|----------
1      | Alice   | 10           10      | Engineering
2      | Bob     | 20           20      | Marketing
3      | Carol   | NULL         30      | Finance
4      | Dave    | 99           (no dept 99)
```

---

### INNER JOIN — Only matching rows

Returns rows where the join condition is met in **both** tables.

```sql
SELECT e.name, d.dept_name
FROM Employees e
INNER JOIN Departments d ON e.dept_id = d.dept_id;
```

| name  | dept_name   |
|-------|-------------|
| Alice | Engineering |
| Bob   | Marketing   |

> Carol (NULL dept) and Dave (dept 99 doesn't exist) are excluded.

---

### LEFT JOIN — All left rows + matches

Returns **all rows from the left table**, with NULLs where there is no match on the right.

```sql
SELECT e.name, d.dept_name
FROM Employees e
LEFT JOIN Departments d ON e.dept_id = d.dept_id;
```

| name  | dept_name   |
|-------|-------------|
| Alice | Engineering |
| Bob   | Marketing   |
| Carol | NULL        |
| Dave  | NULL        |

> Use LEFT JOIN when you want to keep all employees even if they have no department.

---

### RIGHT JOIN — All right rows + matches

Returns **all rows from the right table**, with NULLs where there is no match on the left.

```sql
SELECT e.name, d.dept_name
FROM Employees e
RIGHT JOIN Departments d ON e.dept_id = d.dept_id;
```

| name  | dept_name   |
|-------|-------------|
| Alice | Engineering |
| Bob   | Marketing   |
| NULL  | Finance     |

> Finance (dept 30) has no employees — it still appears with NULL for name.

---

### SELF JOIN — Table joined to itself

Useful for hierarchies (e.g., employee → manager) or comparing rows within the same table.

```sql
-- Employees table has a manager_id column pointing to emp_id
SELECT e.name       AS employee,
       m.name       AS manager
FROM Employees e
LEFT JOIN Employees m ON e.manager_id = m.emp_id;
```

| employee | manager |
|----------|---------|
| Alice    | NULL    |
| Bob      | Alice   |
| Carol    | Alice   |
| Dave     | Bob     |

> Alice has no manager (she's the top). LEFT JOIN ensures she still appears.

---

## 4. Subqueries

A **subquery** is a query nested inside another query.

### Non-Correlated Subquery

The inner query runs **once**, independently — it does not reference the outer query.

```sql
-- Employees earning above the overall average salary
SELECT name, salary
FROM Employees
WHERE salary > (SELECT AVG(salary) FROM Employees);
```

The `SELECT AVG(salary)` is computed one time, then the outer query uses that single value.

**Common forms:**
```sql
WHERE x IN  (SELECT ...)     -- membership check
WHERE x >   (SELECT ...)     -- scalar comparison
FROM        (SELECT ...) AS t -- inline derived table
```

---

### Correlated Subquery

The inner query runs **per row** of the outer query — it references columns from the outer query.

```sql
-- Employees earning above their own department's average
SELECT e.name, e.salary, e.dept_id
FROM Employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employees e2
    WHERE e2.dept_id = e.dept_id   -- references outer row
);
```

| Type | Runs | Speed | Expressiveness |
|---|---|---|---|
| Non-correlated | Once | Faster | Simple comparisons |
| Correlated | Per outer row | Can be slower | Row-level logic |

### Pro Tip — Rewrite as JOIN + GROUP BY (often faster)

```sql
SELECT e.name, e.salary, e.dept_id
FROM Employees e
JOIN (
    SELECT dept_id, AVG(salary) AS avg_sal
    FROM Employees
    GROUP BY dept_id
) a ON e.dept_id = a.dept_id
WHERE e.salary > a.avg_sal;
```

---

## 5. Window Functions

Window functions perform a calculation **for each row** without collapsing rows.

```
GROUP BY         → shrinks rows (one row per group)
Window function  → keeps every row, adds a computed column
```

### Syntax

```sql
<function>() OVER (
    PARTITION BY <grouping columns>   -- like GROUP BY but doesn't collapse
    ORDER BY     <sort columns>
)
```

`PARTITION BY` splits rows into groups; the function runs independently inside each group.

---

### ROW_NUMBER() — Unique sequential number

Always assigns a unique number, even for ties (tie-breaking is arbitrary).

```sql
SELECT *,
       ROW_NUMBER() OVER (PARTITION BY customer ORDER BY amount DESC) AS rn
FROM Orders;
```

For customer A (amounts 50, 50, 20): rn = 1, 2, 3

**Use for:** top-1 per group, top-N per group, deduplication.

---

### RANK() — Ties share rank, gaps appear

```sql
SELECT *,
       RANK() OVER (PARTITION BY customer ORDER BY amount DESC) AS rnk
FROM Orders;
```

For amounts 50, 50, 20:
- 50 → rank **1**
- 50 → rank **1**
- 20 → rank **3** (gap — rank 2 is skipped)

---

### DENSE_RANK() — Ties share rank, no gaps

```sql
SELECT *,
       DENSE_RANK() OVER (PARTITION BY customer ORDER BY amount DESC) AS drnk
FROM Orders;
```

For amounts 50, 50, 20:
- 50 → rank **1**
- 50 → rank **1**
- 20 → rank **2** (no gap)

**Use for:** "top 3 distinct scores", medal-style rankings.

---

### SUM() OVER — Aggregation without collapsing rows

**(a) Partition total** — same total repeated for every row in the group

```sql
SELECT *,
       SUM(amount) OVER (PARTITION BY customer) AS customer_total
FROM Orders;
```

| order_id | customer | amount | customer_total |
|----------|----------|--------|----------------|
| 1        | A        | 50     | 70             |
| 2        | A        | 20     | 70             |
| 3        | B        | 10     | 40             |
| 4        | B        | 30     | 40             |

**(b) Running total** — add `ORDER BY` to accumulate

```sql
SELECT *,
       SUM(amount) OVER (PARTITION BY customer ORDER BY order_id) AS running_total
FROM Orders;
```

| order_id | customer | amount | running_total |
|----------|----------|--------|---------------|
| 1        | A        | 50     | 50            |
| 2        | A        | 20     | 70            |
| 3        | B        | 10     | 10            |
| 4        | B        | 30     | 40            |

---

### Quick Cheat Sheet

| Function | Ties | Gaps | Best For |
|---|---|---|---|
| `ROW_NUMBER()` | Different numbers | N/A | Top-N per group, dedup |
| `RANK()` | Same rank | Yes | Leaderboards where gaps are ok |
| `DENSE_RANK()` | Same rank | No | Rankings with no gaps |
| `SUM() OVER(PARTITION BY)` | N/A | N/A | Group totals, running totals |

---

## 6. DISTINCT vs GROUP BY

| | `DISTINCT` | `GROUP BY` |
|---|---|---|
| Purpose | Remove duplicate rows | Aggregate rows into groups |
| Output | Unique rows as-is | Summary rows with aggregate values |
| Use with aggregates? | No | Yes |

```sql
-- DISTINCT: unique customer names only
SELECT DISTINCT customer FROM Orders;

-- GROUP BY: customer names + their order count
SELECT customer, COUNT(*) AS num_orders
FROM Orders
GROUP BY customer;
```
