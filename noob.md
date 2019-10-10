# Noob

> This document is intended for any noob trying to start this project

## Server

### DB

1 - Initialize the DB by running

```shell
postgres -D /usr/local/pgsql/data >logfile 2>&1 &
```

2 - Then, start the DB by running

```shell
pg_ctl -D /usr/local/var/postgres start
```
