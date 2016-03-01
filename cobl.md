# The CoBL container

`CoBL/build.sh` is currently only a placeholder.
The reasoning here is that the CoBL container currently doesn't have fully automated builds.
This means that manual intervention is required, and during the build process for the CoBL container 3 images will be created:

* `lingdb/cobl_stage0`
* `lingdb/cobl_stage1`
* `lingdb/cobl_stage2`

The `CoBL/stage1` directory is used to build the `{stage0,stage1}` images,
where manual intervention is required to build `stage1` from `stage0`.
The `CoBl/stage2` directory does some additional setup on top of the `stage1` image,
and has the `run.sh` script for starting the completed CoBL container.

All images used for the CoBL container are created from the
[anaconda:latest](https://hub.docker.com/r/continuumio/anaconda/) base image.

## The CoBL/stage1 setup

### Requirements

You need a checked out version of the CoBL repository residing in `CoBL/stage1/CoBL/`.
If that directroy doesn't exist you'll need to create it (by cloning the repository).
This version of the code will be used by `CoBL/stage1/build.sh`.

You'll also need a running [lingdb/postgres](postgres) container for
both `CoBL/stage1/run.sh` and `CoBL/stage2/run.sh`.

### build.sh

Before `CoBL/stage1/build.sh` runs the `docker build` command
it creates `CoBL/stage1/CoBL/ielex/local_settings.py`
as a copy of `CoBL/stage1/CoBL/ielex/local_settings.py.dist`.
The new file is than modified to fill in login data for the postgres database
and generate an entry for the `SECRET_KEY` attribute.

The `docker build` step using the `Dockerfile` uses `apt-get` to install some necessary dependencies as well as some additions found useful on 2015-11-12.
It than copies the `CoBL/stage1/CoBL` directory to `/CoBL`,
and the `configIELex2.sh` to `/`.
At the end of the `Dockerfile` `configIELex2.sh` is executed and uses `pip install` to satisfy the dependencies specified in the repositorys `REQUIREMENTS` file.

It may be useful to have the copy+sed procedure from `CoBL/stage1/build.sh`
happen in `configIELex2.sh` in the future.

The result of this build process is the `lingdb/cobl_stage0` image.

### run.sh

Executing `CoBL/stage1/run.sh` executes a bash in an instance of the `lingdb/cobl_stage0` image.
Changes done in this environment will be commited as the `lingdb/cobl_stage1` image once the process terminates.
This allows us to perform the manual setup steps on the basis of the `stage0` image.

Besides the [notes](https://github.com/lingdb/container/blob/master/CoBL/stage1/2015-11-12.notes)
that were added as a reminder for additional work in this environment,
the usual setup steps are:

1. `$ /CoBL`
2. `$ python2 manage.py syncdb`
3. `$ python2 manage.py migrate`
4. `$ python2 manage.py makemigrations`
5. `$ python2 manage.py migrate`
6. `$ python2 manage.py shell`
7. `> cd dev/andronov`
8. `> run import_csv_data.py data.csv`
9. Exit python shell
10. Exit docker bash

### Patching `lingdb/cobl_stage1`

During a development session `2015-11-12` it became appararent that it may be helpful to tweak the `stage1` setup in short iterations.
While it's certainly best to avoid this step it may be necessary and is thus documented here.

To patch the `stage1` image in place the following steps can be performed:

1. Run `$ docker run -it lingdb/cobl_stage1 bash` on the host machine.
   This will open a bash in the container that allows you to modify the `stage1` image.
2. After the modification exit the shell and use `$ docker ps -a` to find the
   `CONTAINER ID` of the container that just exited and used the `stage1` image.
3. Commit this container as the new `stage1` image using a command like
   `$ docker commit <containerId> lingdb/cobl_stage1`.
   Remember that it's necessary to rebuild the `stage2` image afterwards
   and restart the according containers to propagate the change.

## The cobl/stage2 setup

### build.sh

Executing `cobl/stage2/build.sh` uses the `lingdb/cobl_stage1:latest` image to build the `lingdb/cobl_stage2` image.
This is done by simply copying `CoBL/stage2/entrypoint.sh` to `/`
and setting it as the entrypoint.

### run.sh

`CoBL/stage2/run.sh` starts an instance of the `lingdb/cobl_stage2` image
with a name in the form of `$imageName_$(date -I)_$(pwgen 5 1)`.
The started container will be linked against the latest running instance of `lingdb/postgres`.
It is possible to pass a `test` parameter to `run.sh`
in which case the newly started container will be linked to `127.0.0.1:8080`
to make it available for local testing without having to worry about
[lingdb/nginx](nginx) instances.
