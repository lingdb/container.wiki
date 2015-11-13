# The nginx container

The `lingdb.nginx` container acts as a reverse-proxy for the [lingdb.ielex2](ielex2) and [lingdb.sndcomp](sndcomp) containers.

## build.sh

Executing `nginx/build.sh` the `Dockerfile` builds the `lingdb.nginx` container on the basis of [nginx:latest](https://hub.docker.com/_/nginx/).
To achieve this the `siteconfig` file is copied to `/etc/nginx/conf.d/default.conf` and `htpasswd` is copied to `/`.

## run.sh

`nginx/run.sh` starts an instance of `lingdb.nginx` linking it against the latest running instances of [lingdb.ielex2](ielex2) and [lingdb.sndcomp](sndcomp).
The running container will have a name in the form of `$imageName.$(date -I).$(pwgen 5 1)`.

The linking implies that it's currently necessary to restart the `lingdb.nginx` container once one of it's links has changed,
to make sure it's linking against the latest version of each of the dependant containers.
It would be nice to change the setup in the future so that restarts of this container aren't necessary any more,
which is the aim of [#9](../issues/9).
