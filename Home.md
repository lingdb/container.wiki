Welcome to the container wiki!

The basic introduction to the repository can be found in it's [README.md](https://github.com/lingdb/container/blob/master/README.md),
but container specific settings will be found here.

On the lingdb server the container setup will reside in `/srv/container` following the [FHS](http://www.pathname.com/fhs/pub/fhs-2.3.html#SRVDATAFORSERVICESPROVIDEDBYSYSTEM).
For teardown in the event of transitioning away from this setup please rever to the [teardown](teardown) page.

For lingdb images and containers we follow the following naming conventions:

* Image names will use `lingdb` as their repository, which we reserved on hub.docker.com, but currently don't use.
* Image names after the repository will use words separated by `_`.
* Besides the `latest` tag we use tags in the form of `yyyy.mm.dd`, which can be obtained by `date -I|sed -e 's/-/./g'`.
  This is to have tags specifying the build day of each image.
* An example of a complete image name would thus be `lingdb/mariadb_create:2015.11.20`.
* When running a container that we need to identify by name, the name shall be in the form of the image name with the `/` replaced by `_`.
  In addition `date -I` and `pwgen 5 1` shall be appended to that to make the name unique and to make it easily recognizable when the container was started.
* An example of a complete container name would thus be `lingdb_nginx_2015-11-20_eow7B`.
