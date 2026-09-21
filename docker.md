Docker Notes — Days 1–3

Day 1 — Containers & Lifecycle

Why Docker?

Docker packages an application with its dependencies/environment so it can run consistently across systems.

Containers vs VMs

VM: includes a guest OS/kernel.

Container: shares the host Linux kernel while isolating processes, filesystem, networking, etc.

Containers are generally lighter and faster to start.

Architecture

Docker CLI → Docker Engine → containerd → runc → Linux kernel

A registry such as Docker Hub stores/distributes images.

Image vs Container

Image: immutable/read-only blueprint made of layers.

Container: instance of an image with its own writable layer.

One image can create many containers.

Lifecycle

docker run = create + start a new container.

docker start = start an existing stopped container.

docker stop does not delete the container.

A stopped container retains its writable layer until deletion.

docker rm deletes the container and its writable layer.

PID 1

The container lives while its main process lives.

PID 1 exits → container stops

Exited (0) normally indicates successful termination.

Interactive / Detached

-it = interactive terminal.

-d = detached/background.

Detached mode does not keep a container alive after its main process exits.

exec / attach / logs / inspect

docker exec starts another process inside a running container.

docker attach attaches to the existing main process.

docker logs reads container output.

docker inspect shows detailed configuration/state.

Linux Isolation

Namespaces: isolate resources/views such as processes, networking and mounts.

cgroups: control/account for resources such as CPU and memory.

Day 2 — Images, Layers & Dockerfiles

Layers & Cache

Images consist of reusable read-only layers.

base → dependencies → application

Docker can reuse unchanged build layers. When a layer changes, dependent later layers generally rebuild.

Good ordering puts infrequently changing dependency setup before frequently changing application source.

Build Context

docker build -t app:v1 .

. is the build context available to the builder.

.dockerignore

Excludes unnecessary files from build context, e.g. .git, node_modules, .env, logs.

It improves build efficiency and reduces accidental inclusion of files, but is not secret management.

Dockerfile Instructions

FROM — base image.

WORKDIR — working directory.

COPY — copy from build context.

RUN — execute during image build.

CMD — default runtime command/arguments.

ENTRYPOINT — runtime executable.

ARG — build-time variable.

ENV — image's default runtime environment configuration.

EXPOSE — documents intended container port; does not publish it.

USER — sets default user for subsequent RUN and runtime ENTRYPOINT/CMD.

ADD — copying plus extra supported behavior; prefer COPY for ordinary files.

ENTRYPOINT + CMD

ENTRYPOINT ["./app.sh"]
CMD ["start"]

docker run image → ./app.sh start

docker run image debug → ./app.sh debug

Runtime arguments replace CMD while ENTRYPOINT remains.

Exec Form

Prefer forms such as:

CMD ["node", "app.js"]

for production processes because PID 1/signal behavior is clearer.

ARG vs ENV

ARG configures the build.

ENV supplies default configuration to the running application and can be overridden at container creation with -e.

ARG VERSION=1.0
ENV APP_VERSION=$VERSION

Runtime overrides do not modify the image.

Tags & Immutability

name:tag, e.g. backend:v1.

latest is merely a tag.

Building v2 does not modify v1. Versioned artifacts make deployment and rollback reproducible.

Runtime Configuration & Secrets

Mental model:

Build once → configure at deployment → run the same artifact everywhere.

Do not bake passwords/API keys into Dockerfile ARG or ENV. Use appropriate runtime secret mechanisms. Environment variables are configuration mechanisms, not secret vaults.

Normal flow:

source → build image → registry → deploy image + runtime config/secrets

Day 3 — Networking & Ports

Network Namespaces & localhost

Every container has its own network namespace.

Host localhost → host itself.

Container A localhost → Container A.

Container B localhost → Container B.

More precisely, localhost normally resolves to the loopback interface (127.0.0.1 for IPv4) of the current network namespace.

Docker Bridge

A bridge network acts conceptually like a virtual network/switch connecting attached containers.

Containers on the same bridge can communicate directly. Their default gateway is mainly relevant when traffic needs to leave their local subnet.

Port Publishing

-p HOST_PORT:CONTAINER_PORT

Example:

-p 8080:80

means:

Host :8080 → Container :80

The application still listens internally on port 80.

EXPOSE vs -p

EXPOSE 80 = image metadata/documentation about intended container port.

-p 8080:80 = runtime host-to-container port publishing.

User-Defined Bridge Networks

docker network create app-network

User-defined networks provide Docker name resolution between attached containers.

Prefer:

database:5432

over hardcoded:

172.x.x.x:5432

because container IPs can change when containers are recreated.

Docker DNS

For containers on the same appropriate user-defined network:

client → web:80 → Docker DNS → current web container IP

You do not need to manually discover container IPs.

If containers do not share an appropriate network, the service name may not resolve/be reachable there.

Internal Communication Does Not Require -p

Containers on the same network can communicate using their internal ports.

backend → database:5432

does not require publishing PostgreSQL with -p 5432:5432.

Only publish services that actually require host access.

Network Segmentation

Three-tier example:

Host → Frontend ↔ user-net ↔ Backend ↔ server-net ↔ Database

Container

user-net

server-net

Frontend

Yes

No

Backend

Yes

Yes

Database

No

Yes

Thus:

Frontend ↔ Backend: network path exists.

Backend ↔ Database: network path exists.

Frontend ↔ Database: no shared network.

Backend can belong to multiple networks.

127.0.0.1 vs 0.0.0.0

127.0.0.1 = listen only on the current namespace's loopback interface.

0.0.0.0 = listen on all available IPv4 interfaces.

A process bound only to 127.0.0.1:3000 may be unreachable from another container even if networking is otherwise correct.

Keep these separate:

application binding → where the process listens
Docker network → which containers have a network path
-p → whether/how the host reaches a container port

0.0.0.0 alone does not mean the service is publicly exposed to the Internet.

Troubleshooting Connectivity

Check:

Container exists/running.

Main application process is running.

Correct internal port.

Correct binding (0.0.0.0 vs 127.0.0.1).

Required containers share the correct network.

Correct container/service name.

Docker DNS resolution.

Correct host port publishing if host access is required.

HOST:CONTAINER order is correct.

docker logs, docker inspect, docker network inspect, docker port.

Day 3 Final Lab

Architecture:

Host → Frontend → Backend → Database

The lab combined:

custom Docker image/Dockerfile

build-time ARG versioning

runtime ENV overrides

non-root execution

ENTRYPOINT + CMD

PID 1/container lifecycle

two user-defined bridge networks

backend attached to both networks

frontend as the host-published service

database isolated from frontend/host

Docker DNS instead of hardcoded IPs

deliberate network/DNS failure testing

image immutability/version testing

docker cp to place custom HTML into Nginx for the lab

inspection and targeted cleanup

Using documentation/search to discover the Nginx document root is normal engineering practice; the Docker concepts being assessed were how the container was configured, networked, published, tested and debugged.

Days 1–3 Mental Model

Image → immutable application artifact
Container → image instance + writable layer
PID 1 → container lifetime
Namespace → isolation
cgroup → resource control/accounting
Bridge → Docker network connectivity
Docker DNS → name resolution on user-defined networks
127.0.0.1 → current namespace loopback
0.0.0.0 → all IPv4 interfaces
EXPOSE → intended port metadata
-p → host-to-container publishing
ARG → build-time configuration
ENV → runtime-default configuration
ENTRYPOINT → executable
CMD → default command/arguments

Core Rules

Images are immutable artifacts; containers are instances.

Stop ≠ delete; writable changes remain until container deletion.

PID 1 exits → container stops.

RUN is build-time; ENTRYPOINT/CMD control runtime.

ARG configures builds; environment variables configure running applications.

Do not bake secrets into images.

EXPOSE does not publish a port.

-p is HOST:CONTAINER.

localhost means the current network namespace.

Prefer service/container names to hardcoded container IPs.

Same-network container traffic does not require -p.

Publish only what needs host access.

Use network segmentation to restrict direct connectivity.

Check application binding when networking appears correct but the service is unreachable.

Build once, configure at deployment, run the same artifact everywhere.
