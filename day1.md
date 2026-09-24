Docker Day 1 — Fundamentals & Container Lifecycle
Day 1 Goal

Day 1 established the mental model behind Docker before moving into Dockerfiles, networking, storage, and Compose.

The central idea is:

Image
  ↓
docker run
  ↓
Container
  ↓
Main process / PID 1
  ↓
PID 1 exits
  ↓
Container stops

By the end of Day 1, the important concepts were:

why Docker exists
containers vs virtual machines
Docker's basic architecture
Docker images
Docker containers
container writable layers
namespaces and cgroups
container lifecycle
PID 1
interactive vs detached containers
docker run vs docker start
docker exec vs docker attach
logs and inspection
basic troubleshooting
1. Why Docker Exists

A common software problem is:

"It works on my machine."

An application may behave differently between machines because of differences in:

operating environment
runtime versions
libraries
dependencies
configuration
installed software

Docker helps package an application together with the environment and dependencies it needs so it can run more consistently across systems.

Conceptually:

Application
+
Runtime
+
Libraries
+
Dependencies
+
Configuration
        ↓
Containerized Application

Docker does not magically eliminate every environment problem, but it makes the runtime environment much more reproducible.

2. Virtual Machines vs Containers

Both virtual machines and containers provide isolation, but they work differently.

Virtual Machine

Simplified structure:

Physical Host
    │
    ▼
Host / Hypervisor
    │
    ├── VM 1
    │   ├── Guest OS
    │   ├── Guest Kernel
    │   ├── Libraries
    │   └── Application
    │
    └── VM 2
        ├── Guest OS
        ├── Guest Kernel
        ├── Libraries
        └── Application

Each VM includes its own guest operating system/kernel environment.

This generally makes VMs heavier in:

memory usage
storage
startup overhead
Container

Simplified structure:

Host
 │
 ├── Container A
 │   ├── Application
 │   ├── Runtime
 │   └── Libraries
 │
 ├── Container B
 │   ├── Application
 │   ├── Runtime
 │   └── Libraries
 │
 └── Shared Host Linux Kernel

Containers share the host Linux kernel while isolating their processes, filesystem views, networking, and other resources.

This makes containers comparatively lightweight and quick to start.

Core distinction
VM
→ includes a guest OS/kernel environment

Container
→ shares the host Linux kernel
3. Containers Are Not Tiny Virtual Machines

A container may look like a small isolated computer because it can have:

its own filesystem view
processes
users
hostname
networking
installed software

But the container does not normally contain and boot its own Linux kernel like a VM.

Instead:

Container
    │
    ▼
Linux kernel features
    │
    ├── namespaces
    └── cgroups

Docker uses operating-system isolation mechanisms to create the container environment.

4. Namespaces

Namespaces provide isolation.

They control what a container/process can see.

Examples include isolation of:

processes
networking
filesystem/mount view
hostname
users

Mental model:

Namespaces
→ "What can this container see?"

For example, Container A can have its own process and network view separate from Container B.

Container A
├── process view A
└── network view A

Container B
├── process view B
└── network view B

This concept becomes especially important during Day 3 networking.

5. cgroups

Control groups, or cgroups, are used to control/account for resource usage.

Examples include:

CPU
memory

Mental model:

Namespaces
→ isolation / visibility

cgroups
→ resource control/accounting

A useful shorthand:

Namespaces = what can you see?
cgroups    = how much can you use?
6. Docker Architecture

The Day 1 simplified architecture was:

Docker CLI
    ↓
Docker Engine
    ↓
containerd
    ↓
runc
    ↓
Linux Kernel
Docker CLI

The command-line interface accepts commands such as:

docker run
docker ps
docker stop

The CLI is how the user communicates with Docker.

Docker Engine

Docker Engine manages Docker objects and coordinates container/image operations.

Conceptually:

User
 ↓
Docker CLI
 ↓
Docker Engine
containerd

containerd handles lower-level container lifecycle responsibilities.

Simplified:

Docker Engine
      ↓
  containerd
runc

runc creates/runs containers using Linux kernel features.

containerd
    ↓
   runc
    ↓
Linux namespaces/cgroups

You do not need to manually use these components for normal beginner Docker work, but understanding the stack prevents Docker from feeling like magic.

7. Docker Registry and Docker Hub

A Docker registry stores and distributes images.

Docker Hub is a public image registry.

Conceptually:

Docker Hub / Registry
        │
        │ docker pull
        ▼
Local Machine
        │
        ▼
Local Image

Example:

docker pull ubuntu

If an image required by docker run is not available locally, Docker can pull it from a configured registry.

8. Docker Image

A Docker image is a read-only, immutable blueprint used to create containers.

It may contain:

application files
runtime
libraries
dependencies
filesystem content
default configuration

Mental model:

IMAGE
= blueprint / artifact

One image can create multiple containers:

ubuntu image
    │
    ├── Container A
    ├── Container B
    └── Container C

Running:

docker run ubuntu
docker run ubuntu

creates separate containers from the same image.

It does not mean there is only one shared container.

9. Docker Container

A container is a runnable instance of an image.

Mental model:

Image
  ↓
Container

A container has:

a filesystem view
isolated processes
its own network namespace
its own writable layer
runtime state

while sharing the host kernel.

Image vs Container
IMAGE
read-only blueprint
      │
      │ docker run
      ▼
CONTAINER
running/created instance
+
writable layer

This distinction is one of the most important Docker fundamentals.

10. Container Writable Layer

The image itself remains read-only.

Changes made while a container runs are written into the container's writable layer.

Image Layers
(read-only)
    │
    ▼
Container Writable Layer

Example:

Image
└── original filesystem

Container A
└── its own changes

Container B
└── its own changes

Changes made inside Container A do not modify the original image.

They also do not automatically appear inside Container B.

Important lifecycle point

Stopping a container does not delete its writable layer.

The writable layer remains as long as the container itself still exists.

Removing the container removes that container's writable layer.

This became the foundation for Day 4 persistence.

11. What docker run Actually Does

docker run does more than simply "start Docker."

Conceptually:

docker run
    ↓
Check for image locally
    ↓
Pull image if required
    ↓
Create NEW container
    ↓
Create writable layer
    ↓
Configure isolation/resources
    ↓
Start container's main process
Core rule

docker run creates and starts a new container.

It does not search for an old stopped container and restart it.

12. docker run vs docker start

This distinction is essential.

docker run
docker run ubuntu

means:

create NEW container
+
start it

Running the same command again creates another container.

docker start
docker start my-container

means:

start an EXISTING stopped container

Mental model:

docker run
→ create + start

docker start
→ start existing
13. Container Lifecycle

A simplified lifecycle:

Image
  │
  │ docker run
  ▼
Created Container
  │
  ▼
Running
  │
  │ docker stop
  ▼
Stopped
  │
  │ docker start
  ▼
Running
  │
  │ docker rm after stopping
  ▼
Removed

Useful commands:

docker run
docker start
docker stop
docker restart
docker rm
docker rmi
docker stop

Stops a running container without deleting it.

docker restart

Stops and starts the same existing container.

docker rm

Removes a container.

docker rmi

Removes an image.

Container and image deletion are different operations.

14. Listing Containers

Running containers:

docker ps

All containers, including stopped ones:

docker ps -a

This distinction is extremely useful when a container "disappears."

Often it has not been deleted — it has simply exited.

docker ps
→ running only

docker ps -a
→ running + stopped/exited containers
15. PID 1 and the Main Process

A Docker container stays running while its main process stays running.

Inside the container, that main process normally becomes:

PID 1

Mental model:

Container
   │
   └── PID 1 / main process
            │
            │ running
            ▼
      Container running

PID 1 exits
      ↓
Container stops

This is one of the most important Day 1 concepts.

16. Why docker run -d ubuntu Can Stop Immediately

Consider:

docker run -d ubuntu

-d means detached/background mode.

It does not mean:

keep this container alive forever

If Ubuntu's configured/default main process finishes immediately, PID 1 exits.

Then:

PID 1 exits
    ↓
container stops

So:

Detached mode changes terminal behavior. It does not override the container process lifecycle.

17. Exit Codes

A stopped container may show something such as:

Exited (0)

Usually:

0
→ process terminated successfully

A non-zero exit code generally indicates some kind of failure/error condition that should be investigated.

Example:

Exited (1)

does not itself tell you the exact problem.

It tells you to inspect evidence such as logs and container configuration.

This troubleshooting habit later became important with PostgreSQL on Day 4.

18. Interactive Mode

Example:

docker run -it ubuntu bash

-it combines:

-i
→ keep standard input available

-t
→ allocate a pseudo-terminal

This gives an interactive shell experience.

Host Terminal
     │
     ▼
Container Bash

When that shell is the container's main process and you exit it:

exit

the main process ends and the container stops.

19. Detached Mode

Example:

docker run -d nginx

-d runs the container in the background.

Terminal
  │
  ├── command returns
  │
  └── container continues in background
        IF its main process keeps running

Again:

-d ≠ keep alive

The main process determines container lifetime.

20. docker exec

docker exec starts an additional process inside an already-running container.

Example:

docker exec -it my-container bash

Conceptually:

Running Container
│
├── PID 1 / main process
│
└── new exec process

docker exec does not replace the container's main process.

It adds another process.

Important nuance

Do not assume the new process must literally be PID 2.

The important concept is:

exec process ≠ PID 1/main process
21. docker attach

docker attach connects your terminal to the container's existing main process.

Conceptually:

docker attach
      │
      ▼
Existing PID 1 I/O

Whereas:

docker exec
      │
      ▼
Start another process
inside running container
Difference
attach
→ connect to existing main process

exec
→ create a new process inside running container

This distinction becomes important when debugging containers.

22. docker logs

Container applications commonly write output to stdout/stderr.

Docker captures this output.

View it:

docker logs <container>

Follow new output:

docker logs -f <container>

This is one of the first commands to use when a container exits unexpectedly.

Mental model:

Application stdout/stderr
          ↓
       Docker
          ↓
    docker logs
23. docker inspect

docker inspect displays detailed JSON information about Docker objects.

Example:

docker inspect <container>

Useful information can include:

state
exit code
command
environment
process information
networking
mounts
image information

You do not need to memorize the full JSON structure.

The skill is knowing:

If you need to know how Docker actually configured an object, inspect it.

24. Basic Troubleshooting Flow

When a container unexpectedly stops:

Something went wrong
      ↓
docker ps -a
      ↓
What is its status?
      ↓
docker logs <container>
      ↓
What did the application report?
      ↓
docker inspect <container>
      ↓
How was the container actually configured?

Basic sequence:

docker ps -a
docker logs <container>
docker inspect <container>

This simple troubleshooting habit was reused throughout later Docker days.

25. Image vs Container Deletion

Do not confuse:

docker rm

with:

docker rmi
Container
docker rm my-container

removes a container.

Image
docker rmi ubuntu

removes an image when Docker allows it.

Mental model:

Image
  │
  ├── Container A
  └── Container B

Containers and images are separate Docker objects with separate lifecycles.

26. Day 1 Conceptual Architecture

The concepts fit together as:

Docker Registry
      │
      │ pull
      ▼
    Image
      │
      │ docker run
      ▼
  Container
      │
      ├── writable layer
      ├── namespaces
      ├── cgroups
      └── PID 1
            │
            │ exits
            ▼
      Container stops

Underneath:

Docker CLI
    ↓
Docker Engine
    ↓
containerd
    ↓
runc
    ↓
Linux Kernel
Day 1 Command Cheat Sheet
Run a Container
docker run <image>

Creates and starts a new container.

Interactive Container
docker run -it ubuntu bash
Detached Container
docker run -d nginx
Running Containers
docker ps
All Containers
docker ps -a
Stop Container
docker stop <container>
Start Existing Container
docker start <container>
Restart Container
docker restart <container>
Remove Container
docker rm <container>
Remove Image
docker rmi <image>
Execute New Process in Running Container
docker exec -it <container> bash
Attach to Main Process
docker attach <container>
View Logs
docker logs <container>

Follow:

docker logs -f <container>
Inspect
docker inspect <container>
Pull Image
docker pull <image>
Day 1 Mental Models
Image vs Container
IMAGE
read-only blueprint
      │
      │ docker run
      ▼
CONTAINER
runtime instance
+
writable layer
Lifecycle
docker run
→ create + start NEW container

docker stop
→ stop existing container

docker start
→ start existing stopped container

docker rm
→ delete container
PID 1
Container
   │
   └── PID 1
         │
         ├── running → container running
         └── exits   → container stops
Isolation
Namespaces
→ what can container see?

cgroups
→ what resources can it use/account for?
Exec vs Attach
docker exec
→ new process

docker attach
→ existing main process
Troubleshooting
docker ps -a
      ↓
docker logs
      ↓
docker inspect
Must Know
Docker helps create reproducible application runtime environments.
Containers are lighter than VMs because they share the host kernel rather than booting a full guest kernel for each container.
An image is a read-only blueprint/artifact.
A container is an instance of an image.
One image can create many containers.
Containers have writable layers; images remain unchanged.
Stopping a container does not delete it.
docker run creates and starts a new container.
docker start starts an existing stopped container.
The container stays alive while its main process/PID 1 is alive.
PID 1 exits → container stops.
-d does not keep a container alive.
docker exec starts another process in a running container.
docker attach connects to the existing main process.
docker ps shows running containers; docker ps -a includes stopped containers.
docker logs and docker inspect are core troubleshooting tools.
Namespaces provide isolation.
cgroups control/account for resources.
Should Understand
Why containers are not simply miniature VMs.
Why docker run ubuntu may exit quickly.
Why exiting an interactive Bash shell can stop the container.
Why multiple containers from one image have separate writable layers.
Why docker exec does not change which process controls the container lifecycle.
Why a non-zero exit code is evidence of failure but not the root cause itself.
How Docker CLI, Engine, containerd, runc, and the Linux kernel fit together conceptually.
Why inspection/logging should come before random troubleshooting changes.
Know It Exists
Docker registries beyond Docker Hub.
More Linux namespace types and cgroup controls than the beginner examples covered here.
Lower-level container runtime details beyond the simplified Engine → containerd → runc model.
Resource limits and advanced runtime configuration, which can be explored later.
Day 1 Core Rules
Image = blueprint; container = instance.
One image can create many containers.
Container changes do not modify the original image.
Stop is not delete.
docker run creates + starts a new container.
docker start starts an existing container.
PID 1 determines container lifetime.
Detached mode does not mean keep-alive.
docker exec creates another process; docker attach connects to the main process.
When something fails: inspect status → logs → configuration.
