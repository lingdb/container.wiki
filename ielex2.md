# The ielex2 container

`ielex2/build.sh` is currently only a placeholder.
The reasoning here is that the ielex2 container currently doesn't have fully automated builds.
This means that manual intervention is required, and during the build process for the ielex2 container 3 images will be created:

* `lingdb/ielex2_stage0`
* `lingdb/ielex2_stage1`
* `lingdb/ielex2_stage2`

The `ielex2/stage1` directory is used to build the `{stage0,stage1}` images,
where manual intervention is required to build `stage1` from `stage0`.
The `ielex2/stage2` directory does some additional setup on top of the `stage1` image, and has the `run.sh` script for starting the completed ielex2 container.

All images used for the ielex2 container are created from the
[anaconda:latest](https://hub.docker.com/r/continuumio/anaconda/) base image.

## The ielex2/stage1 setup

### Requirements

You need a checked out version of the ielex2 repository residing in `ielex2/stage1/ielex2/`. If that directroy doesn't exist you'll need to create it (by cloning the repository).
This version of the code will be used by `ielex2/stage1/build.sh`.

You'll also need a running [lingdb/postgres](postgres) container for
both `ielex2/stage1/run.sh` and `ielex2/stage2/run.sh`.

### build.sh

Before `ielex2/stage1/build.sh` runs the `docker build` command
it creates `ielex2/stage1/ielex2/local_settings.py`
as a copy of `ielex2/stage1/ielex2/local_settings.py.dist`.
The new file is than modified to fill in login data for the postgres database
and generate an entry for the `SECRET_KEY` attribute.

The `docker build` step using the `Dockerfile` uses `apt-get` to install some necessary dependencies as well as some additions found useful on 2015-11-12.
It than copies the `ielex2/stage1/ielex2` directory to `/ielex2`,
and the `configIELex2.sh` to `/`.
At the end of the `Dockerfile` `configIELex2.sh` is executed and uses `pip install` to satisfy the dependencies specified in the repositorys `REQUIREMENTS` file.

It may be useful to have the copy+sed procedure from `ielex2/stage1/build.sh`
happen in `configIELex2.sh` in the future.

The result of this build process is the `lingdb/ielex2_stage0` image.

### run.sh

Executing `ielex2/stage1/run.sh` executes a bash in an instance of the `lingdb/ielex2_stage0` image.
Changes done in this environment will be commited as the `lingdb/ielex2_stage1` image once the process terminates.
This allows us to perform the manual setup steps on the basis of the `stage0` image.

Besides the [notes](https://github.com/lingdb/container/blob/master/ielex2/stage1/2015-11-12.notes)
that were added as a reminder for additional work in this environment,
the usual setup steps are:

1. `$ /ielex2`
2. `$ python2 manage.py syncdb`
3. `$ python2 manage.py migrate`
4. `$ python2 manage.py makemigrations`
5. `$ python2 manage.py migrate`
6. `$ python2 manage.py shell`
7. `> cd dev/andronov`
8. `> run import_csv_data.py data.csv`
9. Exit python shell
10. Exit docker bash

### Patching `lingdb/ielex2_stage1`

During a development session `2015-11-12` it became appararent that it may be helpful to tweak the `stage1` setup in short iterations.
While it's certainly best to avoid this step it may be necessary and is thus documented here.

To patch the `stage1` image in place the following steps can be performed:

1. Run `$ docker run -it lingdb/ielex2_stage1 bash` on the host machine.
   This will open a bash in the container that allows you to modify the `stage1` image.
2. After the modification exit the shell and use `$ docker ps -a` to find the
   `CONTAINER ID` of the container that just exited and used the `stage1` image.
3. Commit this container as the new `stage1` image using a command like
   `$ docker commit <containerId> lingdb/ielex2_stage1`.
   Remember that it's necessary to rebuild the `stage2` image afterwards
   and restart the according containers to propagate the change.

## The ielex2/stage2 setup

### build.sh

Executing `ielex2/stage2/build.sh` uses the `lingdb/ielex2_stage1:latest` image to build the `lingdb/ielex2_stage2` image.
This is done by simply copying `ielex2/stage2/entrypoint.sh` to `/`
and setting it as the entrypoint.

### run.sh

`ielex2/stage2/run.sh` starts an instance of the `lingdb/ielex2_stage2` image
with a name in the form of `$imageName_$(date -I)_$(pwgen 5 1)`.
The started container will be linked against the latest running instance of `lingdb/postgres`.
It is possible to pass a `test` parameter to `run.sh`
in which case the newly started container will be linked to `127.0.0.1:8080`
to make it available for local testing without having to worry about
[lingdb/nginx](nginx) instances.
