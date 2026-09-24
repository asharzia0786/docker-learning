Docker Day 4 — Volumes & Data Persistence

Day 4 Goal

Containers are replaceable, but important application data often must survive container deletion.

Central idea:

Container lifecycle ≠ Data lifecycle

1. Container Writable Layer

Every container gets a writable layer above the image's read-only layers.

Image
├── read-only layers
└── Container
    └── writable layer

Stopping a container does not delete this layer:

docker stop my-container
docker start my-container

Removing the container does:

docker rm my-container

If important data exists only in the writable layer, deleting the container deletes that data.

docker stop → container + writable layer remain
docker rm   → container + writable layer removed

2. Named Volumes

A named volume is Docker-managed persistent storage whose lifecycle can be independent of the containers using it.

docker volume create devops-data
docker volume ls
docker volume inspect devops-data
docker volume rm devops-data

Example:

docker run -it --name writer -v devops-data:/data ubuntu bash

Inside:

echo "Persistent data" > /data/message.txt

Delete writer, then mount the same volume into another container:

docker run -it --name reader -v devops-data:/storage ubuntu bash
cat /storage/message.txt

The data survives because it belongs to the volume, not the deleted container.

3. Source vs Target

Mount syntax follows:

SOURCE : TARGET

Example:

-v devops-data:/data

devops-data       /data
    │               │
    ▼               ▼
Docker volume   container path

/data is not the volume. It is the mount target inside that container.

The same volume could be mounted elsewhere:

-v devops-data:/storage

              devops-data
                   │
          ┌────────┴────────┐
          ▼                 ▼
Container A           Container B
/data                 /storage
          SAME DATA

4. -v vs --mount

Shorthand:

docker run -v devops-data:/data ubuntu

Explicit form:

docker run   --mount type=volume,source=devops-data,target=/data   ubuntu

The explicit form clearly shows:

type   = volume
source = devops-data
target = /data

Know both forms.

5. Anonymous Volumes

Docker can create a volume without a user-defined name:

docker run -v /data ubuntu

Conceptually:

Named:     devops-data → /data
Anonymous: Docker-generated volume → /data

For deliberately managed persistent infrastructure, named volumes are easier to reason about.

6. Bind Mounts

A bind mount maps a specific host filesystem path into a container.

docker run --rm -it   -v "$(pwd):/app"   ubuntu bash

Host filesystem
./project
    │
    ▼
Container
/app

Bind mounts are useful when the container should directly see host-managed files, such as development source code or configuration.

COPY vs bind mount

COPY happens at image build time:

COPY . /app

A bind mount exists at container runtime:

-v ./source:/app

7. Named Volume vs Bind Mount

Named volume
→ Docker-managed persistent storage
→ lifecycle independent of containers
→ useful for persistent application/database state

Bind mount
→ explicit host path
→ host and container see the same underlying files
→ useful for development/configuration/source files

Do not describe named volumes merely as "container-to-container storage." Their key property is Docker-managed persistent storage with an independent lifecycle.

8. Read-Only Mounts

A bind mount can be read-only:

-v ./config:/config:ro

Host config
    │
    │ READ  ✓
    │ WRITE ✗
    ▼
Container /config

In the Day 4 lab, reading the configuration worked while an attempted write through the mount failed.

9. Mounts Can Obscure Existing Files

Suppose the image contains:

/config/default.conf

Then:

-v ./day4-config:/config

mounts the host directory over /config.

IMAGE
/config/default.conf

        ↓ mount over /config

RUNNING CONTAINER VIEW
/config/
└── contents of ./day4-config

default.conf is not deleted from the image. The mount obscures the underlying image contents at that path.

The image remains immutable.

10. PostgreSQL Persistence

Bad architecture:

PostgreSQL
    │
    ▼
container writable layer
    │
docker rm
    ▼
DATA LOST

Persistent architecture:

PostgreSQL #1
      │
      ▼
   db-data
      │
PostgreSQL #1 deleted
      │
      ▼
   db-data
      │
      ▼
PostgreSQL #2

The database container can be disposable while database state persists.

11. PostgreSQL 18 Storage Layout

During Day 4, the older PostgreSQL data mount caused the current PostgreSQL 18 image to exit. The error explained the changed 18+ storage layout.

For our PostgreSQL 18 lab we mounted:

db-data → /var/lib/postgresql

Example:

docker run -d   --name database   -e POSTGRES_PASSWORD=labpassword   -e POSTGRES_DB=devops_lab   --mount type=volume,source=db-data,target=/var/lib/postgresql   postgres:18

Troubleshooting lesson

When the container repeatedly exited:

container exits
      ↓
docker ps -a
      ↓
docker logs
      ↓
read the actual entrypoint/application error
      ↓
investigate the relevant subsystem

Do not randomly change networking, ports or permissions before reading the evidence.

12. Initialization Configuration vs Persistent State

Variables such as:

POSTGRES_DB
POSTGRES_PASSWORD

participate in initialization of a fresh PostgreSQL cluster.

Once the persistent storage already contains an initialized cluster, recreating the container with different initialization values does not mean the existing database is discarded and copied into a new one.

Empty volume
    ↓
PostgreSQL initialization
    ↓
POSTGRES_DB / POSTGRES_PASSWORD used
    ↓
Initialized persistent state

Later:

New container
    ↓
mount existing volume
    ↓
existing initialized state detected
    ↓
reuse persistent state

This connects Days 2 and 4:

Image
+
Runtime configuration
+
Persistent state
=
Stateful application

13. Storage + Networking

Day 4 combined persistence with Day 3 networking:

admin-client
     │
     │ Docker DNS
     │ database:5432
     ▼
database
 postgres:18
     │
     ▼
  db-data

Both containers were on app-net.

PostgreSQL's port was not published to the host. The client could still reach database:5432 because same-network container communication does not require -p.

Container networking ≠ host port publishing

14. DNS Identity vs Persistent Data

The original container was:

database

After it was deleted, that Docker network endpoint disappeared and its name stopped resolving.

The replacement:

database-v2

was attached to app-net, so Docker DNS resolved the new name.

Keep the concerns separate:

Volume   → persistent data
Network  → connectivity
DNS name → current network endpoint identity

A volume preserves data, not a deleted container's DNS identity.

15. Reading Connection Errors

During the lab:

FATAL: database "devops-lab" does not exist

appeared because the correct database was:

devops_lab

The error itself proved that several layers were already working:

database-v2 resolved
      ↓
network path worked
      ↓
5432 was reachable
      ↓
PostgreSQL received request
      ↓
database name was wrong

Useful distinctions:

Could not resolve host
→ investigate DNS/name/network membership

Connection refused
→ investigate whether a service is accepting connections at that endpoint/port

FATAL: database X does not exist
→ PostgreSQL was reached; database name is wrong/missing

Password authentication failed
→ PostgreSQL was reached; authentication failed

Do not assume every database connection error is a network failure.

16. Inspection

Useful commands:

docker inspect <container>
docker volume inspect <volume>
docker network inspect <network>

The lab inspection found:

database-v2
Image          postgres:18
Network        app-net
Mount type     volume
Volume         db-data
Destination    /var/lib/postgresql
Host published none

For config-reader:

Mount type     bind
Source         host day4-config path
Destination    /config
Read-only      true

Operational lesson:

Inspect the actual running configuration instead of relying only on memory of how it was created.

17. Container Port vs Published Host Port

Inspection showed PostgreSQL's:

5432/tcp

without a host binding.

That means:

admin-client → database-v2:5432   ✓
Host:5432                         not published

A container/service port can exist without being published to the host.

18. Troubleshooting Exited (1)

If:

database-v2
Exited (1)

start with:

docker ps -a
docker logs database-v2
docker inspect database-v2

Then follow the evidence:

permission denied
→ inspect mounts / permissions

invalid configuration
→ inspect environment / command / config

incompatible database files
→ inspect image version + volume

missing files
→ inspect mounts

dependency/network failure
→ inspect networking / DNS

General method:

Observe
  ↓
Evidence
  ↓
Hypothesis
  ↓
Investigate relevant subsystem
  ↓
Fix
  ↓
Verify

19. --rm and Named Volumes

--rm automatically removes the container when it exits.

docker run --rm   -v day4-data:/data   ubuntu

For a named volume:

container exits
      ↓
container removed
      ↓
named volume persists

The named volume has its own lifecycle.

20. tmpfs — Know It Exists

Docker also supports temporary memory-backed storage.

tmpfs
  ↓
memory-backed
  ↓
temporary
  ↓
not persistent application data

At this stage, recognize the concept. Day 4 focused on writable layers, named volumes and bind mounts.

Day 4 Final Lab

Architecture:

                   app-net

admin-client ─────────────────→ database
 postgres:18                    postgres:18
                                    │
                                    ▼
                                  db-data
                               Named Volume

The deployments table contained:

docker-api      production
payment-api     staging
frontend        production

The original PostgreSQL container was completely removed. A replacement mounted the same db-data volume and recovered the database/table/records.

The lab demonstrated:

user-defined networking

Docker DNS

PostgreSQL 18

no database host-port publishing

named-volume persistence

container deletion/recreation

bind-mounted configuration

read-only mounts

inspection of mounts/networks/volumes

evidence-driven troubleshooting

Day 4 Command Cheat Sheet

Volumes

docker volume create <name>
docker volume ls
docker volume inspect <name>
docker volume rm <name>

Named volume

docker run -v my-volume:/data image

docker run   --mount type=volume,source=my-volume,target=/data   image

Bind mount

docker run   -v "$(pwd)/config:/config"   image

Read-only bind mount

docker run   -v "$(pwd)/config:/config:ro"   image

Explicit form:

docker run   --mount type=bind,source="$(pwd)/config",target=/config,readonly   image

Inspect

docker inspect <container>
docker volume inspect <volume>
docker network inspect <network>

Troubleshooting

docker ps -a
docker logs <container>
docker inspect <container>

PostgreSQL lab connection

psql -h database-v2 -U postgres -d devops_lab

Day 4 Mental Models

Persistence

Container deleted
      │
      ├── writable layer → deleted
      └── named volume   → persists

Named volume

Docker-managed storage
        │
   ┌────┴────┐
   ▼         ▼
Container A Container B
/data       /storage

Bind mount

Host path
   │
   ▼
Container path

Stateful application

Image + Runtime Configuration + Persistent State
                    ↓
           Stateful Application

Troubleshooting

Observe → Evidence → Hypothesis → Investigate → Fix → Verify

Must Know

Stop is not delete.

Removing a container removes its writable layer.

Important persistent data should not depend only on a disposable container's writable layer.

Named volumes are Docker-managed persistent storage.

Named volumes can outlive containers.

SOURCE and container TARGET are different concepts.

A mount target is not the volume itself.

The same volume can appear at different paths in different containers.

Bind mounts originate from explicit host filesystem paths.

Read-only mounts restrict writes through the mount.

Mounting over a directory obscures underlying image contents; it does not delete them.

Persistent state and runtime configuration have different lifecycles.

Volumes do not preserve deleted container DNS identities.

Internal container communication does not require database host-port publishing.

Troubleshoot from logs/evidence before changing unrelated infrastructure.

Should Understand

-v vs --mount.

Named vs anonymous volumes.

PostgreSQL initialization configuration vs already-initialized persistent state.

Major image versions can change storage layouts.

Inspection is essential when diagnosing existing infrastructure.

Container ports can exist without host bindings.

Know It Exists

tmpfs.

Advanced volume drivers/storage backends.

Database backup/restore is a separate concern from simply using a Docker volume.

Day 4 Core Rules

Stop is not delete.

Container lifecycle and persistent-data lifecycle are separate.

Mount syntax is fundamentally SOURCE → TARGET.

The target path is not the volume itself.

Named volumes are Docker-managed.

Bind mounts originate from explicit host paths.

Mounting over a directory obscures underlying contents.

Volumes preserve data, not container identity.

Database containers should be replaceable without automatically losing persistent state.

Troubleshoot from evidence before changing infrastructure.
