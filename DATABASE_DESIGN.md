# Database Design — Interview Reference

---

## Table of Contents
1. [Normalization](#1-normalization)
   - [1NF — First Normal Form](#1nf--first-normal-form)
   - [2NF — Second Normal Form](#2nf--second-normal-form)
   - [3NF — Third Normal Form](#3nf--third-normal-form)
2. [Audit Log Table Design](#2-audit-log-table-design)
3. [Partitioning Strategy](#3-partitioning-strategy)

---

## 1. Normalization

Normalization = a process of organizing a database to reduce **data redundancy** and improve **data integrity**.

Each normal form builds on the previous one.

---

### 1NF — First Normal Form

**Rules:**
- Every row must be unique (no duplicate rows)
- Each cell must contain a single, atomic value (no lists or comma-separated values)
- Each column must store one type of data

**Bad (violates 1NF):**

| customer_name | order                        |
|---------------|------------------------------|
| Bob Jones     | burger, fries, coke          |
| Fred Jones    | nuggets, lemonade, fries     |
| Bob Jones     | burger, fries, coke          |

Problems: multi-valued `order` cells, duplicate rows for Bob.

**Fixed (1NF):**

Split into two tables and break name into atomic parts:

```
Customers
customer_id | first_name | last_name
------------|------------|----------
1           | Bob        | Jones
2           | Fred       | Jones

OrderItems
order_id | customer_id | item
---------|-------------|--------
1        | 1           | burger
1        | 1           | fries
1        | 1           | coke
2        | 2           | nuggets
2        | 2           | lemonade
2        | 2           | fries
```

> **Key idea:** If you ever store a list in one column, you're violating 1NF.

---

### 2NF — Second Normal Form

**Rules:**
- Must already be in 1NF
- No **partial dependency** — every non-key column must depend on the **whole** primary key, not just part of it
- This only matters when the primary key is **composite** (multi-column)

**Bad (violates 2NF):**

Composite key: `(student_id, course_id)`

| student_id | course_id | course_fee |
|------------|-----------|------------|
| 1          | 1         | 500        |
| 1          | 2         | 1000       |
| 2          | 4         | 200        |
| 2          | 3         | 750        |
| 3          | 5         | 1000       |

Problem: `course_fee` depends only on `course_id`, not on the full `(student_id, course_id)` key.
This means the same fee is repeated every time a student enrolls in that course — redundancy.

**Fixed (2NF):**

Split into two tables so each column depends on the full key of its table:

```
Enrollments (PK = student_id + course_id)
student_id | course_id
-----------|----------
1          | 1
1          | 2
2          | 4
2          | 3
3          | 5

Courses (PK = course_id)
course_id | course_fee
----------|----------
1         | 500
2         | 1000
3         | 750
4         | 200
5         | 1000
```

> **Key idea:** If changing one part of the composite key is enough to determine a non-key column's value, move that column to its own table.

---

### 3NF — Third Normal Form

**Rules:**
- Must already be in 2NF
- No **transitive dependency** — non-key columns must depend on the primary key **directly**, not through another non-key column

**Bad (violates 3NF):**

PK = `(tournament, year)`

| tournament    | year | winner  | winner_dob |
|---------------|------|---------|------------|
| Wimbledon     | 2022 | Djokovic | 1987-05-22 |
| US Open       | 2022 | Alcaraz  | 2003-05-05 |
| Wimbledon     | 2023 | Alcaraz  | 2003-05-05 |

Problem: `winner_dob` depends on `winner`, not on `(tournament, year)`.
This is a transitive chain: `(tournament, year)` → `winner` → `winner_dob`.
Alcaraz's DOB is stored twice — if it were wrong you'd have to update multiple rows.

**Fixed (3NF):**

```
TournamentWinners (PK = tournament + year)
tournament | year | winner
-----------|------|--------
Wimbledon  | 2022 | Djokovic
US Open    | 2022 | Alcaraz
Wimbledon  | 2023 | Alcaraz

Players (PK = player_name)
player_name | dob
------------|------------
Djokovic    | 1987-05-22
Alcaraz     | 2003-05-05
```

> **Key idea:** If column A depends on column B, and column B is not the primary key — that's a transitive dependency. Move it out.

---

### Normalization Quick Reference

| Normal Form | Eliminates |
|---|---|
| 1NF | Repeating groups, multi-value cells, duplicate rows |
| 2NF | Partial dependencies (non-key column depends on only part of composite PK) |
| 3NF | Transitive dependencies (non-key column depends on another non-key column) |

---

## 2. Audit Log Table Design

An audit log records **who did what, and when** — so you can trace changes, enforce accountability, and satisfy compliance requirements.

### Schema

```sql
CREATE TABLE audit_log (
    id           BIGINT        PRIMARY KEY,   -- unique log entry ID
    operation_id VARCHAR(64),                 -- groups all logs from one request/transaction
    user_id      BIGINT,                      -- who performed the action (FK to users)
    action_type  VARCHAR(64)   NOT NULL,      -- what happened
    entity_type  VARCHAR(64),                 -- which table/resource was affected (e.g. 'order', 'user')
    entity_id    BIGINT,                      -- which specific record was affected
    old_value    JSONB,                       -- snapshot before the change (nullable)
    new_value    JSONB,                       -- snapshot after the change (nullable)
    created_at   TIMESTAMP     NOT NULL DEFAULT NOW()
);
```

### Column Breakdown

| Column | Purpose |
|---|---|
| `id` | Unique identifier for each log row |
| `operation_id` | Ties multiple log entries to one request (e.g. one API call updates 3 tables — all 3 share the same `operation_id`) |
| `user_id` | Which user triggered the action |
| `action_type` | What happened — e.g. `CREATE_ORDER`, `UPDATE_EMAIL`, `DELETE_POST` |
| `entity_type` | Which resource type was affected |
| `entity_id` | Which specific record was affected |
| `old_value` | The record's state before the change (great for rollback/debugging) |
| `new_value` | The record's state after the change |
| `created_at` | When it happened |

### SQL Example — Writing and Querying Audit Logs

```sql
-- 1. Log an order creation
INSERT INTO audit_log (id, operation_id, user_id, action_type, entity_type, entity_id, old_value, new_value, created_at)
VALUES (
    1001,
    'req-abc-123',        -- ties to the originating API request
    42,                   -- user who placed the order
    'CREATE_ORDER',
    'order',
    9001,                 -- order ID that was created
    NULL,                 -- no prior state
    '{"order_id": 9001, "total": 59.99, "status": "placed"}',
    NOW()
);

-- 2. Log an email update on that same request
INSERT INTO audit_log (id, operation_id, user_id, action_type, entity_type, entity_id, old_value, new_value, created_at)
VALUES (
    1002,
    'req-abc-123',        -- same operation_id — both events from the same request
    42,
    'UPDATE_EMAIL',
    'user',
    42,
    '{"email": "old@example.com"}',
    '{"email": "new@example.com"}',
    NOW()
);

-- 3. Query: everything that happened in one request
SELECT action_type, entity_type, entity_id, old_value, new_value, created_at
FROM audit_log
WHERE operation_id = 'req-abc-123'
ORDER BY created_at;

-- 4. Query: full history for a specific order
SELECT user_id, action_type, old_value, new_value, created_at
FROM audit_log
WHERE entity_type = 'order'
  AND entity_id   = 9001
ORDER BY created_at;

-- 5. Query: all actions by a specific user in the last 7 days
SELECT action_type, entity_type, entity_id, created_at
FROM audit_log
WHERE user_id    = 42
  AND created_at >= NOW() - INTERVAL '7 days'
ORDER BY created_at DESC;
```

### Design Considerations

- **Never delete or update audit rows** — the point is an immutable history.
- **Index** `(entity_type, entity_id)` and `(user_id, created_at)` for common query patterns.
- **Partition by `created_at`** (see section 3) — audit tables grow indefinitely; partitioning keeps old data manageable.
- For high-write systems, consider writing audit events to a **message queue** (Kafka, SQS) and inserting asynchronously so the critical path isn't blocked.

---

## 3. Partitioning Strategy

**Partitioning** = splitting one logical table into multiple physical pieces (partitions) so the DB can skip irrelevant data entirely.

### Why It Helps

| Benefit | How |
|---|---|
| **Query pruning** | When your `WHERE` clause includes the partition key, the DB skips entire partitions — reads far less data |
| **Maintenance** | Drop old data instantly by dropping a partition instead of running a slow `DELETE` |
| **Parallel I/O** | Different partitions can live on different disks/nodes |

---

### Strategy A — Range Partition by Date

Best default for logs, events, and time-series data.

```sql
-- Postgres declarative partitioning
CREATE TABLE audit_log (
    id           BIGINT        NOT NULL,
    operation_id VARCHAR(64),
    user_id      BIGINT,
    action_type  VARCHAR(64)   NOT NULL,
    entity_type  VARCHAR(64),
    entity_id    BIGINT,
    old_value    JSONB,
    new_value    JSONB,
    created_at   TIMESTAMP     NOT NULL
) PARTITION BY RANGE (created_at);

-- Create one partition per month
CREATE TABLE audit_log_2024_01 PARTITION OF audit_log
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE audit_log_2024_02 PARTITION OF audit_log
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

CREATE TABLE audit_log_2024_03 PARTITION OF audit_log
    FOR VALUES FROM ('2024-03-01') TO ('2024-04-01');

-- This query only touches audit_log_2024_01 — all other partitions are skipped
SELECT * FROM audit_log
WHERE created_at BETWEEN '2024-01-01' AND '2024-01-31';

-- Drop old data instantly (vs. slow DELETE on millions of rows)
DROP TABLE audit_log_2024_01;
```

**When to use:** Any table where queries almost always filter by date/time — logs, orders, events, metrics.

---

### Strategy B — Hash Partition by user_id

Best when queries always filter by user (e.g. "all events for user X") and data doesn't have a natural time skew.

```sql
CREATE TABLE audit_log (
    id           BIGINT        NOT NULL,
    user_id      BIGINT,
    action_type  VARCHAR(64)   NOT NULL,
    created_at   TIMESTAMP     NOT NULL
) PARTITION BY HASH (user_id);

-- Spread data across 4 partitions evenly
CREATE TABLE audit_log_p0 PARTITION OF audit_log
    FOR VALUES WITH (MODULUS 4, REMAINDER 0);

CREATE TABLE audit_log_p1 PARTITION OF audit_log
    FOR VALUES WITH (MODULUS 4, REMAINDER 1);

CREATE TABLE audit_log_p2 PARTITION OF audit_log
    FOR VALUES WITH (MODULUS 4, REMAINDER 2);

CREATE TABLE audit_log_p3 PARTITION OF audit_log
    FOR VALUES WITH (MODULUS 4, REMAINDER 3);

-- This only hits the partition where user_id % 4 = 2
SELECT * FROM audit_log WHERE user_id = 42;
```

**When to use:** Multi-tenant systems, user-centric data where you need even data distribution.

---

### Strategy C — Composite (Range + Hash)

For very large tables: partition by date first (range), then sub-partition by user_id (hash).

```sql
CREATE TABLE audit_log (
    id         BIGINT     NOT NULL,
    user_id    BIGINT,
    created_at TIMESTAMP  NOT NULL
) PARTITION BY RANGE (created_at);

CREATE TABLE audit_log_2024_01 PARTITION OF audit_log
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01')
    PARTITION BY HASH (user_id);

CREATE TABLE audit_log_2024_01_p0 PARTITION OF audit_log_2024_01
    FOR VALUES WITH (MODULUS 4, REMAINDER 0);
-- ... create p1, p2, p3 similarly
```

---

### Partitioning Strategy Comparison

| Strategy | Partition Key | Best For | Drop Old Data? |
|---|---|---|---|
| Range by date | `created_at` | Logs, events, time-series | Yes — drop whole month |
| Hash by user_id | `user_id` | Multi-tenant, user-centric | No — data is mixed across time |
| Composite | `created_at` + `user_id` | Very large tables with both access patterns | Yes |

### Key Rules for Partitioning

- The partition key must be included in every `WHERE` clause that should benefit from pruning.
- Indexes defined on a partitioned table are automatically created on each partition.
- Always test with `EXPLAIN` to confirm partition pruning is actually happening.
- Automate new partition creation (monthly cron job or pg_partman) so the table doesn't stall.
