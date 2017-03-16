# PostgreSQL development setup

The following instructions will setup PostgreSQL so you can access test and development databases without a password.

## Install

[Original instructions](https://gist.github.com/p1nox/4953113)

**TODO** - double check that these instructions work

Install PostgreSQL packages:

```bash
$ sudo apt-get install postgresql postgresql-client libpq-dev
```

## Configuration

Open up the PostgreSQL configuration file, replacing `PG_VERSION` as needed:

```
/etc/postgresql/PG_VERSION/main/pg_hba.conf
```

The following snippet includes the originally configured access commented out, followed by the new configurations required for password-less login.

```
# Database administrative login by Unix domain socket
# local   all             postgres                                peer
local   all             all                                     trust

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
# local   all             all                                     peer
local   all             all                                     trust
# IPv4 local connections:
# host    all             all             127.0.0.1/32            md5
host    all             all             127.0.0.1/32            trust
# IPv6 local connections:
# host    all             all             ::1/128                 md5
host    all             all             ::1/128                 trust
```

Now restart the PostgreSQL server:

```bash
$ sudo /etc/init.d/postgresql restart
```