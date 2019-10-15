# Deployment

> This document is intended for dev who intends of deploying this server

## Server

### DB

1 - Initialize the DB by running

```shell
postgres -D /usr/local/pgsql/data >logfile 2>&1 &
```

2 - Then, start the DB by running

```shell
pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start
```

#### Misc

1- List available DB using

```shell
psql -l
```

2- Drop complete DB with

```shell
drop table
```

## Knex

> Knex is a tool that enables dev to easily connect and maintain BD

1- Create a migration: knex migrate:make 'migration name'
1- Run migrations: `knex migrate:latest`
  1- Rollback migrations: `knex migrate:rollback`
1- Run seed scripts with `knex seed:run`

### Sources and help

[Knex cheatsheet](https://devhints.io/knex)
[Knex noob video](https://www.youtube.com/watch?v=GbVP4Ac2QAo&list=PL7sCSgsRZ-smPRSrim4bX5TQfRue1jKfw&index=5)
