# The mariadb container

The mariadb container can be started with `mariadb/run.sh`.
`run.sh` starts an instance of [mariadb:latest](https://hub.docker.com/_/mariadb/),
passing it a root password and a database name.
If the container runs it will have a name in the form of `lingdb.mariadb.$(date -I).$(pwgen 5 1)`.
This makes sure that for every instance of the container we will know the date it was started and that containers from the same date have different suffixes.
If an exited container with a name that has `lingdb.mariadb` as a prefix is found,
the volumes of that container will be reused,
so that the database turns out to be the same after a possible update or restart of the container.

## The mariadb/create container

### build.sh

By executing `mariadb/create/build.sh`, the `lingdb.mariadb.create` image is created.
The image is build from [ubuntu:latest](https://hub.docker.com/_/ubuntu/)
and installs `mysql-client` as well as the `mariadb/create/create.sh`,
that is used as the entrypoint.

### run.sh

The container can be started by `mariadb/create/run.sh`.
The `lingdb.mariadb.create` container will be linked to a running `lingdb.mariadb` container,
and will start inserting `mariadb/create/create.sql` into the database to perform initial table setup.
If a `mariadb/create/dump.sql` is found, the container will execute that file against the database after `create.sql`
thus making it possible to insert a dump.

## The mariadb/backup container

### build.sh

`mariadb/backup/build.sh` creates the `lingdb.mariadb.backup` container from [ubuntu:latest](https://hub.docker.com/_/ubuntu/),
adding `mysql-client` and `mariadb/backup/dumpdb.sh`.
The container expects to be linked against a running `lingdb.mariadb` container,
and the `dumpdb.sh` script will create periodic backups of the `lingdb.mariadb` database.
These dumps will be named in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format,
and thus have names like `2015-11-12.sql`.
The backup script runs a loop that performs these steps:

* Create dump with current date
* Delete all dumps except the last 10
* Sleep 4 hours

### run.sh

`mariadb/backup/run.sh` starts the `lingdb.mariadb.backup` container linking it against a running `lingdb.mariadb` container.
