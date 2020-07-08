DShell is designed to work with Docker.

DShell has a Docker image you can use directly or use in a Docker 'from' statement.

You can also add DShell to an existing Dockerfile.

# Adding DShell to your Dockerfile

You can add DShell to your own Dockerfile.
This will allow you to run DShell scripts as part of the Docker deployment process as well as running DShell scripts within the final docker container.

DShell is installed into the root user (as is normal for a Docker container).

```docker
# DSHELL
#
# Changing the following no. will cause docker to install the latest dshell.
# Use this to force your Docker image to upgrade to the latest dshell.
ARG PULL_LATEST_DSHELL_INSTALL=1
# get the Linux installer
RUN wget https://github.com/bsutton/dshell/raw/master/bin/linux/dshell_install
# Make the installer executable
RUN chmod +x dshell_install
RUN echo 'installing dshell'
# run the install
RUN ./dshell_install
# add dshell to the Docker env so you can run dshell scripts whilst deployment your docker image.
ENV PATH="${PATH}":/usr/bin/dart/bin:/root/.pub-cache/bin
```

# Using the DShell docker image

A Docker image is available which can be used to create a DShell cli on your system without polluting your OS.

The docker container presents a cli with dart and DShell pre-installed so you can experiment with DShell or deploy DShell to system instances.

To use the container:

Create a volume so that your scripts are persistent:
```
docker volume create dshell_scripts
```
Attach to the DShell cli.

```
docker run -v dshell_scripts:/home/scripts --network host -it dshellfordart/dshell /bin/bash
```
vi is included in the container.

Alternatively you can install and run dshell directly from your cli:
