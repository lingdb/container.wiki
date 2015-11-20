# The nginx container

The `lingdb/nginx` container acts as a reverse-proxy for the [lingdb/ielex2](ielex2) and [lingdb/sndcomp](sndcomp) containers.

## Requirements

The `nginx/sound` directory needs to be filled with the sound files for the `lingdb/sndcomp` container, so that nginx can serve these static files.

## build.sh

Executing `nginx/build.sh` the `Dockerfile` builds the `lingdb/nginx` container on the basis of [nginx:1.9.7](https://hub.docker.com/_/nginx/).
To achieve this the `siteconfig` file is copied to `/etc/nginx/conf.d/default.conf` and `htpasswd` is copied to `/`.
`build.sh` also fills the `ielexStatic` and `sndcompStatic` directories by copying over the static data from the containers static directories.
These static directories are than copied into the container, as is the `htpasswd` file.

## run.sh

`nginx/run.sh` starts an instance of `lingdb/nginx` linking it against the latest running instances of [lingdb/ielex2](ielex2) and [lingdb/sndcomp](sndcomp).
