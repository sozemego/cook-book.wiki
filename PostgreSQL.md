Hi! This is a collection of useful knowledge related to PostgreSQL.

# Login as user
./psql.exe -U `<username>`

# Create a database
## Windows

create database `<name>`;

## Linux
`createdb <name>;`

# Extensions
## Citext (case insensitive text)
`
\c <database_name>

CREATE EXTENSION citext;
`
## uuid-ossp (uuid type)
`
\c <database_name>

CREATE EXTENSION "uuid-ossp";
`

# Generated ID
`id INTEGER GENERATED ALWAYS AS IDENTITY UNIQUE NOT NULL`

# Create new user
<postgres>\bin\createuser.exe --interactive --pwprompt -U `<db admin user name>`
