# Beginner PostgreSQL DBA Learning Roadmap

For students, interns, freshers and junior DBAs.

## What does a DBA do?
A Database Administrator helps keep databases available, secure, recoverable, organized and performing well. Duties include installing/configuring database software, creating databases and roles, monitoring, backup/restore, investigating slow queries and locks, planning changes, and documenting work.

## Learning sequence
1. **Linux basics:** practice pwd, ls, cd, mkdir, cp, mv, cat, grep, tail, sudo and systemctl. Know which OS user you are and where files live.
2. **Connect:** psql --version checks the client version; systemctl status checks service status; sudo -iu postgres psql opens psql as the PostgreSQL OS account. In psql, \l lists databases, \du lists roles, \dt lists tables, \q exits.
3. **SQL groups:** DDL defines structures (CREATE/ALTER/DROP); DML changes rows (INSERT/UPDATE/DELETE); DQL reads (SELECT); DCL controls access (GRANT/REVOKE); TCL controls transactions (BEGIN/COMMIT/ROLLBACK/SAVEPOINT).
4. **Safe DBA habits:** verify database/user first, preview affected rows with SELECT, count them, use transactions where appropriate, validate results, keep recovery plan and record evidence.

## Evidence template
Task and goal • PostgreSQL version/environment • commands run • verification query/output • screenshot filename • what learned • issue/fix.

Be ready to explain what a command does, why it is used, how you verify success, and what production risk it has.
