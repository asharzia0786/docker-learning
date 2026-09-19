Images

docker images
docker image ls
docker pull <image>
docker image inspect <image>
docker rmi <image>

Build

docker build -t <image>:<tag> .
docker build --build-arg VERSION=2.0 -t <image>:<tag> .

. = build context.

Containers

docker run <image>                  # create + start new container
docker run --name <name> <image>
docker run -it ubuntu bash          # interactive
docker run -d <image>               # detached
docker run -e KEY=value <image>     # runtime env var
docker run <image> <arg>            # replaces CMD args
docker ps                           # running
docker ps -a                        # all
docker start <container>
docker stop <container>
docker restart <container>
docker rm <container>

Processes / Debugging

docker attach <container>           # attach to existing main process
docker exec -it <container> bash    # start new process
docker logs <container>
docker logs -f <container>
docker inspect <container>

Troubleshooting:

docker ps -a → docker logs → docker inspect

Ports

docker run -p 5000:8080 <image>     # host:container
docker run -P <image>               # auto-publish EXPOSE ports
docker port <container>

Cleanup

docker rm <container>
docker rmi <image>
docker container prune
docker image prune
docker system prune

Dockerfile Quick Reference

FROM ubuntu:24.04             # base image
WORKDIR /app                  # working directory
COPY app.sh .                 # copy from build context
RUN chmod +x app.sh           # build-time command

ARG VERSION=1.0               # build-time variable
ENV APP_ENV=production        # environment default

EXPOSE 8080                   # document container port

RUN useradd -m devops
USER devops                    # switch process user

ENTRYPOINT ["./app.sh"]        # executable
CMD ["Production"]             # default args

ARG / ENV

docker build --build-arg VERSION=2.0 -t myapp:v2 .
docker run -e APP_ENV=development myapp:v2

ARG → build configuration
ENV → application/container environment configuration

Never bake real passwords/API keys/tokens into the image.

ENTRYPOINT + CMD

ENTRYPOINT ["./app.sh"]
CMD ["Production"]

docker run myapp
# ./app.sh Production

docker run myapp Development
# ./app.sh Development

Core Rules

docker run   = create + start NEW container
docker start = start EXISTING container
docker stop  = stop; does NOT delete
docker rm    = delete container
docker rmi   = delete image

PID 1 exits  = container stops
-d           = background, NOT keep-alive

attach       = existing process
exec         = new process

EXPOSE       = documentation
-p           = actual host port publishing

COPY         = default choice
ADD          = use only for needed extra behavior

Image        = immutable
Container    = writable instance
