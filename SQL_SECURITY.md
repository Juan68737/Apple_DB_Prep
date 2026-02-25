# SQL Security — Interview Reference

---

## Table of Contents
1. [SQL Injection](#1-sql-injection)
2. [Principle of Least Privilege](#2-principle-of-least-privilege)
3. [Role-Based Access Control (RBAC)](#3-role-based-access-control-rbac)
4. [Sensitive Data Protection](#4-sensitive-data-protection)
5. [Row-Level Security (RLS)](#5-row-level-security-rls)
6. [Common Interview Questions](#6-common-interview-questions)

---

## 1. SQL Injection

### What Is It?

SQL injection happens when user-supplied input is concatenated directly into a SQL query. The attacker's input becomes part of the query logic instead of just a value.

### Classic Example

**Vulnerable (string concatenation):**

```python
# Python — NEVER do this
user_input = "1 OR 1=1"
query = "SELECT * FROM users WHERE id = " + user_input
# Executes: SELECT * FROM users WHERE id = 1 OR 1=1
# Returns every row in the table
```

**Worse — dropping a table:**

```python
user_input = "1; DROP TABLE users; --"
query = "SELECT * FROM users WHERE id = " + user_input
# Executes: SELECT * FROM users WHERE id = 1;
#           DROP TABLE users;
#           -- (rest is commented out)
```

**Bypassing a login:**

```python
# Attacker enters: ' OR '1'='1
username = "' OR '1'='1"
password = "anything"
query = f"SELECT * FROM users WHERE username = '{username}' AND password = '{password}'"
# Executes: SELECT * FROM users WHERE username = '' OR '1'='1' AND password = 'anything'
# '1'='1' is always true → returns all users → attacker is logged in
```

---

### Fix 1 — Parameterized Queries (Prepared Statements)

The DB driver handles escaping. User input is always treated as a **value**, never as SQL syntax.

```python
# Python (sqlite3 / psycopg2)
cursor.execute("SELECT * FROM users WHERE id = %s", (user_input,))

# Python (sqlite3 uses ? placeholder)
cursor.execute("SELECT * FROM users WHERE id = ?", (user_input,))
```

```java
// Java — PreparedStatement
PreparedStatement stmt = conn.prepareStatement(
    "SELECT * FROM users WHERE id = ?"
);
stmt.setInt(1, userId);
ResultSet rs = stmt.executeQuery();
```

```sql
-- PostgreSQL — server-side prepared statement
PREPARE get_user (INT) AS
    SELECT * FROM users WHERE id = $1;

EXECUTE get_user(42);
```

---

### Fix 2 — Stored Procedures

Logic lives in the DB, inputs are always parameters.

```sql
CREATE PROCEDURE GetUserById(IN p_id INT)
BEGIN
    SELECT id, name, email FROM users WHERE id = p_id;
END;

-- Call it — no way to inject here
CALL GetUserById(42);
```

---

### Fix 3 — ORM (Object-Relational Mapper)

ORMs parameterize by default.

```python
# SQLAlchemy (Python) — safe
user = session.query(User).filter(User.id == user_input).first()

# Django ORM — safe
user = User.objects.get(id=user_input)

# DANGER: raw() with string formatting bypasses ORM protection
User.objects.raw(f"SELECT * FROM users WHERE id = {user_input}")  # still vulnerable!
```

---

### Types of SQL Injection

| Type | How It Works | Example Goal |
|---|---|---|
| **Classic** | Injected SQL returns data directly | Dump entire `users` table |
| **Blind Boolean** | No data returned; attacker infers T/F from app behavior | `AND 1=1` vs `AND 1=2` changes response |
| **Blind Time-based** | Attacker infers T/F from response delay | `AND SLEEP(5)` — if page is slow, condition was true |
| **Second-order** | Payload stored in DB, executed later when retrieved | Username stored as `admin'--`, injected when used in a later query |
| **Out-of-band** | Data exfiltrated via DNS/HTTP requests triggered by SQL | `xp_cmdshell`, `LOAD_FILE()` |

---

### SQL Injection Prevention Checklist

| Defense | Prevents |
|---|---|
| Parameterized queries / prepared statements | Classic, blind, second-order injection |
| Stored procedures (with params) | Classic injection |
| ORM (used correctly) | Classic injection |
| Input validation / allowlisting | Limits attack surface |
| Least privilege DB accounts | Limits blast radius if injection succeeds |
| Web Application Firewall (WAF) | Catches common patterns (not a substitute for parameterization) |
| Error handling — never expose DB errors | Prevents attacker from learning schema/DB type |

---

## 2. Principle of Least Privilege

**Rule:** Every user, application, and service should have only the minimum permissions needed to do their job — nothing more.

### Why It Matters

If an attacker exploits a vulnerability (SQL injection, compromised credential), the damage is limited by what that account can actually do.

| Account | Should Have | Should NOT Have |
|---|---|---|
| App DB user | `SELECT`, `INSERT`, `UPDATE`, `DELETE` on specific tables | `DROP TABLE`, `CREATE`, `GRANT`, access to other schemas |
| Reporting/analytics user | `SELECT` only | Any write permissions |
| Migration user | `ALTER TABLE`, `CREATE`, `DROP` | Used only during migrations, disabled otherwise |
| DBA | Full access | Shared credentials — each DBA should have their own account |

### SQL Example

```sql
-- Create a limited app user
CREATE USER app_user WITH PASSWORD 'strongpassword';

-- Grant only what the app needs
GRANT SELECT, INSERT, UPDATE, DELETE ON orders   TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON users    TO app_user;
GRANT SELECT                          ON products TO app_user;

-- Explicitly deny anything sensitive
REVOKE ALL ON payments FROM app_user;

-- Create a read-only reporting user
CREATE USER reporting_user WITH PASSWORD 'anotherpassword';
GRANT SELECT ON ALL TABLES IN SCHEMA public TO reporting_user;
```

---

## 3. Role-Based Access Control (RBAC)

Instead of granting permissions directly to individual users, assign permissions to **roles**, then assign roles to users.

### Why RBAC

- Easier to manage at scale (change one role, affects all members)
- Consistent permissions across users with the same job function
- Easy to onboard/offboard (grant or revoke a role)

### SQL Example

```sql
-- Define roles
CREATE ROLE read_only;
CREATE ROLE app_writer;
CREATE ROLE data_admin;

-- Assign permissions to roles
GRANT SELECT ON ALL TABLES IN SCHEMA public TO read_only;

GRANT SELECT, INSERT, UPDATE, DELETE ON orders  TO app_writer;
GRANT SELECT, INSERT, UPDATE, DELETE ON users   TO app_writer;

GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO data_admin;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO data_admin;

-- Assign roles to users
CREATE USER alice WITH PASSWORD 'pw1';
CREATE USER bob   WITH PASSWORD 'pw2';
CREATE USER carol WITH PASSWORD 'pw3';

GRANT read_only  TO alice;   -- analyst, read only
GRANT app_writer TO bob;     -- backend service account
GRANT data_admin TO carol;   -- DBA

-- Revoke a role (offboarding)
REVOKE app_writer FROM bob;
```

### Checking Permissions

```sql
-- See what roles a user has (Postgres)
SELECT rolname FROM pg_roles
JOIN pg_auth_members ON pg_roles.oid = pg_auth_members.roleid
JOIN pg_roles r2 ON r2.oid = pg_auth_members.member
WHERE r2.rolname = 'bob';

-- See table-level grants
SELECT grantee, privilege_type, table_name
FROM information_schema.role_table_grants
WHERE table_name = 'orders';
```

---

## 4. Sensitive Data Protection

### Password Storage — Never Store Plaintext

```sql
-- BAD: storing plain text or reversible encryption
INSERT INTO users (email, password) VALUES ('user@example.com', 'mypassword123');

-- GOOD: store a salted hash (done in application layer)
-- Python example using bcrypt
import bcrypt

hashed = bcrypt.hashpw(b'mypassword123', bcrypt.gensalt())
# Store hashed — looks like: $2b$12$...

-- Verify at login (never decrypt — re-hash and compare)
bcrypt.checkpw(b'mypassword123', hashed)  -- returns True/False
```

**Rules:**
- Use a slow, salted hashing algorithm: **bcrypt**, **argon2**, or **scrypt**
- Never use MD5 or SHA-1 for passwords (too fast — brute-forceable)
- Never store the plain password, even temporarily

---

### Encrypting Sensitive Columns

For fields like SSN, credit card numbers, health data:

```sql
-- Postgres: pgcrypto extension
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Store encrypted
INSERT INTO patients (name, ssn)
VALUES (
    'Alice',
    pgp_sym_encrypt('123-45-6789', 'encryption_key_from_vault')
);

-- Retrieve and decrypt
SELECT name,
       pgp_sym_decrypt(ssn::bytea, 'encryption_key_from_vault') AS ssn
FROM patients
WHERE name = 'Alice';
```

**Key management rules:**
- The encryption key must **not** be stored in the database itself
- Use a secrets manager (AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager)
- Rotate keys periodically

---

### Data Masking for Non-Production Environments

Never copy production PII into dev/staging. Mask it:

```sql
-- Replace real data with fake data when seeding lower environments
UPDATE users
SET email = 'user_' || id || '@test.example.com',
    phone = '555-0100',
    ssn   = '000-00-' || LPAD(id::TEXT, 4, '0');
```

---

### PII Columns to Watch

| Data Type | Risk | Mitigation |
|---|---|---|
| Passwords | Credential theft | bcrypt/argon2 hash |
| SSN / National ID | Identity theft | Encrypt at rest, mask in non-prod |
| Credit card numbers | Financial fraud | Tokenize (never store full PAN) |
| Email / phone | Spam, phishing | Encrypt or mask in non-prod |
| Health records | HIPAA violation | Encrypt, strict RBAC, audit log |

---

## 5. Row-Level Security (RLS)

RLS lets you restrict which **rows** a user can see or modify — enforced at the DB layer, not the app layer.

### Use Case — Multi-tenant SaaS

Every tenant should only see their own data. Without RLS this is enforced only in application code — a bug there exposes all tenants.

```sql
-- Enable RLS on the table
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- Policy: users can only see rows where tenant_id matches their setting
CREATE POLICY tenant_isolation ON orders
    USING (tenant_id = current_setting('app.current_tenant_id')::INT);

-- In application code, set the tenant before querying
SET app.current_tenant_id = '42';
SELECT * FROM orders;  -- automatically filtered to tenant 42 only
```

### Use Case — Users Can Only See Their Own Records

```sql
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;

-- Allow users to SELECT only their own messages
CREATE POLICY user_select_own ON messages
    FOR SELECT
    USING (user_id = current_user_id());

-- Allow users to INSERT only rows with their own user_id
CREATE POLICY user_insert_own ON messages
    FOR INSERT
    WITH CHECK (user_id = current_user_id());
```

### Bypassing RLS (Superuser / BYPASSRLS)

```sql
-- Superusers bypass RLS by default
-- To make RLS apply to table owners too:
ALTER TABLE orders FORCE ROW LEVEL SECURITY;

-- Grant a role the ability to bypass RLS (e.g. for DBA maintenance)
ALTER ROLE admin_user BYPASSRLS;
```

---

## 6. Common Interview Questions

**Q: What is SQL injection and how do you prevent it?**
SQL injection occurs when user input is concatenated into a SQL string, allowing the input to alter the query's logic. Prevent it with parameterized queries / prepared statements, ORMs (used correctly), stored procedures, and least-privilege DB accounts.

**Q: What's the difference between authentication and authorization in a DB context?**
- **Authentication** = verifying identity (DB username + password, mTLS certificate)
- **Authorization** = what that identity is allowed to do (GRANT/REVOKE, RBAC, RLS)

**Q: If a service is compromised via SQL injection, what limits the blast radius?**
Least privilege — if the app's DB user only has `SELECT/INSERT/UPDATE/DELETE` on specific tables and cannot `DROP`, `CREATE`, or access other schemas, the attacker's reach is bounded.

**Q: How do you store passwords securely?**
Hash them with a slow, salted algorithm (bcrypt, argon2, scrypt). Never store plaintext, never use MD5/SHA-1 for passwords. At login, re-hash the input and compare — never decrypt.

**Q: What is Row-Level Security and when would you use it?**
RLS enforces data visibility rules at the database layer. Use it in multi-tenant systems so each tenant is isolated even if application-level filtering has a bug, or to ensure users can only access their own records.

**Q: What's the risk of giving an app's DB account `DROP TABLE` permission?**
A successful SQL injection attack (or any bug) could destroy entire tables. App accounts should never have DDL permissions — those belong only to migration tooling, used only during deploys.

**Q: How do you protect sensitive columns like SSNs or credit card numbers?**
Encrypt them at rest using a key stored outside the DB (secrets manager). Never store full credit card PANs — tokenize them. Mask PII in non-production environments. Log access to sensitive data in the audit log.
