# PostgreSQL development setup

**RELATED**:
- [Original instructions for passwordless-login](https://gist.github.com/p1nox/4953113)
- [Create a database super user](https://www.digitalocean.com/community/tutorials/how-to-use-postgresql-with-your-ruby-on-rails-application-on-ubuntu-14-04#create-database-user)

The following instructions will setup PostgreSQL so you can access test and development databases without a password.

## Install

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

## Add user

If you try working with your Rails project databases after a fresh pg install, you'll get an error:

```
FATAL: role "PG_USER" does not exist
```

Create a new super user in pg, substituting `PG_USER` with your username.

```bash
$ sudo -u postgres createuser -s PG_USER
```