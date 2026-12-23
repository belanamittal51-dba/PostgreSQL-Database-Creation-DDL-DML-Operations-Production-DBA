# Tasks 01–12: Beginner Explanation, Purpose, Process and Proof

Use a practice database and read commands before running. Exact commands vary by Linux distribution and PostgreSQL version.

## Task 01 — Installation and initial configuration
**Goal:** Install PostgreSQL, verify service, connect using psql and locate config/data files.
**Why:** A DBA checks the database is installed and healthy before operating it.
**Process:** Install with OS's official package instructions → start/enable service → check version/status → connect → run SELECT version(), SHOW data_directory, SHOW config_file, SHOW hba_file.
**Proof:** OS/version, service status, successful psql and SHOW output. Service names/paths vary by OS.

## Task 02 — Production and testing databases
**Goal:** Create separate databases, set owner/settings and verify access.
**Why:** Testing separately reduces risk to production data.
**Process:** Create a least-privilege owner role → create DBs with intended owner/encoding → inspect with \l+ and pg_database_size() → connect to each.
**Proof:** Listing, owner/encoding/settings and successful connections. Avoid SUPERUSER for application users.

## Task 03 — Tables and constraints
**Goal:** Create departments, employees, salary, attendance and project tables with keys/constraints.
**Why:** Constraints protect data quality and relationships.
**Terms:** PRIMARY KEY identifies each row; FOREIGN KEY links tables; UNIQUE prevents repeated values; CHECK validates a rule; DEFAULT supplies a value; identity generates IDs.
**Process:** Parent tables first → child tables → valid sample data → inspect with \d+ and pg_constraint.
**Proof:** Structures, constraint output and ER relationship notes. FK columns do not automatically get indexes.

## Task 04 — ALTER TABLE
**Goal:** Add/change/rename columns and apply constraints.
**Why:** Business requirements change; schema updates must protect data and applications.
**Process:** Inspect first → add nullable column → backfill → verify no NULLs → add NOT NULL/CHECK → inspect again.
**Proof:** Before/after \d+, data checks and constraints. Large production changes may lock or rewrite tables; plan carefully.

## Task 05 — INSERT and bulk loading
**Goal:** Add rows, use RETURNING, import CSV and handle duplicates.
**Why:** DBAs support data loads and verify quality/performance.
**Process:** Insert small sample → RETURNING generated values → validate counts → COPY/\copy CSV → define unique key and deliberate ON CONFLICT behavior.
**Proof:** Counts, returned IDs, import result and timing. Server COPY reads server files; psql \copy reads client files.

## Task 06 — UPDATE and correction
**Goal:** Correct rows using WHERE, CASE, joins and subqueries.
**Why:** Production corrections must affect only intended records.
**Process:** SELECT with same filter first → count → BEGIN → UPDATE RETURNING → verify → COMMIT or ROLLBACK.
**Proof:** Before/after values and affected row count. UPDATE without WHERE changes every row.

## Task 07 — DELETE, TRUNCATE and DROP
**Goal:** Understand deleting selected rows, clearing a table and removing a table.
**Why:** Each operation has different data-loss/dependency risk.
**Process:** Use disposable table → practice DELETE WHERE, TRUNCATE, identity restart and DROP → inspect dependencies and rollback where supported.
**Proof:** Counts before/after and object state. CASCADE can remove dependent objects; verify target and backup first.

## Task 08 — Backup and restore
**Goal:** Create plain, schema-only, data-only, custom and directory backups; restore separately.
**Why:** Backup is useful only when restoration and validation work.
**Process:** Dump → inspect file sizes → pg_restore -l custom archive → restore into separate test DB → compare schema/counts.
**Proof:** Backup files, restore output and row-count validation. Logical dumps alone are not PITR; production recovery may need WAL and a recovery plan.

## Task 09 — Performance
**Goal:** Generate test data, use EXPLAIN ANALYZE, evaluate index, statistics and maintenance.
**Why:** DBAs diagnose slow queries with evidence.
**Process:** Record baseline → inspect plan → add suitable index → ANALYZE → compare plan/time → consider VACUUM ANALYZE.
**Proof:** Before/after plan, timings and index. EXPLAIN ANALYZE executes the query; indexes use storage and can slow writes.

## Task 10 — Transactions and locks
**Goal:** Practice transaction commands and diagnose a blocked session using two psql sessions.
**Why:** Locks protect consistency, but blocking can hurt app response.
**Process:** Session A locks/updates a test row → session B tries same row → inspect pg_stat_activity, pg_blocking_pids() and pg_locks → resolve controlled lab blocker.
**Proof:** Two-session evidence and blocking diagnosis. Do not terminate production sessions without checking impact/approval.

## Task 11 — Schema migration
**Goal:** Evolve schema while considering existing rows, apps and dependencies.
**Why:** Safe migrations reduce outages and data loss.
**Process:** Record baseline → test migration → add compatible objects → backfill → validate → plan app dependency and recovery.
**Proof:** Before/after schema, migration script and validation. Large active systems often need staged expand/backfill/contract.

## Task 12 — Integrated DBA challenge
**Goal:** Combine database/schema, 20K CSV import, 500 salary corrections, duplicate review, tuning, blocking, backup and final validation.
**Why:** Demonstrates an end-to-end DBA workflow.
**Process:** Test environment → baseline → approved change steps → verify each → backup → validate counts, duplicates, negative salaries, size and performance.
**Proof:** Scripts, genuine screenshots, logs, backup/restore check and final report. Never delete suspected duplicates blindly; inspect and document a cleanup rule first.

## Final checklist
Original assignment • task scripts/logs • plain-language explanation • verification output • genuine Task01–12 screenshots • restore tested • no secrets committed • README setup and safety notes.
