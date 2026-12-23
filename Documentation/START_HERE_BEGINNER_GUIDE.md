# Start Here — PostgreSQL DBA Learning Path for Students and Freshers

## Before you begin
You need a Linux lab machine or EC2 server, PostgreSQL installed, a terminal such as MobaXterm, and basic comfort with commands. Practice with a non-production database.

## Understand the database layers
- **Server/instance:** the PostgreSQL service running on Linux.
- **Database:** a logical container for data and objects.
- **Schema:** a namespace inside a database (commonly `public`).
- **Table:** data organized into rows and columns.
- **Row:** one record, such as one employee.
- **Column:** one property, such as employee name or salary.
- **Role:** PostgreSQL identity used for login or permission grouping.

## Your first checks
On Linux:
```bash
hostname
uname -a
df -h
free -h
sudo systemctl status postgresql
psql --version
```
Inside psql:
```sql
SELECT version();
SELECT current_database(), current_user;
SHOW data_directory;
SHOW config_file;
SHOW hba_file;
\conninfo
\l
\du
\dt
```

## Learn SQL groups
| Group | Common commands | Use |
|---|---|---|
| DDL | CREATE, ALTER, DROP, TRUNCATE | Define/change database objects |
| DML | INSERT, UPDATE, DELETE | Add/change/remove table records |
| DQL | SELECT | Read and analyze data |
| DCL | GRANT, REVOKE | Give or remove permissions |
| TCL | BEGIN, COMMIT, ROLLBACK, SAVEPOINT | Safely control a set of changes |

## A safe DBA work pattern
1. Confirm server, database and user.
2. Read the task and understand expected outcome.
3. Inspect current schema/data before changing it.
4. Take backup when change risk warrants it.
5. Run a small controlled change.
6. Verify using SELECT, row counts, constraints or system views.
7. Commit only when correct; rollback if not.
8. Record commands, results and screenshot.

## Suggested study order
Tasks 01–02 teach setup and databases. Tasks 03–04 teach schema design and changes. Tasks 05–07 teach data changes and their risks. Task 08 teaches backup/restore. Tasks 09–10 teach performance and concurrency. Task 11 teaches planned migrations. Task 12 combines the skills like a junior DBA practical.

## How to present this project in an interview
“I practiced PostgreSQL administration in a Linux lab. I created and configured databases, designed tables with constraints, performed safe INSERT/UPDATE/DELETE operations, imported CSV data, took and restored logical backups, used EXPLAIN ANALYZE and indexes to investigate query performance, and examined blocking sessions using PostgreSQL system views. I documented the steps and verified the outcomes.”

Only describe tasks you have personally run and can explain.