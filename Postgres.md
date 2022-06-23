# PostreSQL Database

## Creating a backup dump

### Documentation

- [https://www.postgresqltutorial.com/postgresql-backup-database/](https://www.postgresqltutorial.com/postgresql-backup-database/)

`pg_dump -h database_uri -U username -W -F p database > output.sql`

## Connecting to a database

### Using PSQL

- [documentation](https://www.postgresql.org/docs/9.2/app-psql.html)

`psql -U username -h <URI> -d database_name`

## Restore a backup dump

