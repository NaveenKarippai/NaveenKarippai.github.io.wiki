## Alpine Linux

Alpine Linux Docker image is used as the base image: [apk-command-examples](https://www.cyberciti.biz/faq/10-alpine-linux-apk-command-examples/)

## Build Docker Image

Navigate to docker/ subdirectory on project and run `docker build -t yellow-elephant .` to build an image named "yellow-elephant".

## Start Docker Container

Navigate to root directory of project and run `docker run -p 8000:8000 -v $PWD:/home/tux -it yellow-elephant /bin/sh` to get shell access on docker container.

The HTTP Server can be accessed on `localhost:8000`
