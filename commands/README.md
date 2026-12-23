# Commands and scripts

Keep task scripts named Task01.sql through Task12.sql and Linux helpers under linux/.

Before running: connect to a practice DB, check SELECT current_database(), read the whole script, inspect destructive statements and save output to a task log.

## psql essentials
- \l list databases
- \c dbname connect to a database
- \du list roles
- \dt list tables in current schema
- \d+ table_name describe table
- \conninfo show connection information
- \timing on show query timing
- \q quit psql

Examples are learning material. Adjust OS package names, paths, DB names and roles for your environment.
