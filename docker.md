Day 1 --- Fundamentals & Container Lifecycle

Why Docker?

Docker packages an application with its runtime, libraries,
dependencies, and configuration so it runs consistently across
environments --- reducing the "works on my machine" problem.

Containers vs Virtual Machines

VM: includes a guest OS + its own kernel; heavier and slower to
start.

Container: shares the host Linux kernel; lightweight and fast.

Containers isolate processes/filesystems/networks using
namespaces.

cgroups control/account for resources such as CPU and memory.

Docker Architecture

Docker CLI → Docker Engine → containerd → runc → Linux Kernel

CLI: sends Docker commands.

Engine: manages Docker objects.

containerd: manages container lifecycle.

runc: creates/runs containers using Linux kernel features.

Docker Hub / Registry

A registry stores and distributes Docker images. Docker Hub is
Docker's public registry.

Image vs Container

Image: read-only/immutable blueprint.

Container: instance of an image with its own writable layer.

One image can create many containers.

Container changes do not modify the original image.

Stopping a container does not delete its writable layer;
removing the container does.

Container Lifecycle

docker run
  ↓
find/pull image
  ↓
create container + writable layer
  ↓
configure isolation/resources
  ↓
start main process

docker run → create + start a new container.

docker start → start an existing stopped container.

docker stop → stop without deleting.

docker restart → stop + start existing container.

docker rm → delete container.

docker rmi → delete image.

PID 1 / Main Process

The container stays running while its main process is running.

PID 1 exits → container stops

Exited (0) normally means successful termination; non-zero usually
indicates an error.

Interactive / Detached

-it → interactive stdin + pseudo-terminal.

-d → detached/background mode.

Detached does not mean keep-alive. If PID 1 exits, the container
stops.

attach vs exec

docker attach → connect terminal to the existing main process.

docker exec → start a new process inside an already-running
container.

An exec process is not automatically PID 2.

Logs & Inspection

docker logs → captured stdout/stderr.

docker logs -f → follow logs.

docker inspect → detailed JSON: state, command, environment, PID,
network, mounts, etc.

Basic troubleshooting:

docker ps -a → docker logs → docker inspect

Day 2 --- Images, Layers & Dockerfiles

Image Layers & Cache

Images consist of reusable layers. Docker can reuse cached build steps.

Base image
   ↓
Dependencies
   ↓
Application files
   ↓
Configuration

If a build step changes, that step and later dependent steps may
rebuild. Put relatively stable steps earlier.

Example dependency-cache pattern:

COPY package.json .
RUN npm install
COPY . .

Dockerfile Instructions

FROM

Selects the base image/filesystem.

FROM ubuntu:24.04

The container still shares the host kernel.

WORKDIR

Sets the working directory.

WORKDIR /app

COPY

Copies files from the build context into the image.

COPY app.sh .

RUN

Executes during image build.

RUN chmod +x app.sh
RUN useradd -m devops

CMD

Provides the default runtime command or default arguments. Runtime
arguments can replace it.

CMD ["Production"]

ENTRYPOINT

Defines the executable the container is intended to run.

ENTRYPOINT ["./app.sh"]

Together:

ENTRYPOINT ["./app.sh"]
CMD ["Production"]

Default: ./app.sh Production

docker run image Development → ./app.sh Development

Mental model: ENTRYPOINT = executable; CMD = default arguments.

Exec vs Shell Form

Prefer exec/JSON form for primary processes:

CMD ["python", "app.py"]

rather than:

CMD python app.py

Exec form gives cleaner process/signal behavior.

ARG vs ENV

ARG configures the build:

ARG VERSION=1.0

Override:

docker build --build-arg VERSION=2.0 -t myapp:v2 .

ARG is not automatically available to the running container.

ENV provides environment configuration/defaults:

ENV APP_ENV=production

A container can override it:

docker run -e APP_ENV=development myapp

This changes that container's environment, not the image.

Bridge a build argument into runtime configuration:

ARG VERSION=1.0
ENV APP_VERSION=$VERSION

Runtime Configuration & Secrets

Normal environment variables configure how an application behaves.

Do not bake passwords, API keys, tokens, etc. into Dockerfile
ENV/ARG.

Production model:

Source → docker build → Image → Registry → Production
                                      ↘
                                  Secret Store
                                      ↓
                                  Container

The image contains the application. Deployment tooling supplies
runtime configuration/secrets. Secret managers or Docker secret
mechanisms restrict which workloads can access sensitive values.

Key idea: build once, configure at deployment, run the same artifact
everywhere.

EXPOSE

Documents the container port an application expects to use:

EXPOSE 8080

It does not publish the port to the host.

Explicit publishing:

docker run -p 5000:8080 myapp

means host 5000 → container 8080.

-P automatically publishes exposed ports to host ports.

USER

Changes the user used by subsequent instructions and the runtime
process:

RUN useradd -m devops
USER devops

Useful Linux checks:

whoami
id

Running applications as a non-root user reduces unnecessary privilege.

ADD

Similar to COPY, with extra behaviors such as archive/remote-source
handling. Prefer COPY for ordinary application files; use ADD
only when its extra behavior is required.

Build Context

docker build -t myapp:v1 .

. is the build context --- the files available to the builder for
operations such as COPY.

.dockerignore

Excludes unnecessary files from the build context:

.git
node_modules
.env
*.log

Benefits: smaller context, faster builds, fewer accidental files. It is
not a complete secret-management system.

Image Tags

Format:

image:tag

Examples: myapp:v1, myapp:1.0.0, myapp:dev.

latest is only a tag; it does not magically mean "newest." Versioned
tags improve reproducibility.

Day 2 Final Pattern

FROM ubuntu:24.04

WORKDIR /app
COPY app.sh .

RUN chmod +x app.sh
RUN useradd -m devops

USER devops

ENV APP_NAME="Docker Lab"
ARG VERSION=1.0
ENV APP_VERSION=$VERSION

ENTRYPOINT ["./app.sh"]
CMD ["Production"]

#!/bin/bash
echo "Application: $APP_NAME"
echo "Version: $APP_VERSION"
echo "User: $(whoami)"
echo "Working Directory: $(pwd)"
echo "State: $1"

Must-Remember Mental Models

Image       = immutable blueprint
Container   = image instance + writable layer
RUN         = build time
ARG         = build-time variable
ENV         = environment configuration/default
ENTRYPOINT  = executable
CMD         = default command/arguments
EXPOSE      = documented container port
-p          = publish host:container port
USER        = process identity
COPY        = normal file copy into image
