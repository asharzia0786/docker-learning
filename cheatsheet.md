Docker Cheat Sheet — Days 1–3

Images & Builds

docker images
docker pull IMAGE
docker rmi IMAGE
docker build -t NAME:TAG .
docker build --build-arg VERSION=2.0 -t NAME:v2 .

Containers

docker run IMAGE
docker run --name NAME IMAGE
docker run -d IMAGE
docker run -it IMAGE
docker run --rm IMAGE
docker ps
docker ps -a
docker stop CONTAINER
docker start CONTAINER
docker restart CONTAINER
docker rm CONTAINER
docker rm -f CONTAINER

run = create + start new container. start = start existing stopped container.

Logs / Debug / Inspect

docker logs CONTAINER
docker logs -f CONTAINER
docker exec -it CONTAINER bash
docker attach CONTAINER
docker inspect CONTAINER
docker inspect IMAGE

Copy Files

docker cp LOCAL_FILE CONTAINER:/path/in/container
docker cp CONTAINER:/path/in/container LOCAL_PATH

Runtime Environment

docker run -e APP_ENV=Staging IMAGE
docker run -e KEY=value -e OTHER=value IMAGE

Ports

docker run -p 8080:80 IMAGE
docker run -d -p 8080:80 IMAGE
docker port CONTAINER

-p HOST_PORT:CONTAINER_PORT
EXPOSE does not publish a port.

Networks

docker network ls
docker network create NETWORK
docker network inspect NETWORK
docker network connect NETWORK CONTAINER
docker network disconnect NETWORK CONTAINER
docker network rm NETWORK

Run on a network:

docker run -d --name web --network app-network IMAGE

Two-Network Pattern

docker network create user-net
docker network create server-net

docker run -d --name frontend --network user-net -p 8080:80 FRONTEND_IMAGE
docker run -d --name backend --network user-net BACKEND_IMAGE
docker network connect server-net backend
docker run -d --name database --network server-net DATABASE_IMAGE

Host
 │ :8080
 ▼
Frontend
 │ user-net
 ▼
Backend
 │ server-net
 ▼
Database

Docker DNS

On the same user-defined network, prefer names:

web:80
backend:3000
database:5432

Avoid hardcoded container IPs.

Diagnostic Container

docker run -dit --name client --network NETWORK ubuntu bash
docker exec -it client bash

Inside:

apt update
apt install curl -y
curl http://SERVICE:PORT

Could not resolve host → investigate network membership and service/container name.

Interface Mental Model

127.0.0.1 → loopback of current network namespace
0.0.0.0   → listen on all IPv4 interfaces

Dockerfile Quick Reference

FROM ubuntu:24.04
WORKDIR /app
COPY app.sh .
RUN chmod +x app.sh
RUN useradd -m devops
ARG VERSION=1.0
ENV APP_VERSION=$VERSION
ENV APP_ENV=Production
USER devops
EXPOSE 3000
ENTRYPOINT ["./app.sh"]
CMD ["start"]

FROM       base image
WORKDIR    working directory
COPY       copy from build context
RUN        build-time command
ARG        build-time variable
ENV        runtime-default environment configuration
USER       user for subsequent RUN/runtime process
EXPOSE     intended container-port metadata
ENTRYPOINT runtime executable
CMD        default command/arguments

ENTRYPOINT + CMD

ENTRYPOINT ["./app.sh"]
CMD ["start"]

docker run IMAGE        # ./app.sh start
docker run IMAGE debug  # ./app.sh debug

ARG / ENV

ARG VERSION=1.0
ENV APP_VERSION=$VERSION

docker build --build-arg VERSION=2.0 -t app:v2 .
docker run -e APP_ENV=Development app:v2

Build Context / .dockerignore

docker build -t app:v1 .

. = build context.

Example:

.git
node_modules
.env
*.log

Targeted Cleanup

docker rm -f CONTAINER
docker network rm NETWORK
docker rmi IMAGE

Avoid blindly deleting all Docker resources.

Fast Troubleshooting

Exists?             docker ps -a
Running?            docker ps
Why exited?         docker logs CONTAINER
Configuration?      docker inspect CONTAINER
Correct network?    docker network inspect NETWORK
DNS/name correct?   test from same network
Correct port?       app config / inspect
Host mapping?       docker port CONTAINER
Correct binding?    0.0.0.0 vs 127.0.0.1
