# Connecting to a MySQL Instance

`mysql -h {{url}} -u {{username}} -p`

# Display databases

`show databases`

# connect to a database

`use {{database name}}`

# Create a user

## Create the user

`CREATE USER 'admin'@'localhost' IDENTIFIED BY '{{password}}';`

# Altering a table

## Adding a default value to a column

```sql
alter table <table name> alter column <column name> set default <value>;
```
