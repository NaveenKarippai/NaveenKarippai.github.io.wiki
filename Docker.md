## Alpine Linux

Alpine Linux Docker image is used as the base image: [apk-command-examples](https://www.cyberciti.biz/faq/10-alpine-linux-apk-command-examples/)

## Build Docker Image

Navigate to docker/ subdirectory on project and run `docker build -t yellow-elephant .` to build an image named "yellow-elephant".

## Start Docker Container

Navigate to root directory of project and run `docker run -p 8000:8000 -v $PWD:/home/tux -it yellow-elephant /bin/sh` to get shell access on docker container.

The HTTP Server can be accessed on `localhost:8000`

## Use ssh on Docker container (share ssh keys of host machine with docker)

checkout: [volume-mounting-ssh](https://nickjanetakis.com/blog/docker-tip-56-volume-mounting-ssh-keys-into-a-docker-container)

TL;DR: pass multiple -v arguments to mount multiple volumes on a Docker container.

(Linux) : `docker run -p 8000:8000 -v $PWD:/home/tux -v ~/.ssh:/home/tux/.ssh:ro -it yellow-elephant /bin/sh`

## Reference Docs:

[Dockerfile](https://docs.docker.com/engine/reference/builder/)

[docker-cheat-sheet](https://github.com/wsargent/docker-cheat-sheet)
