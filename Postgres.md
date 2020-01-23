# PostgreSQL

The Scout app persists its data in a PostgreSQL database. If you want to run the app locally on your laptop or remotely on your Heroku you will need to install Postgres, create a database, add initial objects (tables) to the database. 

## Local / Development

### Install

The Setup instructions tell you how to install Postgres (PG): [https://www.postgresql.org/download/](https://www.postgresql.org/download/) - you can confirm it is running from a command prompt:

`which psql` \
`psql --version`

### Create Role and Database

First log in as the postgres user, then create the role:

`cd FRCScout2020`

`psql postgress` \
`=> create role robotiger with login password 'robo1796';` \
`=> alter role robotiger createdb;` \
`=> \q`

Next login as the robotiger user and create the database:

`psql -d postgres -U robotiger` \
`=> create database scout2020;` \
`=> \c scout2020;` \
`=> \q`

_It is important for all developers to use the same username/password/etc so that we can share the .env file in the repository which is where local database configuration information is stored. It would be better for us to put this .env file in .gitignore so it does not live in our repository and let each developer use any configuration on their local, but for learning purposes we will keep it visible._

### Create the tables

The schema for the tables is stored in the repository in schema.sql. You can use psql to read this file and create the required database objects (tables, etc).

`psql -d scout2020 -U robotiger -a -f schema.sql`



## Heroku

Note that Heroku does not offer credentials for its free hobby plan so we will just use the default username/password (which they rotate).

