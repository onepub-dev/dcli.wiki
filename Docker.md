DShell is designed to work with Docker.

DShell has a Docker image you can use directly or use in a Docker 'from' statement.

You can also add DShell to an existing Dockerfile.

# Adding DShell to your Dockerfile

You can add DShell to your own Dockerfile.
This will allow you to run DShell scripts as part of the Docker deployment process as well as running DShell scripts within the final docker container.

DShell is installed into the root user (as is normal for a Docker container).
Installers exist for Linux, Windows and Mac OSX.

Just change the wget path to obtain the correct installer:

Linux path
```docker
RUN apt-get update
RUN apt-get install --no-install-recommends -y wget ca-certificates gnupg2 procps
RUN wget https://github.com/bsutton/dshell/raw/master/bin/linux/dshell_install
RUN chmod +x dshell_install
ENV PATH="${PATH}":/usr/lib/dart/bin:"${HOME}/.pub-cache/bin":"${HOME}/.dshell/bin"
RUN ./dshell_install
```


Windows path:
```docker
RUN wget https://github.com/bsutton/dshell/raw/master/bin/windows/dshell_install
# TODO correct this path
ENV PATH="${PATH}":/usr/lib/dart/bin:"${HOME}/.pub-cache/bin":"${HOME}/.dshell/bin"
RUN ./dshell_install.exe


```

Mac OSX path:
```docker
RUN wget https://github.com/bsutton/dshell/raw/master/bin/osx/dshell_install
RUN chmod +x dshell_install
# TODO correct this path
ENV PATH="${PATH}":/usr/lib/dart/bin:"${HOME}/.pub-cache/bin":"${HOME}/.dshell/bin"
RUN ./dshell_install


```

# Compiling a dart package
Now you have dart and dshell in your container you will want to import a project and compile it.
```
# now lets compile a script.
RUN mkdir -p /build/bin
RUN mkdir -p /build/lib
COPY pubspec.yaml /build
COPY bin /build/bin/
COPY lib /build/lib/
# The --install option adds the compiled script to your path.
dshell compile --install bin/<your script>
```

## Upgrading DShell in your docker image.

After building your docker image you may need to force an upgrade of the Dshell version.

You can simply recreate your docker image or to save time you can just up use this one trick (sorry) to force docker to just rebuild the Dshell install (and subsequent steps in your docker file).

Add the following line just before the call to wget.

If you want to force an upgrade of DShell just increment the no. and run docker build.


```docker
ARG PULL_LATEST_DSHELL_INSTALL=1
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
bash:/> cd /home/scripts
bash:/home/scripts> dshell create hellow.dart
```

The volume is mounted to `/home/scripts` within your dshell container.

vi is included in the container.

Alternatively you can install and run dshell directly from your cli.

# git based dependencies
dart allows you to include dependencies which are pulled from a git repo.

dependencies:
 gcloud_lib: 
    git: 
      url: git@bitbucket.org:bsutton/gcloud_lib.git
      path: gcloud_lib

If your git repository is public then you don't need to do anything special.

If your git repository is private then calling `pub get` or attempting a `dshell compile` will fail with an auth error.

If this is your scenario then you may need to make your .ssh keys available to the docker build.

This blog article provide a details on how to achieve this.

http://blog.oddbit.com/post/2019-02-24-docker-build-learns-about-secr/

The shorter summary is:

```dshell
  var repo = 'yourdockerrepo';
  var image = 'yourimage';
  var version = '1.0.0';
  setEnv('DOCKER_BUILDKIT', '1');
  'docker build --ssh default -t $repo/$image:$version .'.run;
```

With in your docker file your FIRST line MUST be:
```Dockerfile
# syntax=docker/dockerfile:1.0.0-experimental
...

RUN apt-get update
RUN apt-get install --no-install-recommends -y openssh-client

# do you dshell install stuff here

ENV GIT_REP=github.org
# Give git access to your ssh keays
RUN mkdir -m 700 /root/.ssh; 
RUN touch -m 600 /root/.ssh/known_hosts; 
RUN ssh-keyscan $GIT_REPO > /root/.ssh/known_hosts

RUN --mount=type=ssh  dshell compile bin/cmd_dispatcher.dart -o  /home/build/target/cmd_dispatcher
```



# Alpine
If you are using an Alpine based Docker image then you will need to install gclibc.

WARNING: There appear to be some issues around using alpine.
I'm seeing network errors (error 69) running pub get. These generally happen toward the end of the process but occur about 80% of the time.
You can reproduce them easily by running `pub cache repair`.
My suspicion is that its because we are installing glibc when alpine uses mu libc.

```Dockerfile
ENV GLIBC_VERSION 2.31-r0

# Download and install glibc
RUN apk add --update curl && \
  curl -Lo /etc/apk/keys/sgerrand.rsa.pub https://alpine-pkgs.sgerrand.com/sgerrand.rsa.pub && \
  curl -Lo glibc.apk "https://github.com/sgerrand/alpine-pkg-glibc/releases/download/${GLIBC_VERSION}/glibc-${GLIBC_VERSION}.apk" && \
  curl -Lo glibc-bin.apk "https://github.com/sgerrand/alpine-pkg-glibc/releases/download/${GLIBC_VERSION}/glibc-bin-${GLIBC_VERSION}.apk" && \
  apk add glibc-bin.apk glibc.apk && \
  /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc-compat/lib && \
  echo 'hosts: files mdns4_minimal [NOTFOUND=return] dns mdns4' >> /etc/nsswitch.conf && \
  apk del curl && \
  rm -rf glibc.apk glibc-bin.apk /var/cache/apk/*

# dshell requires ps command 
RUN apk add --update procps
RUN apk add --update wget

# pub requires bash and tar
RUN apk add bash
RUN apk add tar

RUN wget https://github.com/bsutton/dshell/raw/master/bin/linux/dshell_install
RUN chmod +x dshell_install
RUN ./dshell_install
ENV PATH="${PATH}:/usr/bin/dart/bin:/root/.pub-cache/bin"

```