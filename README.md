# PostgreSQL Database Creation, DDL & DML Operations — Production DBA Practical Portfolio

**PostgreSQL • Linux • SQL • Database Administration • Practical Lab**  
*12-task hands-on project for learning, practicing and demonstrating PostgreSQL DBA fundamentals*

---

## Project Overview

This repository documents a structured PostgreSQL DBA practical assignment, from initial installation and database setup through schema design, data operations, backup and recovery, performance tuning, transaction/locking analysis, migration planning and an integrated production-style challenge.

Designed for **DBA fresher candidates and learners** building practical skills and a technical portfolio. Use it as a lab workbook: run commands in a safe test environment, capture your own output, and document what you verified.

## Learning Objectives
- Install PostgreSQL on Linux and validate service, client and configuration basics.
- Create production and test databases with appropriate ownership and settings.
- Design relational tables with keys, constraints and sound data types.
- Apply controlled schema changes using `ALTER TABLE`.
- Practice INSERT, CSV loading, bulk operations, UPDATE and DELETE safely.
- Create logical backups, restore to a separate database and validate results.
- Use `EXPLAIN`, indexes and statistics to investigate query performance.
- Observe transactions, row locks and blocking sessions across connections.
- Plan safe schema changes and execute a combined DBA troubleshooting exercise.

## Assignment Roadmap
| Task | Practical Focus | Key DBA Skills |
|---|---|---|
| 01 | Installation & initial configuration | Linux service, `psql`, config validation |
| 02 | Production and testing databases | Ownership, encoding, limits, verification |
| 03 | Relational schema and constraints | PK/FK, UNIQUE, CHECK, defaults, identity, relationships |
| 04 | Schema changes | `ALTER TABLE`, backfill, constraint rollout, impact awareness |
| 05 | Insert and bulk-load operations | INSERT, `RETURNING`, CSV, `COPY`, conflict handling |
| 06 | Safe data updates | UPDATE, CASE, joins, transactions, rollback |
| 07 | Delete and object removal | DELETE, TRUNCATE, DROP, CASCADE/RESTRICT, safety checks |
| 08 | Backup and restore | `pg_dump`, `pg_restore`, format comparison, validation |
| 09 | Performance and maintenance | `EXPLAIN ANALYZE`, indexing, statistics, VACUUM ANALYZE |
| 10 | Transactions and locking | Sessions, `pg_locks`, `pg_blocking_pids`, lock resolution |
| 11 | Schema migration | Compatibility, dependencies, expand/contract, recovery plan |
| 12 | Integrated DBA challenge | Bulk load, correction, duplicate review, performance, backup, final checks |

## Repository Layout
```text
.
├── README.md
├── Original_Task_Instructions/    # Original Task 01–12 instructions
├── Documentation/                 # Setup guide, execution notes and final report
├── SQL_Scripts/                   # Task-wise SQL scripts
├── CSV_Files/                     # Sample/import data
├── Linux_Scripts/                  # Backup and lab helper scripts
├── Screenshots/                   # Genuine practical evidence by task
│   └── Evidence/
└── Logs/                          # Lab logs and command output (no secrets)
```

## Environment & Prerequisites
- Linux VM or cloud lab (Amazon Linux or Ubuntu, according to the task)
- PostgreSQL version specified by your assignment
- SSH/terminal access such as MobaXterm
- `psql`; `pg_dump` and `pg_restore` for backup tasks
- Basic SQL and Linux command knowledge
- Sufficient disk space for generated test data and backups

## How to Work Through the Project
1. Read the original instruction file for the task before running commands.
2. Record OS, PostgreSQL version, host and lab setup (exclude credentials).
3. Use a dedicated practice database; never test destructive commands on production.
4. Execute the task in small steps and verify after each change.
5. Save SQL scripts, command output and **genuine screenshots** in matching folders.
6. Write a short result note: objective, commands, verification, issue/fix and lesson learned.
7. For data-changing or destructive work, document rollback and recovery options.

## Evidence Checklist
- [ ] Task 01 — installation, service status, version, connection and configuration
- [ ] Task 02 — database list, owner, settings, size and access checks
- [ ] Task 03 — table definitions and constraint verification
- [ ] Task 04 — before/after schema and `\\d+` output
- [ ] Task 05 — inserted/imported row counts and load comparison
- [ ] Task 06 — UPDATE results and transaction verification
- [ ] Task 07 — DELETE/TRUNCATE/DROP checks in a disposable lab
- [ ] Task 08 — backup file details, restore and row-count comparison
- [ ] Task 09 — query plan and before/after performance evidence
- [ ] Task 10 — two-session lock/blocking observation and resolution
- [ ] Task 11 — migration validation and compatibility notes
- [ ] Task 12 — final counts, integrity checks, backup and summary report

## Safety & Professional Practice
> This is a learning lab, not a production runbook. Review every command and adapt it to your environment.
- Test first in a disposable database and take a backup before risky changes.
- Avoid blind duplicate deletion; review candidate rows before cleanup.
- Be careful with `DROP`, `TRUNCATE`, `CASCADE`, mass `UPDATE` and mass `DELETE`.
- Never publish passwords, tokens, private keys, AWS credentials or secret connection strings.
- Evidence must reflect your actual lab execution; do not fabricate screenshots.
- Replace student-name and batch placeholders in submission documents before submitting.

## Portfolio Skills
PostgreSQL installation/configuration, database and schema administration, SQL DDL/DML, CSV/bulk loading, logical backup/restore, performance diagnostics, transaction and lock monitoring, migration planning, Linux workflows, verification and technical documentation.

**Project status:** 12-task learning roadmap. Add genuine screenshots, logs and results as each practical is completed.

---
Document errors with PostgreSQL version, exact error (without secrets), root cause and corrected command to show troubleshooting as well as successful execution.
