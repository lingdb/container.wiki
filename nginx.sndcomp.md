# The nginx.sndcomp container

The `lingdb/nginx_sndcomp` container acts as a reverse-proxy for the [lingdb/sndcomp](sndcomp) container.
In general this container works like a reduced version of the [lingdb/nginx](nginx) container.

## Requirements

The `nginx/sound` directory needs to be filled with the sound files for the `lingdb/sndcomp` container so that they can be served as static files.
Note that this is essentially the setup requirement for [lingdb/nginx](nginx).

## build.sh

Executing `nginx.sndcomp/build.sh` creates the `lingdb/nginx_sndcomp` container,
which is based on [nginx:1.9.7](https://hub.docker.com/_/nginx/).
During build, the static files from the [lingdb/sndcomp](sndcomp) container are copied into the `sndcompStatic`directory, from where they are copied into the containers static directory.
In contrast to [lingdb/nginx](nginx), this container doesn't care about a htpasswd file.

## run.sh

`nginx.sndcomp/run.sh` starts an instance of `lingdb/nginx_sndcomp` linking it against the latest running instance of [lingdb/sndcomp](sndcomp).
