# PostgreSQL DBA Practical Tasks 01–12 — Beginner-Friendly Explanation

For every task, learn the goal first, execute in a practice environment, then verify the result. Replace sample names/IPs with your lab values. Do not run destructive examples on a live production system without review and backup.

## Task 01 — Installation and initial configuration
**What:** Install PostgreSQL on Linux and confirm the server is running.
**Why:** A DBA must know whether the database service is installed, enabled at boot, healthy and reachable.
**How:** Use your Linux distribution's documented package installation method; then check `psql --version`, `sudo systemctl status postgresql`, and connect with `psql`.
**Verify:** In psql run `SELECT version();`, `SHOW data_directory;`, `SHOW config_file;`, `SHOW hba_file;`, and `\conninfo`.
**Learn:** Service status and SQL connection are separate checks. A running service does not automatically mean remote access is configured.

## Task 02 — Production and testing databases
**What:** Create separate production-like and test databases with a clear owner and appropriate settings.
**Why:** Testing changes in a separate database reduces the risk of damaging important data.
**How:** Use `CREATE DATABASE` with a chosen owner/encoding/connection limit, then connect using `\c database_name`.
**Verify:** Check `\l+`, `SELECT current_database();`, database size with `pg_database_size()`, and ownership/privileges.
**Learn:** Locale and encoding are database creation choices; confirm them rather than assuming defaults.

## Task 03 — Tables, relationships and constraints
**What:** Create departments, employees, salary, attendance and project tables with keys and rules.
**Why:** Constraints stop invalid data entering the database and relationships keep connected records consistent.
**How:** Use DDL: `CREATE TABLE`, primary keys, foreign keys, UNIQUE, CHECK, DEFAULT and identity columns.
**Verify:** Use `\dt+`, `\d+ table_name`, and inspect `pg_constraint`. Test both valid inserts and an intentionally invalid insert in a safe lab.
**Learn:** A primary key uniquely identifies a row; a foreign key points to a valid parent row; a CHECK enforces a rule such as salary >= 0.

## Task 04 — ALTER TABLE and schema changes
**What:** Add/change/rename columns, backfill missing values, then add rules or constraints.
**Why:** Business requirements change, so DBAs need to evolve tables without losing data or unexpectedly blocking applications.
**How:** Practice `ALTER TABLE ... ADD COLUMN`, `ALTER COLUMN ... TYPE`, `RENAME COLUMN`, and adding constraints after data is valid.
**Verify:** Use `\d+ table_name`, query sample rows and inspect constraints.
**Learn:** Adding a NOT NULL rule to existing data may fail if rows contain NULL. Backfill first. Large changes can lock or rewrite a table; plan and test them.

## Task 05 — INSERT, CSV and bulk loading
**What:** Insert departments/employees/salary records, capture inserted rows, import CSV and compare bulk-load approaches.
**Why:** DBAs support application data loads, migrations and recurring batch jobs.
**How:** Practice `INSERT`, multi-row INSERT, `RETURNING`, `COPY`/psql `\copy`, and `ON CONFLICT` only when the duplicate rule is understood.
**Verify:** Compare row counts, sample data, rejected rows and elapsed time.
**Learn:** Bulk import is often more efficient than many individual inserts. Make benchmark comparisons fair and use the same data/conditions.

## Task 06 — UPDATE safely
**What:** Correct employee or salary data using conditions, CASE expressions, joins and subqueries.
**Why:** Updates are common but an incorrect condition can modify thousands of rows.
**How:** First run the exact WHERE condition as a SELECT. Then use UPDATE with WHERE and RETURNING; for important changes use BEGIN and review before COMMIT.
**Verify:** Check affected rows and before/after values.
**Learn:** Never issue a broad UPDATE without confirming its scope. Keep a recovery copy or tested backup for important changes.

## Task 07 — DELETE, TRUNCATE and DROP
**What:** Compare removing selected rows, clearing a table, and removing the table object.
**Why:** These commands have very different impact and recovery options.
**How:** Practice DELETE with WHERE, TRUNCATE on a disposable table, and DROP only on test objects. Review RESTART IDENTITY, CASCADE and RESTRICT.
**Verify:** Check row counts, table existence and dependent objects.
**Learn:** DELETE removes rows; TRUNCATE clears table data efficiently; DROP removes the object. CASCADE may remove dependent objects. A transaction rollback is not a substitute for a backup in every situation.

## Task 08 — Backup and restore
**What:** Create plain SQL, schema-only, data-only, custom and directory backups; restore to a separate development database.
**Why:** Backups are useful only if they can be restored and validated.
**How:** Use `pg_dump` for logical backups, `pg_restore -l` to inspect custom/directory archives, and restore into a new database.
**Verify:** Compare table counts, sample rows, schema and constraints; record file size and restore result.
**Learn:** A logical backup is not the same as continuous WAL/PITR protection. A DBA should document recovery objectives and test restoration.

## Task 09 — Query performance and indexes
**What:** Generate sample rows, inspect a query plan, add a useful index and compare performance.
**Why:** Slow queries affect application response and server resource use.
**How:** Use `EXPLAIN (ANALYZE, BUFFERS)`, create a suitable index, run `ANALYZE`, and practice `VACUUM ANALYZE` where appropriate.
**Verify:** Compare plan, execution time, buffer activity, table/index size and statistics.
**Learn:** An index can speed reads but costs disk and can slow writes. Do not index every column; use evidence and query patterns.

## Task 10 — Transactions and locks
**What:** Use BEGIN/COMMIT/ROLLBACK/SAVEPOINT and observe one session blocking another.
**Why:** Transactions protect consistency; locks coordinate concurrent users and can cause waiting.
**How:** Open two psql sessions, update the same test row in session A without committing, then try to update it in session B. Investigate with `pg_stat_activity`, `pg_blocking_pids()` and `pg_locks`.
**Verify:** Identify blocker/waiter and resolve by committing or rolling back the lab transaction.
**Learn:** Do not terminate sessions casually. Find the blocker, understand the transaction and follow the operational process.

## Task 11 — Schema migration
**What:** Move a sample schema from version 1 to version 2 while preserving data and application compatibility.
**Why:** Production changes need planned rollout, validation and recovery.
**How:** Record current schema, check dependent views/indexes/FKs/functions, add compatible columns, backfill, validate, and use an expand-and-contract approach where possible.
**Verify:** Compare row counts/data, check constraints and dependencies, test old/new application queries.
**Learn:** A migration is more than ALTER TABLE: it includes rollout timing, locks, application behavior, backup and rollback strategy.

## Task 12 — Integrated production DBA challenge
**What:** Combine database setup, table changes, CSV import, salary correction, safe duplicate cleanup, query tuning, lock diagnosis, backup and final checks.
**Why:** Real DBA work combines multiple skills and requires careful sequencing.
**How:** Make a task plan, confirm target DB, take a backup, perform each change in a controlled order and record results.
**Verify:** Check total rows, imported rows, salary rules, duplicate business keys, query plan, active/blocking sessions, backup file and database size.
**Learn:** Do not delete duplicates blindly. Decide which row is correct, preserve/archive removed data if required, and prove the final state.

## SQL and psql quick reference
- DDL: CREATE, ALTER, DROP, TRUNCATE — define/change objects.
- DML: INSERT, UPDATE, DELETE — modify table data.
- DQL: SELECT — read/query data.
- DCL: GRANT, REVOKE — assign/remove access rights.
- TCL: BEGIN, COMMIT, ROLLBACK, SAVEPOINT — control transactions.
- psql: `\l` databases, `\c db` connect, `\dt` tables, `\d+ table` structure, `\du` roles, `\conninfo` connection.

## Task report template
For each task write: Objective; Environment/version; Commands; Explanation; Expected output; Actual output; Verification; Screenshot filename; Error and resolution; DBA lesson learned.
