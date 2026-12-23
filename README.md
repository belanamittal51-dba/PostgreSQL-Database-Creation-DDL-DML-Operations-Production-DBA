# PostgreSQL Database Creation, DDL/DML Operations & Production DBA Practical

**Beginner → Junior DBA → Fresher → Intern | PostgreSQL | Linux | Hands-on Tasks 01–12**

A step-by-step learning portfolio for students and entry-level database professionals. Each task explains **what to do, why it matters, how to run it, how to verify it, and what DBA safety habit to practice**.

## Who should use this?
- Students learning PostgreSQL and SQL fundamentals
- Freshers preparing for PostgreSQL DBA interviews
- Junior DBAs and database support interns
- Learners practicing Linux, MobaXterm and database troubleshooting

## How to use this repository
1. Read the task explanation before running commands.
2. Confirm your target server/database with `\conninfo`.
3. Run one command or section at a time and understand the output.
4. Verify every change with SELECT, psql meta-commands or system views.
5. Save genuine screenshots and notes in `Screenshots/Evidence/`.
6. Practice destructive commands only in a lab/test database.

## Tasks 01–12 learning roadmap
| Task | Topic | Learning outcome |
|---|---|---|
| 01 | Installation & initial configuration | Install PostgreSQL, service controls, psql, config and connectivity |
| 02 | Production/testing databases | Create databases, ownership, encoding, connection limit and validation |
| 03 | Tables, keys & constraints | Design related tables and enforce data quality |
| 04 | ALTER TABLE | Safely change schema, backfill values and add constraints |
| 05 | INSERT & bulk loading | Insert records, CSV/COPY, RETURNING, duplicates and speed comparison |
| 06 | UPDATE | Correct data using WHERE, CASE, joins and transaction safety |
| 07 | DELETE/TRUNCATE/DROP | Understand deletion scope, identity reset and dependency risks |
| 08 | Backup & restore | Create backup formats, restore to another DB and compare results |
| 09 | Performance & indexes | EXPLAIN ANALYZE, indexes, statistics and vacuum basics |
| 10 | Transactions & locks | Commit/rollback, blocking sessions and lock investigation |
| 11 | Schema migration | Plan table changes, dependencies, rollout and recovery |
| 12 | Integrated DBA challenge | Combine import, data correction, deduplication, tuning, locks and backup |

## Main practice tables
The employee-management lab uses `departments`, `employees`, `employee_salary`, `attendance`, `projects`, and `employee_projects`. Start by learning what each table stores and how its keys connect.

## Repository folders
- `Original_Task_Instructions/` — original Task 01–12 instructions
- `SQL_Scripts/` — SQL practice scripts
- `Documentation/` — beginner guide, task explanations and notes
- `CSV_Files/` — import data
- `Linux_Scripts/` — helper scripts
- `Screenshots/Evidence/` — genuine practical screenshots
- `Logs/` — results, timings and task notes

## DBA safety checklist
- Check database/host before changes: `\conninfo`
- Use a WHERE clause and inspect affected rows for UPDATE/DELETE.
- Use transactions for changes that need review.
- Take and verify backups before major changes.
- Do not grant SUPERUSER unnecessarily.
- Never upload passwords, private keys, AWS credentials or secret connection strings.
- A command succeeding is not enough: verify the result.

See **Documentation/START_HERE_BEGINNER_GUIDE.md** and **Documentation/TASKS_01_TO_12_EXPLAINED.md** for the learning explanations.