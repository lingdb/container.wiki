# The sndcomp container

The `lingdb/sndcomp` image aims to provide a specific version of the
[lingdb/soundcomparisons](https://github.com/lingdb/soundcomparisons)
project.

## Requirements

For the use of oauth2 you need a `sndcomp/client_secrets.json` file
that can be obtained from the
[google developers console](https://console.developers.google.com/).
A good description of how to get the `client_secrets.json` is also given in the
[flask-oauth](https://github.com/lingdb/flask-oauth) repository.

The `nginx/sound/` directory needs to be filled
with the soundcomparisons specific sound files,
otherwise the `lingdb/sndcomp` container will fail to serve sound files.

Make sure to have the `soundcomparisons` submodule initialized by something like
`git submodule init; git submodule update`.
The submodule will be used by both the [lingdb/nginx](nginx) container to provide static files,
and by the `build.sh` for the `lingdb/sndcomp` container itself.

An instance of the [lingdb/mariadb](mariadb) container needs to be running,
with the database schema already in place.

## build.sh

Executing `sndcomp/build.sh` performs the build of the `lingdb/sndcomp` container.
The `Dockerfile` installs some dependencies and than copies over the
`sndcomp/{{getSndcomp,entrypoint}.sh,client_secrets.json}` to `/`,
where `entrypoint.sh` will later be used as the entrypoint.
The `soundcomparisons` submodule will be copied to `/sndcomp` in the container,
and `getSndcomp.sh` will perform configuration tasks on it.
Lastly the `client_secrets.json` is moved into the `/sndcomp` directory.

## run.sh

`sndcomp/run.sh` starts the `lingdb/sndcomp` container linking it against the latest running version of [lingdb/mariadb](mariadb).
The name of the running container has the form of `$imageName_$(date -I)_$(pwgen 5 1)`.
