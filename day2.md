Docker Day 2 — Images, Layers & Dockerfiles
Day 2 Goal

Day 2 focused on how Docker images are built and how Dockerfiles define reproducible application artifacts.

The central model is:

Dockerfile
    ↓
docker build
    ↓
Image
    ↓
docker run
    ↓
Container

By the end of Day 2, the key ideas were:

images and image layers
Docker build cache
build context
.dockerignore
core Dockerfile instructions
build-time vs runtime behavior
ARG vs ENV
ENTRYPOINT vs CMD
exec vs shell form
image tags and immutability
runtime configuration and secrets
non-root users
building a custom image
1. Docker Images

A Docker image is a read-only, immutable blueprint used to create containers.

It can contain:

application files
runtime
libraries
dependencies
filesystem content
default configuration

One image can create many containers:

myapp:v1
   │
   ├── Container A
   ├── Container B
   └── Container C

Each container receives its own writable layer, but the underlying image remains unchanged.

2. Image Layers

Docker images are composed of reusable layers.

A simplified application image might look like:

Application Image
│
├── Application files
├── Dependencies
├── Runtime
└── Base image

Or as a build sequence:

Base image
    ↓
Dependencies
    ↓
Application files
    ↓
Configuration

Layers are useful because Docker can reuse unchanged work rather than rebuilding or redistributing everything every time.

3. Docker Build Cache

Docker can reuse cached build steps when their inputs have not changed.

Suppose:

FROM node:24

WORKDIR /app

COPY package.json .
RUN npm install

COPY . .

CMD ["node", "app.js"]

If only application source changes while package.json stays unchanged, Docker may reuse the dependency-installation layer.

Conceptually:

FROM                 cached
  ↓
WORKDIR              cached
  ↓
COPY package.json    cached
  ↓
RUN npm install      cached
  ↓
COPY source          CHANGED
  ↓
later steps          rebuild as needed
Why Dockerfile ordering matters

Frequently changing files should generally be copied later than relatively stable dependency definitions.

Less efficient:

COPY . .
RUN npm install

A source-code change can invalidate the earlier copy and therefore the dependency installation step.

Better pattern:

COPY package.json .
RUN npm install
COPY . .

The exact pattern depends on the application, but the principle is:

Structure the Dockerfile so expensive stable work can remain cached when frequently changing application files change.

4. Dockerfile

A Dockerfile is a text file containing instructions Docker uses to build an image.

Simple example:

FROM ubuntu:24.04

WORKDIR /app

COPY hello.txt .

CMD ["cat", "hello.txt"]

Build it:

docker build -t myapp:v1 .

Run it:

docker run myapp:v1
5. Build Context

In:

docker build -t myapp:v1 .

the final:

.

is the build context.

It tells Docker which filesystem context is available to the build.

Conceptually:

Project directory
      │
      │ docker build ... .
      ▼
Build context
      │
      ├── Dockerfile
      ├── source files
      ├── package files
      └── other included files

COPY can access files from the build context.

Example:

COPY app.sh .

Docker cannot arbitrarily use every file on the host simply because a Dockerfile exists.

6. .dockerignore

.dockerignore excludes unnecessary files from the build context.

Example:

node_modules
.git
.env
*.log

Benefits include:

smaller build context
faster builds
fewer unnecessary files sent to the builder
reduced chance of accidentally including unwanted files
Important security distinction

.dockerignore can help prevent accidental inclusion of files, but it is not a secret-management system.

Do not treat:

.env in .dockerignore

as the complete production secret strategy.

7. FROM

FROM selects the base image.

Example:

FROM ubuntu:24.04

Conceptually:

ubuntu:24.04
      ↓
base filesystem/runtime foundation
      ↓
your additional image layers

Most Dockerfiles begin with FROM.

8. WORKDIR

WORKDIR sets the working directory for subsequent relevant Dockerfile instructions and the default working directory for the running container.

Example:

WORKDIR /app

Then:

COPY app.sh .

places the file relative to /app.

At runtime:

pwd

would normally show:

/app

unless overridden.

9. COPY

COPY copies files from the build context into the image.

Example:

COPY app.sh .

With:

WORKDIR /app

this results in:

/app/app.sh

Another example:

COPY . .

copies the selected build-context contents into the current image working directory.

Core rule
COPY
→ build-time operation
→ content becomes part of the image

This is different from a bind mount, which is a runtime storage mechanism covered on Day 4.

10. RUN

RUN executes a command while the image is being built.

Example:

RUN chmod +x app.sh

Another:

RUN apt-get update

The result contributes to the resulting image/layers.

Mental model
docker build
    ↓
RUN executes
    ↓
result stored in image

RUN is not the normal command used to define what should execute each time a container starts.

11. CMD

CMD defines a default runtime command or default arguments.

Example:

CMD ["cat", "hello.txt"]

Then:

docker run myimage

uses that default.

CMD belongs to runtime behavior, unlike RUN.

RUN
→ build time

CMD
→ container runtime default

Runtime arguments can replace the image's CMD.

12. ENTRYPOINT

ENTRYPOINT defines the executable a container is intended to run.

Example:

ENTRYPOINT ["./app.sh"]

A useful combination is:

ENTRYPOINT ["./app.sh"]
CMD ["Production"]

Then:

docker run myapp

conceptually runs:

./app.sh Production

But:

docker run myapp Development

replaces the default CMD argument:

./app.sh Development

Mental model:

ENTRYPOINT
→ executable

CMD
→ default command/arguments

This is particularly useful when the container should always run one executable but accept replaceable default arguments.

13. Why ./app.sh Matters

Suppose:

WORKDIR /app
ENTRYPOINT ["./app.sh"]

Using:

./app.sh

explicitly refers to the executable in the current working directory.

Using only:

app.sh

would require the executable to be discoverable through the container's PATH.

Therefore:

ENTRYPOINT ["./app.sh"]

was the correct form for the Day 2 lab.

14. Exec Form vs Shell Form

Dockerfile runtime commands can be expressed in different forms.

Exec form
CMD ["node", "app.js"]
Shell form
CMD node app.js

For primary production processes, exec/JSON form is generally preferred because the intended process and signal/PID 1 behavior are clearer.

Mental model:

Exec form
→ direct executable structure
→ clearer PID 1 / signal behavior

Day 1's PID 1 knowledge connects directly to this.

15. ARG

ARG defines a build-time variable.

Example:

ARG VERSION=1.0

Build using the default:

docker build -t myapp:v1 .

Override it:

docker build \
  --build-arg VERSION=2.5 \
  -t myapp:v2 .

Mental model:

ARG
 ↓
docker build
 ↓
build-time configuration

An ARG is not automatically runtime application configuration.

16. ENV

ENV defines environment-variable defaults/configuration stored in the image configuration.

Example:

ENV APP_NAME="Docker Lab"

The running container receives that environment value by default.

It can be overridden when creating a container:

docker run \
  -e APP_NAME="Custom App" \
  myapp:v1

This does not modify the image.

Image
ENV APP_NAME="Docker Lab"
      │
      ├── Container A → Docker Lab
      │
      └── Container B → runtime override → Custom App
Important correction

Do not think that Dockerfile ENV somehow exists only inside a currently running container.

The Dockerfile ENV becomes part of the image's configuration/defaults.

A runtime -e value configures the created container without changing the image.

17. ARG to ENV

A build argument can be used to create an environment default in the resulting image.

Example:

ARG VERSION=1.0
ENV APP_VERSION=$VERSION

Flow:

ARG VERSION
    │
    │ build-time value
    ▼
ENV APP_VERSION
    │
    │ image runtime default
    ▼
Container environment
    │
    ▼
Application

This was used in the Day 2 final lab.

18. ARG vs ENV

The key sentence:

ARG configures the build; environment variables configure the running application.

ARG
→ build-time

ENV
→ image runtime default/configuration

docker run -e
→ runtime override for a created container

Do not use ARG merely because a running application needs configuration.

19. Runtime Configuration

A strong container architecture separates the application artifact from deployment-specific configuration.

                SAME IMAGE
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
 Development     Staging     Production
   config         config       config

The goal is:

Build once → configure at deployment → run the same artifact everywhere.

This improves reproducibility.

20. Secrets

Sensitive credentials should not be baked into the image.

Bad production practice:

ENV DATABASE_PASSWORD=supersecret123

Sensitive values include:

API keys
database passwords
tokens
private credentials

Similarly, build arguments should not be treated as a safe secret store.

Better architecture
Image / Registry
       │
       │
Deployment ───────── Secret Store
       │                  │
       └────────┬─────────┘
                ▼
            Container

Secrets can be provided using appropriate runtime/deployment secret mechanisms.

Examples discussed included:

/run/secrets/database_password

for Docker secret-style file delivery, and cloud secret managers such as AWS Secrets Manager.

Important

Environment variables are a configuration mechanism.

They are not automatically a secure secret vault.

Security goals include:

don't commit secrets to Git
don't bake secrets into images
don't unnecessarily expose them in logs
give credentials only to workloads that require them
use appropriate access control and secret-management systems
21. Image Artifact vs Container

Normal production workflow:

Source / Dockerfile
       │
       ▼
docker build
       │
       ▼
Image
       │
       ▼
Registry
       │
       ▼
Deployment
       │
       ├── runtime config
       └── secrets
       │
       ▼
Container

The normal artifact to publish is the image, not a manually modified running container.

Although commands such as docker commit exist, manually changing a container and publishing that state is not the normal reproducible application deployment workflow.

22. Image Tags

Images can be tagged:

name:tag

Example:

docker-day2-final:v1
docker-day2-final:v2

Build:

docker build -t docker-day2-final:v1 .
latest

latest is simply a tag.

It does not mean Docker somehow checks which image is chronologically newest.

Versioned tags make builds/deployments easier to identify and reproduce.

myapp:v1
myapp:v2

Building v2 does not mutate v1.

23. EXPOSE

EXPOSE documents the port an application is intended to listen on.

Example:

EXPOSE 8080

It does not publish the port to the host.

Actual publishing:

docker run -p 5000:8080 myapp

means:

HOST                    CONTAINER
localhost:5000 ───────→ port 8080

Automatic publishing of declared exposed ports:

docker run -P myapp

Docker chooses available host ports.

Inspect:

docker ps
docker port <container>

Networking was explored in depth on Day 3.

24. USER

Many container processes may otherwise run as root by default.

A non-root user can reduce unnecessary privileges.

Example:

RUN useradd -m devops
USER devops

After USER devops, subsequent relevant build commands and the runtime ENTRYPOINT/CMD use that user unless changed again.

Useful checks:

whoami
id
Mental model
root
 ↓
create required files/users
 ↓
USER devops
 ↓
application runs with reduced privileges

Run as root only when the workload actually requires those privileges.

25. ADD

ADD can copy files like COPY but also has additional supported behaviors, such as handling certain archive/remote-source cases.

Practical Day 2 rule:

Use COPY for ordinary application files. Use ADD only when you specifically need its additional behavior.

This makes Dockerfiles easier to understand.

26. Day 2 Final Practical

Project:

docker-day2-final/
├── Dockerfile
└── app.sh
app.sh
#!/bin/bash

echo "========================"
echo "   DevOps Container"
echo "========================"
echo "Application: $APP_NAME"
echo "Version: $APP_VERSION"
echo "User: $(whoami)"
echo "Working Directory: $(pwd)"
echo "State: $1"
Dockerfile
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

This Dockerfile demonstrated:

FROM
WORKDIR
COPY
RUN
USER
ENV
ARG
ENTRYPOINT
CMD

as well as:

build-time configuration
runtime configuration
runtime argument overriding
non-root execution
executable permissions
image versioning
27. Building the Final Image

Default version:

docker build \
  -t docker-day2-final:v1 \
  .

Run:

docker run docker-day2-final:v1

Expected concepts:

Application: Docker Lab
Version: 1.0
User: devops
Working Directory: /app
State: Production
28. Overriding CMD

Run:

docker run \
  docker-day2-final:v1 \
  Development

Because:

ENTRYPOINT ["./app.sh"]
CMD ["Production"]

the runtime argument replaces CMD while preserving the ENTRYPOINT.

Conceptually:

Default:
./app.sh Production

Override:
./app.sh Development
29. Build-Time Version Override

Build:

docker build \
  --build-arg VERSION=2.5 \
  -t docker-day2-final:v2 \
  .

Because:

ARG VERSION=1.0
ENV APP_VERSION=$VERSION

the resulting image receives:

APP_VERSION=2.5

as its default runtime environment configuration.

30. Runtime ENV Override

The image's environment default can be replaced for a particular container:

docker run --rm \
  -e APP_NAME="Custom App" \
  docker-day2-final:v1

Conceptually:

Image default
APP_NAME=Docker Lab
       │
       ▼
docker run -e APP_NAME="Custom App"
       │
       ▼
Container sees Custom App

The original image remains unchanged.

31. File Ownership Refinement

The Day 2 image worked with:

COPY app.sh .
RUN chmod +x app.sh
RUN useradd -m devops
USER devops

The script could be executed because its permissions allowed it.

A future refinement when ownership matters is:

RUN useradd -m devops
COPY --chown=devops:devops app.sh .

This was not required for the Day 2 objective, but it is useful to recognize as a cleaner ownership pattern for some applications.

Day 2 Command Cheat Sheet
Build an Image
docker build -t myapp:v1 .
Build With an Argument
docker build \
  --build-arg VERSION=2.0 \
  -t myapp:v2 \
  .
List Images
docker images
docker image ls
Inspect Image
docker image inspect <image>
Remove Image
docker rmi <image>
Run With Environment Variable
docker run \
  -e APP_ENV=development \
  myapp:v1
ENTRYPOINT + CMD Default
docker run myapp:v1

uses the image's default CMD.

Override CMD Arguments
docker run myapp:v1 Development

with an exec-form ENTRYPOINT keeps the entrypoint while replacing the default CMD arguments.

Port Information
docker ps
docker port <container>
Dockerfile Cheat Sheet
FROM
→ select base image

WORKDIR
→ set working directory

COPY
→ copy files from build context into image

RUN
→ execute command during image build

ARG
→ build-time variable

ENV
→ image's default runtime environment configuration

EXPOSE
→ document intended container port

USER
→ choose user for subsequent relevant instructions/runtime

ENTRYPOINT
→ define runtime executable

CMD
→ define default runtime command/arguments

ADD
→ COPY-like instruction with additional supported behavior
Day 2 Mental Models
Build vs Runtime
BUILD TIME
Dockerfile
   │
   ├── FROM
   ├── COPY
   ├── RUN
   └── ARG
   │
   ▼
Image

RUNTIME
Image
   │
   ├── ENV defaults
   ├── ENTRYPOINT
   └── CMD
   │
   ▼
Container
Image Layers
Base
  ↓
Dependencies
  ↓
Application
  ↓
Configuration
ENTRYPOINT + CMD
ENTRYPOINT = executable
CMD        = default arguments
Configuration
ARG
→ build

ENV / runtime environment
→ running application
Production Artifact
Source
  ↓
Build
  ↓
Image
  ↓
Registry
  ↓
Deployment + Runtime Config/Secrets
  ↓
Container
Must Know
An image is an immutable/read-only application artifact.
Images are composed of reusable layers.
Dockerfile ordering affects build-cache efficiency.
. in docker build ... . is the build context.
.dockerignore excludes unwanted files from that context.
RUN happens during image build.
CMD and ENTRYPOINT define runtime behavior.
ENTRYPOINT can define the executable while CMD supplies replaceable default arguments.
Prefer exec/JSON form for primary container processes.
ARG is build-time configuration.
ENV provides image runtime defaults/configuration.
Runtime -e overrides container environment without modifying the image.
Do not bake real secrets into Docker images.
Environment variables are not automatically secure secret storage.
EXPOSE does not publish a port.
USER can reduce unnecessary runtime privileges.
latest is only a tag.
Build and deploy images rather than relying on manually modified containers.
Build once, configure at deployment, run the same artifact across environments.
Should Understand
How cache invalidation makes Dockerfile ordering important.
Why dependency manifests are commonly copied before frequently changing source.
How ARG can feed an ENV value into the resulting image.
Why versioned image tags improve reproducibility.
Why ./app.sh is safer than assuming app.sh is in PATH.
Why non-root runtime users improve least-privilege posture.
Why secrets and application artifacts should have separate lifecycles.
Why COPY is usually preferable to ADD for ordinary files.
Know It Exists
Docker secret mechanisms and cloud secret managers.
More advanced BuildKit secret handling.
COPY --chown.
docker commit exists, but is not the normal reproducible application deployment workflow.
Advanced multi-stage builds will become useful during later application optimization.
Day 2 Core Rules
Images are immutable artifacts; containers are instances.
Dockerfile instructions build layers and image configuration.
Order Dockerfile steps to preserve useful cache.
RUN is build time; ENTRYPOINT/CMD control runtime.
ARG configures the build.
Environment variables configure the running application.
Runtime overrides do not modify the image.
Do not bake secrets into images.
EXPOSE documents a port; it does not publish it.
Build once → configure at deployment → run the same artifact everywhere.
