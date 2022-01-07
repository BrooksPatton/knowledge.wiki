# PostreSQL Database

## Creating a backup dump

### Documentation

- [https://www.postgresqltutorial.com/postgresql-backup-database/](https://www.postgresqltutorial.com/postgresql-backup-database/)

`pg_dump -h intent-manager-instance-1.crbq5grmrc6j.us-east-2.rds.amazonaws.com -U hsadmin -W -F p intent-manager > intent-manager-backup.sql`

## Connecting to a database

### Using PSQL

- [documentation](https://www.postgresql.org/docs/9.2/app-psql.html)

`psql -U hsadmin -h intent-manager-instance-1.crbq5grmrc6j.us-east-2.rds.amazonaws.com -d intent-manager`

## Restore a backup dump

