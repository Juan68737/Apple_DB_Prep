# Database Indexing — Interview Reference

---

## Table of Contents
1. [What Is an Index?](#1-what-is-an-index)
2. [B-Tree Internals](#2-b-tree-internals)
3. [Index Types](#3-index-types)
4. [When Indexes Help vs Hurt](#4-when-indexes-help-vs-hurt)
5. [Composite Index Rules](#5-composite-index-rules)
6. [Creating, Inspecting, and Dropping Indexes](#6-creating-inspecting-and-dropping-indexes)
7. [Using EXPLAIN to Verify Index Usage](#7-using-explain-to-verify-index-usage)
8. [Index Maintenance](#8-index-maintenance)
9. [Common Interview Questions](#9-common-interview-questions)

---

## 1. What Is an Index?

An index is a separate data structure (usually a B-tree) that maps column values to the physical row locations on disk. It lets the DB jump directly to matching rows instead of scanning the entire table.

| | No Index (Full Table Scan) | With Index |
|---|---|---|
| Time complexity | O(n) | O(log n) |
| Reads | Every row | Only matching rows |
| Write cost | No overhead | Extra work to maintain index |
| Storage | None | Can be significant (200 GB+ on large tables) |

**The core tradeoff:** faster reads, slower writes, more storage.

> **Rule of thumb:** Index columns you filter, join, or sort on frequently. Don't index columns you write to constantly with low-selectivity values.

---

## 2. B-Tree Internals

A **B-tree** (Balanced Tree) is the default index structure in most relational databases (Postgres, MySQL, Oracle, SQL Server).

### Why B-Tree Instead of a Binary Tree?

A binary search tree has a branching factor of 2 — it gets tall quickly, which means more disk I/O. A B-tree uses a high branching factor (hundreds of children per node), keeping the tree very short.

```
Binary Search Tree (branching factor = 2):
          50
        /    \
      25      75
     /  \    /  \
   10   30  60  90
   ...deep tree = many disk reads

B-Tree (branching factor = 100+):
          [20 | 40 | 60 | 80]               ← root fits in one disk page
        /      |      |      \
  [1..19] [21..39] [41..59] [61..79]        ← leaf nodes
  Each node holds many keys → tree stays flat
```

### B-Tree Properties

- **Balanced** — all leaf nodes are at the same depth; guaranteed O(log n) for every operation
- **Sorted** — keys are stored in order, so range queries (`BETWEEN`, `>`, `<`, `ORDER BY`) are efficient
- **High branching factor** — a B-tree over 1 billion rows typically has height 3–4; only 3–4 disk reads to find any row
- **Self-balancing** — inserts and deletes rebalance automatically

### Operations

| Operation | Time Complexity |
|---|---|
| Point lookup (`WHERE id = 42`) | O(log n) |
| Range scan (`WHERE id BETWEEN 10 AND 100`) | O(log n + k) where k = matching rows |
| Insert | O(log n) |
| Delete | O(log n) |

### Why Disk I/O Is the Real Cost

RAM access is ~100ns. Disk access is ~10ms — 100,000x slower. Every level of the tree is a potential disk read. Keeping the tree height at 3–4 levels (via high branching factor) is why B-trees are so effective for databases storing data on disk.

---

## 3. Index Types

### B-Tree Index (Default)

Best for equality and range lookups. Default when you run `CREATE INDEX`.

```sql
CREATE INDEX idx_orders_customer ON orders (customer_id);
```

Works with: `=`, `<`, `>`, `<=`, `>=`, `BETWEEN`, `IN`, `ORDER BY`, `LIKE 'abc%'`

---

### Hash Index

Stores a hash of the column value. **Faster** for exact equality lookups, **useless** for range queries.

```sql
CREATE INDEX idx_users_email_hash ON users USING HASH (email);
```

| | B-Tree | Hash |
|---|---|---|
| Equality (`=`) | O(log n) | O(1) |
| Range (`>`, `BETWEEN`) | Yes | No |
| Sorting / ORDER BY | Yes | No |

> Use hash indexes only when you exclusively do equality lookups and never ranges or sorting. Rare in practice.

---

### Partial Index

Indexes only a **subset of rows** matching a condition. Smaller, faster, and avoids indexing rows you never query.

```sql
-- Only index active users (ignore the millions of inactive ones)
CREATE INDEX idx_users_active ON users (email)
WHERE is_active = TRUE;

-- Only index unprocessed orders
CREATE INDEX idx_orders_pending ON orders (created_at)
WHERE status = 'pending';
```

The query must include the same `WHERE` condition for the index to be used:
```sql
SELECT * FROM users WHERE email = 'alice@example.com' AND is_active = TRUE;
-- ✅ uses idx_users_active

SELECT * FROM users WHERE email = 'alice@example.com';
-- ❌ does NOT use idx_users_active (condition doesn't match)
```

---

### Covering Index (Index-Only Scan)

An index that includes **all columns** a query needs — the DB never has to touch the actual table rows (heap).

```sql
-- Query needs customer_id, status, and total
SELECT customer_id, status, total
FROM orders
WHERE customer_id = 42;

-- Covering index: includes all three columns
CREATE INDEX idx_orders_covering ON orders (customer_id, status, total);
-- The DB reads everything it needs from the index alone — no heap access
```

> In Postgres use `INCLUDE` to add non-search columns to an index without affecting sort order:

```sql
CREATE INDEX idx_orders_customer ON orders (customer_id)
INCLUDE (status, total);
```

---

## 4. When Indexes Help vs Hurt

### Indexes Help When...

| Scenario | Why |
|---|---|
| **High cardinality column** | Many distinct values → index is very selective (e.g., `user_id`, `email`, `order_id`) |
| **Column used in `WHERE`** | Filters rows before scanning |
| **Column used in `JOIN`** | Speeds up the join lookup |
| **Column used in `ORDER BY`** | Can return sorted results without a sort step |
| **Column used in `GROUP BY`** | Can group without sorting first |
| **Large table** | Avoids full scan of millions of rows |

### Indexes Hurt (or Don't Help) When...

| Scenario | Why |
|---|---|
| **Low cardinality column** | e.g., `gender` (2–3 values) — index matches half the table; full scan is cheaper |
| **Leading wildcard `LIKE '%abc'`** | B-tree is sorted left-to-right; can't use it when the prefix is unknown |
| **Function applied to the column** | `WHERE LOWER(email) = 'x'` doesn't use an index on `email` — create a functional index instead |
| **Very small table** | Full scan of 100 rows is faster than an index lookup |
| **High write / low read table** | Every `INSERT`/`UPDATE`/`DELETE` must maintain the index — hurts write performance |
| **Columns never queried** | Wasted storage and write overhead |

### Write-Heavy vs Read-Heavy Tables

| Table Type | Index Strategy |
|---|---|
| `transactions` / `events` (write-heavy) | Minimal indexes — each index slows every insert |
| `customers` / `products` (read-heavy) | More indexes — reads are frequent, writes are infrequent |

```sql
-- Bad: indexing a low-cardinality column
CREATE INDEX idx_users_gender ON users (gender);   -- only M/F/Other → not selective

-- Good: indexing a high-cardinality column
CREATE INDEX idx_users_email ON users (email);     -- nearly unique per row
```

---

## 5. Composite Index Rules

A **composite index** covers multiple columns. The order of columns matters.

### The Left-Prefix Rule

The DB can use a composite index `(A, B, C)` for any query that filters on a **left-aligned prefix** of those columns.

```sql
CREATE INDEX idx_orders_user_date ON orders (user_id, created_at);
```

| Query | Uses Index? | Why |
|---|---|---|
| `WHERE user_id = 5` | Yes | Matches left prefix `(user_id)` |
| `WHERE user_id = 5 AND created_at > '2024-01-01'` | Yes | Matches full `(user_id, created_at)` |
| `WHERE created_at > '2024-01-01'` | No | Skips `user_id` — can't start in the middle |

### Selectivity Rule — Put Most Selective Column First

```sql
-- user_id is more selective than status → user_id goes first
CREATE INDEX idx_orders_user_status ON orders (user_id, status);

-- This query uses the index efficiently
SELECT * FROM orders WHERE user_id = 42 AND status = 'shipped';
```

### Equality Before Range

Put columns with equality conditions before columns with range conditions:

```sql
-- Good: equality first, range second
CREATE INDEX idx ON orders (user_id, status, created_at);
SELECT * FROM orders
WHERE user_id = 42         -- equality
  AND status = 'shipped'   -- equality
  AND created_at > '2024-01-01';  -- range

-- Bad order: range in the middle stops the index from using status
CREATE INDEX idx ON orders (user_id, created_at, status);
-- After the range on created_at, the DB can't use status from the index
```

---

## 6. Creating, Inspecting, and Dropping Indexes

```sql
-- Single-column index
CREATE INDEX idx_customers_last_name ON customers (last_name);

-- Composite index
CREATE INDEX idx_customers_name ON customers (last_name, first_name);

-- Unique index (also enforces uniqueness constraint)
CREATE UNIQUE INDEX idx_users_email ON users (email);

-- Partial index
CREATE INDEX idx_orders_pending ON orders (created_at)
WHERE status = 'pending';

-- Covering index with INCLUDE (Postgres)
CREATE INDEX idx_orders_covering ON orders (customer_id)
INCLUDE (status, total);

-- Create index without locking the table (Postgres — safe for production)
CREATE INDEX CONCURRENTLY idx_orders_customer ON orders (customer_id);

-- Inspect indexes on a table (MySQL)
SHOW INDEXES FROM customers;

-- Inspect indexes (Postgres)
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'customers';

-- Drop an index (MySQL)
ALTER TABLE customers DROP INDEX idx_customers_last_name;

-- Drop an index (Postgres)
DROP INDEX idx_customers_last_name;

-- Drop without locking table (Postgres)
DROP INDEX CONCURRENTLY idx_customers_last_name;
```

---

## 7. Using EXPLAIN to Verify Index Usage

Always verify your index is actually being used with `EXPLAIN` (query plan) or `EXPLAIN ANALYZE` (executes the query and shows real timings).

### Reading the Output

```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 42;
```

**Good — index is used:**
```
Index Scan using idx_orders_customer on orders
  (cost=0.43..8.45 rows=3 width=50)
  (actual time=0.021..0.025 rows=3 loops=1)
  Index Cond: (customer_id = 42)
```

**Bad — full table scan:**
```
Seq Scan on orders
  (cost=0.00..18540.00 rows=1000000 width=50)
  (actual time=0.010..210.300 rows=1000000 loops=1)
  Filter: (customer_id = 42)
```

### Key Terms in EXPLAIN Output

| Term | Meaning |
|---|---|
| `Seq Scan` | Full table scan — no index used |
| `Index Scan` | Used the index, then fetched rows from the heap |
| `Index Only Scan` | Used a covering index — never touched the heap (fastest) |
| `Bitmap Index Scan` | Used the index to build a bitmap, then fetched rows in bulk — good for many matching rows |
| `cost=X..Y` | Estimated startup cost .. total cost (in arbitrary units) |
| `rows=N` | Estimated number of rows returned |
| `actual time=X..Y` | Real execution time in ms (only with ANALYZE) |

### Common Reasons an Index Is Ignored

```sql
-- 1. Function on the column
WHERE LOWER(email) = 'alice@example.com'     -- index on email not used
-- Fix: create a functional index
CREATE INDEX idx_users_email_lower ON users (LOWER(email));

-- 2. Implicit type cast
WHERE user_id = '42'    -- user_id is INT, '42' is VARCHAR → cast kills index
-- Fix: use the correct type
WHERE user_id = 42

-- 3. Leading wildcard
WHERE name LIKE '%jones'    -- can't use B-tree from the left
-- Fix: use full-text search, or reverse the string and use LIKE 'senoj%'

-- 4. OR across different columns (sometimes)
WHERE user_id = 42 OR email = 'x@x.com'
-- Fix: rewrite as UNION
SELECT * FROM users WHERE user_id = 42
UNION
SELECT * FROM users WHERE email = 'x@x.com';
```

---

## 8. Index Maintenance

Indexes can become bloated or stale over time, especially on high-write tables.

### Index Bloat

Every `DELETE` and `UPDATE` leaves dead tuples in the index. Over time the index grows and slows down.

```sql
-- Postgres: check index bloat
SELECT relname, n_dead_tup, n_live_tup,
       round(n_dead_tup::numeric / nullif(n_live_tup, 0) * 100, 2) AS dead_pct
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

-- Reclaim space (runs in background, doesn't lock)
VACUUM orders;

-- Full rebuild — locks table, reclaims all bloat
VACUUM FULL orders;

-- Rebuild an index without locking the table
REINDEX INDEX CONCURRENTLY idx_orders_customer;
```

### Unused Indexes

Unused indexes waste storage and slow every write. Audit them periodically:

```sql
-- Postgres: find unused indexes
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
  AND indexname NOT LIKE 'pg_%'
ORDER BY tablename;
```

> An index with `idx_scan = 0` since the last stats reset has never been used. Candidate for removal.

---

## 9. Common Interview Questions

**Q: What is an index and what is the tradeoff?**
An index is a data structure (typically a B-tree) that speeds up row lookups from O(n) to O(log n). The tradeoff: faster reads, but slower writes (every insert/update/delete must update the index) and more storage.

**Q: How does a B-tree index work?**
A B-tree stores sorted keys in a balanced tree with a high branching factor. Because it's balanced, every lookup takes O(log n) time. Because branching factor is high (100s of children per node), the tree stays 3–4 levels tall even over billions of rows — meaning only 3–4 disk reads to find any value.

**Q: What is the left-prefix rule for composite indexes?**
A composite index on `(A, B, C)` can only be used if the query filters on a left-aligned prefix of those columns. A query on `B` alone skips `A` and can't use the index. Always order composite index columns by how you query them — most selective / equality columns first.

**Q: When would you NOT add an index?**
- Low-cardinality columns (e.g., boolean, gender) — not selective enough
- Small tables — full scan is faster than index lookup overhead
- High write / low read tables — index maintenance cost outweighs read benefit
- Columns with leading wildcards (`LIKE '%abc'`) — B-tree can't help
- Columns with functions applied in the `WHERE` clause (unless you create a functional index)

**Q: What is a covering index and why is it fast?**
A covering index includes all columns a query needs. The DB can satisfy the query entirely from the index without reading the heap (table rows). This eliminates a second round of disk I/O and is significantly faster — shown as `Index Only Scan` in EXPLAIN.

**Q: How do you check if a query is using an index?**
Run `EXPLAIN` or `EXPLAIN ANALYZE` on the query. Look for `Index Scan` or `Index Only Scan` in the plan. `Seq Scan` means no index is being used. Check for common pitfalls: functions on the column, type mismatches, leading wildcards, or missing left-prefix in a composite index.

**Q: What is a partial index and when would you use it?**
A partial index only covers rows matching a `WHERE` condition. Use it when you frequently query a specific subset of rows (e.g., only active users, only pending orders). The index is smaller and faster than a full-table index.
