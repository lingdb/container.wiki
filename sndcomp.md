# The sndcomp container

The `lingdb.sndcomp` image aims to provide a specific version of the
[lingdb.soundcomparisons](https://github.com/lingdb/soundcomparisons)
project.

## Requirements

For the use of oauth2 you need a `sndcomp/client_secrets.json` file
that can be obtained from the
[google developers console](https://console.developers.google.com/).
A good description of how to get the `client_secrets.json` is also given in the
[flask-oauth](https://github.com/lingdb/flask-oauth) repository.

The `sndcomp/sound/` directory needs to be filled
with the soundcomparisons specific sound files,
otherwise the `lingdb.sndcomp` container will fail to serve sound files.

An instance of the [lingdb.mariadb](mariadb) container needs to be running,
with the database schema already in place.

## build.sh

Executing `sndcomp/build.sh` performs the build of the `lingdb.sndcomp` container.
The `Dockerfile` installs some dependencies and than copies over the
`sndcomp/{{getSndcomp,entrypoint}.sh,client_secrets.json}` to `/`,
where `entrypoint.sh` will later be used as the entrypoint
and `getSndcomp.sh` uses git to fetch the specified version
of the soundcomparisons project,
issues a `pip install -r` on the `requirements.txt`
and sets up the `config.py` on the basis of `config_example.py`.
Lastly it moves the `client_secrets.json` into the `/sndcomp` directory.

## run.sh

`sndcomp/run.sh` starts the `lingdb.sndcomp` container linking it against the latest running version of [lingdb.mariadb](mariadb).
The name of the running container has the form of `$imageName.$(date -I).$(pwgen 5 1)`.
