# Docker Day 5 --- Docker Compose

## Status

**Completed:** Day 5\
**Focus:** Docker Compose, multi-container applications, service
networking, runtime configuration, persistence, dependencies,
healthchecks, and Compose lifecycle.

------------------------------------------------------------------------

# 1. Why Docker Compose Exists

Running a multi-container application manually can require many separate
commands:

-   create networks
-   create volumes
-   build custom images
-   start frontend containers
-   start backend containers
-   start databases
-   inject environment variables
-   publish ports
-   connect containers to the correct networks

Docker Compose lets us describe that application architecture
declaratively in a YAML file, normally:

``` text
compose.yaml
```

Then:

``` bash
docker compose up
```

creates and starts the resources described by that file.

## Core mental model

``` text
Dockerfile
    ↓
How do I BUILD one image?

Compose
    ↓
How do the application's services RUN TOGETHER?
```

Compose does not replace Docker. It coordinates the same Docker concepts
learned during Days 1--4.

------------------------------------------------------------------------

# 2. Basic Compose Structure

A simple Compose file:

``` yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

This describes a service called `web`.

Conceptually:

``` text
Compose Project
│
├── Default Network
│
└── Service: web
    └── Container
        ├── Image: nginx:alpine
        └── Host 8080 → Container 80
```

Run it with:

``` bash
docker compose up
```

Detached:

``` bash
docker compose up -d
```

------------------------------------------------------------------------

# 3. Service vs Container

In:

``` yaml
services:
  web:
    image: nginx:alpine
```

`web` is the **Compose service name**.

It is not conceptually identical to the generated container name.

Compose may create a container with a name similar to:

``` text
day5-compose-web-1
```

A useful model:

``` text
Service
  ↓
Defines how one or more containers should run
```

Other services normally communicate with it using the stable **service
name**, such as:

``` text
web
backend
database
```

rather than depending on generated container names or disposable IP
addresses.

------------------------------------------------------------------------

# 4. Compose Project Naming

Compose commonly generates resource names based on:

``` text
project + service/resource + instance
```

For example:

``` text
day5-compose-web-1
day5-compose_default
```

Applications should generally use service-name DNS rather than generated
container names.

------------------------------------------------------------------------

# 5. `image:` vs `build:`

## `image:`

``` yaml
services:
  web:
    image: nginx:alpine
```

Means:

> Use an existing image.

Docker may pull it if it is not available locally.

## `build:`

``` yaml
services:
  backend:
    build: ./backend
```

Means:

> Build an image using this build context.

Example:

``` text
backend/
├── Dockerfile
└── app.sh
```

with:

``` yaml
backend:
  build: ./backend
```

Conceptually:

``` text
./backend
    │
    ├── Dockerfile
    └── Build Context
          ↓
       Build image
          ↓
       Container
```

## Key distinction

``` text
Dockerfile → instructions for building an image
Compose    → instructions for assembling/running application services
```

------------------------------------------------------------------------

# 6. Example Backend Dockerfile

The Day 5 backend used concepts from Day 2:

``` dockerfile
FROM ubuntu:24.04

WORKDIR /app

COPY app.sh .

RUN chmod +x app.sh
RUN useradd -m devops

USER devops

CMD ["./app.sh"]
```

Example `app.sh`:

``` bash
#!/bin/bash

echo "========================"
echo "   Backend Service"
echo "========================"
echo "Environment: $APP_ENV"

while true
do
    echo "Backend is alive - $(date)"
    sleep 10
done
```

Important practical point:

``` dockerfile
RUN useradd -m devops
```

is preferable here to an interactive user-creation command.

------------------------------------------------------------------------

# 7. Environment Variables in Compose

Docker CLI:

``` bash
docker run -e APP_ENV=development ...
```

Compose equivalent:

``` yaml
services:
  backend:
    environment:
      APP_ENV: development
```

Another valid syntax:

``` yaml
environment:
  - APP_ENV=development
```

## Important distinction

``` text
Dockerfile ENV
    ↓
Default environment configuration stored in image config

docker run -e
    ↓
Runtime container configuration

Compose environment:
    ↓
Runtime container configuration
```

Changing a Compose runtime environment variable does **not** inherently
require rebuilding the image.

For example, changing:

``` yaml
APP_ENV: development
```

to:

``` yaml
APP_ENV: production
```

changes container configuration. Compose may recreate the container, but
the underlying application image does not need rebuilding solely because
the runtime variable changed.

------------------------------------------------------------------------

# 8. Compose Networking

When services do not specify custom networks, Compose normally creates a
project-scoped default network and attaches the services to it.

Example:

``` text
day5-compose_default
```

Services sharing a Compose network receive Docker service-name DNS.

For example:

``` text
web
 │
 │ backend
 ▼
Docker DNS
 │
 ▼
backend's current container IP
```

Therefore application configuration should normally use:

``` text
BACKEND_HOST=backend
```

instead of hardcoding:

``` text
BACKEND_HOST=172.x.x.x
```

Container IP addresses are disposable. Service names provide a stable
abstraction.

------------------------------------------------------------------------

# 9. Custom Networks

Networks can be declared at the top level:

``` yaml
networks:
  app-net:
  db-net:
```

Services join them:

``` yaml
services:
  web:
    networks:
      - app-net

  backend:
    networks:
      - app-net
      - db-net
```

Architecture:

``` text
web ─── app-net ─── backend ─── db-net ─── database
```

Membership:

  Service    app-net   db-net
  ---------- --------- --------
  web        Yes       No
  backend    Yes       Yes
  database   No        Yes

This means:

``` text
web → backend       YES
backend → database  YES
web → database      NO
```

This is network segmentation.

Only services that need to communicate should share the relevant
network.

------------------------------------------------------------------------

# 10. Port Publishing vs Internal Communication

Example:

``` yaml
web:
  ports:
    - "8080:80"
```

means:

``` text
Host port 8080 → Container port 80
```

This is equivalent conceptually to:

``` bash
docker run -p 8080:80 ...
```

Internal container-to-container communication on a shared Docker network
does **not** require host port publishing.

Therefore a database can remain unexposed to the host while the backend
still communicates with it:

``` text
Host
 │
 X   no database port published
 │
database

backend ── db-net ── database
              ✓
```

------------------------------------------------------------------------

# 11. Named Volumes in Compose

There are two relevant locations for `volumes:`.

## Top-level declaration

``` yaml
volumes:
  db-data:
```

This declares a named volume.

## Service-level mount

``` yaml
services:
  database:
    volumes:
      - db-data:/var/lib/postgresql
```

This tells the database service to mount that volume.

Think of the YAML tree as:

``` text
Compose
│
├── services
│   └── database
│       └── volumes
│           └── mount db-data
│
└── volumes
    └── declare db-data
```

The syntax:

``` yaml
- db-data:/var/lib/postgresql
```

maps conceptually to:

``` bash
-v db-data:/var/lib/postgresql
```

where:

``` text
db-data                    /var/lib/postgresql
   ↑                                ↑
Docker-managed source          container target
```

------------------------------------------------------------------------

# 12. PostgreSQL 18 Persistence

For the PostgreSQL 18 image used in this lab:

``` yaml
image: postgres:18
```

the persistent volume was mounted at:

``` text
/var/lib/postgresql
```

Example:

``` yaml
database:
  image: postgres:18
  volumes:
    - db-data:/var/lib/postgresql
```

This matters because PostgreSQL 18+ official-image storage layout
differs from the older convention commonly seen in tutorials.

For this lab, use:

``` text
/var/lib/postgresql
```

rather than blindly copying older `/var/lib/postgresql/data` examples.

------------------------------------------------------------------------

# 13. Container Lifecycle vs Volume Lifecycle

This is one of the most important concepts from Days 4 and 5:

``` text
Container lifecycle ≠ Volume lifecycle
```

Running:

``` bash
docker compose down
```

removes the service containers and Compose-created networks, but named
volumes are normally retained.

Therefore:

``` text
Old PostgreSQL container
        ↓
      removed

db-data
        ↓
      retained

New PostgreSQL container
        ↓
mounts same db-data
        ↓
sees existing initialized database state
```

The new PostgreSQL container **reuses** the existing persistent state.

It does not need to recreate the previous container.

A volume is still **not a backup**. Separate backup procedures are
required.

------------------------------------------------------------------------

# 14. PostgreSQL Initialization Variables

Example:

``` yaml
environment:
  POSTGRES_DB: devops
  POSTGRES_PASSWORD: devpassword
```

These variables participate in initialization of a fresh PostgreSQL
cluster.

Important Day 4/5 rule:

``` text
Initialization configuration ≠ continuous mutation of persistent state
```

If an already-initialized PostgreSQL volume is mounted into a
replacement container, simply changing initialization environment
variables does not automatically recreate or transform the existing
cluster.

------------------------------------------------------------------------

# 15. `depends_on`

Example:

``` yaml
backend:
  depends_on:
    - database
```

Basic dependency ordering tells Compose that the database should be
started before the backend.

But:

``` text
Container started ≠ Application ready
```

A database container can be running while PostgreSQL is still
initializing.

Example race:

``` text
0.0s  database container starts
0.1s  backend starts
0.2s  backend attempts DB connection
1.0s  PostgreSQL still initializing
4.0s  PostgreSQL finally ready
```

The backend could fail before PostgreSQL becomes ready.

Basic startup ordering alone does not establish application readiness.

------------------------------------------------------------------------

# 16. Healthchecks

A healthcheck performs an actual test against the application inside a
running container.

For PostgreSQL:

``` bash
pg_isready
```

can check whether PostgreSQL is ready to accept connections.

Example:

``` yaml
database:
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U postgres -d devops"]
    interval: 5s
    timeout: 5s
    retries: 5
```

Docker can distinguish:

``` text
Container status        Health

running                 starting
running                 healthy
running                 unhealthy
```

A container being `running` does not imply it is `healthy`.

------------------------------------------------------------------------

# 17. `depends_on` + Healthcheck

The backend can wait for the database health condition:

``` yaml
backend:
  depends_on:
    database:
      condition: service_healthy
```

Combined flow:

``` text
Start database container
        ↓
PostgreSQL initializes
        ↓
Healthcheck runs
        ↓
pg_isready succeeds
        ↓
database = healthy
        ↓
backend starts
```

## Where each configuration belongs

The **healthcheck belongs to the database**, because PostgreSQL is what
is being tested.

The **depends_on belongs to the backend**, because the backend is the
dependent service.

``` text
database
└── healthcheck

backend
└── depends_on
    └── database
        └── service_healthy
```

------------------------------------------------------------------------

# 18. `.env` vs `env_file`

These are related but different concepts.

## `.env` --- Compose interpolation

Example `.env`:

``` env
WEB_PORT=8080
```

Compose:

``` yaml
web:
  ports:
    - "${WEB_PORT}:80"
```

Compose resolves:

``` text
WEB_PORT=8080
      ↓
${WEB_PORT}
      ↓
8080
      ↓
"8080:80"
```

This configures the Compose model.

It does **not automatically inject `WEB_PORT` into the web container**.

Therefore:

``` bash
docker compose exec web env
```

does not necessarily show:

``` text
WEB_PORT=8080
```

unless the variable is explicitly passed into that service.

------------------------------------------------------------------------

# 19. `env_file` --- Container Environment

Example `backend.env`:

``` env
APP_ENV=development
DB_HOST=database
DB_PORT=5432
DB_NAME=devops
```

Compose:

``` yaml
backend:
  env_file:
    - backend.env
```

Now those values become environment variables inside the backend
container.

Conceptually:

``` text
backend.env
     ↓
env_file
     ↓
backend container
├── APP_ENV=development
├── DB_HOST=database
├── DB_PORT=5432
└── DB_NAME=devops
```

The important distinction:

``` text
.env + ${VARIABLE}
    ↓
Compose interpolation/configuration

env_file:
    ↓
Environment variables inside a service container
```

Neither should be treated as a secure secrets vault merely because the
filename begins with a dot.

------------------------------------------------------------------------

# 20. Secrets Reminder

Do not assume:

``` text
environment variable = secret manager
```

Avoid committing real passwords, API keys, tokens, or credentials to
Git.

For sensitive production configuration, use an appropriate secrets
mechanism, such as Compose secrets where suitable or a cloud/provider
secret manager.

The general model remains:

``` text
Image
    → application artifact

Runtime configuration
    → deployment configuration

Secrets
    → dedicated secure secret handling
```

------------------------------------------------------------------------

# 21. `docker compose config`

A highly useful troubleshooting command:

``` bash
docker compose config
```

It parses and resolves the Compose configuration.

Use it when:

-   YAML indentation is questionable
-   variables are interpolated
-   you want to see the resolved configuration
-   Compose reports configuration errors
-   you are unsure what the file actually means

This is preferable to randomly changing indentation until the file
works.

------------------------------------------------------------------------

# 22. YAML Indentation

YAML is indentation-sensitive.

Incorrect:

``` yaml
services:
  database:
    image: postgres:18

  volumes:
    - db-data:/var/lib/postgresql
```

Here, Compose may interpret `volumes` as another entry under `services`.

Correct:

``` yaml
services:
  database:
    image: postgres:18
    volumes:
      - db-data:/var/lib/postgresql

volumes:
  db-data:
```

Mental model:

``` text
Indentation = ownership
```

Read the YAML as a tree rather than trying to memorize it as text.

------------------------------------------------------------------------

# 23. Reusable Compose Structure

You do **not** need to memorize every property. Use this as a reference:

``` yaml
services:

  service-name:
    image: some-image:tag

    # OR build a custom image:
    # build: ./path

    ports:
      - "HOST_PORT:CONTAINER_PORT"

    environment:
      KEY: value

    # OR:
    # env_file:
    #   - app.env

    networks:
      - network-name

    volumes:
      - volume-name:/container/path

    depends_on:
      dependency-name:
        condition: service_healthy

    healthcheck:
      test: ["CMD-SHELL", "some-health-command"]
      interval: 5s
      timeout: 5s
      retries: 5


networks:
  network-name:


volumes:
  volume-name:
```

Not every service needs every property.

------------------------------------------------------------------------

# 24. Day 5 Reference Architecture

The architecture built conceptually during Day 5:

``` text
                         HOST
                          │
                      8080 → 80
                          │
                          ▼
                         web
                          │
                       app-net
                          │
                          ▼
                       backend
                          │
                        db-net
                          │
                          ▼
                      database
                          │
                       db-data
                          │
                          ▼
                  Persistent Storage
```

Rules:

``` text
web:
- app-net
- host port published
- no db-net

backend:
- app-net
- db-net
- no host port required for this architecture
- waits for healthy database

database:
- db-net
- no host port published
- persistent named volume
- healthcheck
```

This gives:

``` text
User → Frontend       YES
Frontend → Backend    YES
Backend → PostgreSQL  YES
Frontend → PostgreSQL NO
Host → PostgreSQL     NO direct published port
```

------------------------------------------------------------------------

# 25. DNS Troubleshooting Scenario

Suppose:

``` env
DB_HOST=wrong-database
```

but the actual service is:

``` yaml
services:
  database:
```

Then the backend tries to resolve:

``` text
wrong-database
```

Docker DNS has no matching service/network alias, so service discovery
fails.

Important:

``` text
depends_on does NOT fix DNS
```

The database could be completely healthy while the backend still fails
because it is using the wrong hostname.

------------------------------------------------------------------------

# 26. Network Troubleshooting Scenario

Suppose:

``` text
backend → app-net only
database → db-net only
```

Even if:

``` env
DB_HOST=database
```

is correct and PostgreSQL is healthy, the backend and database do not
share a network.

Therefore they cannot communicate through that intended Docker network
path.

Correct architecture:

``` text
backend
├── app-net
└── db-net

database
└── db-net
```

Docker service discovery is network-scoped.

------------------------------------------------------------------------

# 27. Compose Lifecycle

## Stop

``` bash
docker compose stop
```

Conceptually:

``` text
Containers stopped
Containers retained
Project resources retained
```

They can be started again:

``` bash
docker compose start
```

## Down

``` bash
docker compose down
```

Conceptually:

``` text
service containers → removed
Compose-created networks → removed
named volumes → retained by default
images → retained
```

## Down with volumes

``` bash
docker compose down -v
```

Conceptually:

``` text
service containers → removed
Compose-created networks → removed
project named volumes → removed ⚠️
images → retained
```

Be especially careful with `-v` when databases contain important state.

------------------------------------------------------------------------

# 28. Image Lifecycle

Normal:

``` bash
docker compose down
```

does not mean:

``` text
delete all application images
```

Images are separate artifacts and remain available unless explicitly
removed through appropriate image-removal operations/options.

This reflects the broader Docker lifecycle model:

``` text
Image lifecycle
Container lifecycle
Volume lifecycle
Network lifecycle
```

are related but distinct.

------------------------------------------------------------------------

# 29. Compose Operational Commands

## Start/create application

``` bash
docker compose up
```

Detached:

``` bash
docker compose up -d
```

Build where necessary and start:

``` bash
docker compose up -d --build
```

------------------------------------------------------------------------

## Inspect service state

``` bash
docker compose ps
```

------------------------------------------------------------------------

## Logs

All services:

``` bash
docker compose logs
```

Specific service:

``` bash
docker compose logs backend
```

Follow logs:

``` bash
docker compose logs -f backend
```

------------------------------------------------------------------------

## Execute command inside running service container

``` bash
docker compose exec backend sh
```

Example:

``` bash
docker compose exec backend env
```

------------------------------------------------------------------------

## Build services

``` bash
docker compose build
```

------------------------------------------------------------------------

## Pull images

``` bash
docker compose pull
```

------------------------------------------------------------------------

## Validate/resolve configuration

``` bash
docker compose config
```

------------------------------------------------------------------------

## Stop without removal

``` bash
docker compose stop
```

Restart stopped Compose containers:

``` bash
docker compose start
```

------------------------------------------------------------------------

## Remove application containers/networks

``` bash
docker compose down
```

Remove them plus named volumes:

``` bash
docker compose down -v
```

Use `-v` carefully.

------------------------------------------------------------------------

# 30. Troubleshooting Workflow

Do not randomly change Compose configuration.

Use an evidence-driven process:

``` text
Observe
   ↓
Identify failing layer
   ↓
Form hypothesis
   ↓
Inspect relevant subsystem
   ↓
Fix
   ↓
Verify
```

Useful commands:

``` bash
docker compose ps
docker compose logs SERVICE
docker compose config
docker compose exec SERVICE sh

docker network ls
docker network inspect NETWORK

docker volume ls
docker volume inspect VOLUME

docker inspect CONTAINER
```

Examples:

``` text
Wrong hostname
    → DNS/service discovery

Services share no network
    → network topology

Database running but not ready
    → health/readiness

Data disappears
    → volume/mount/lifecycle investigation

Wrong runtime value
    → environment/env_file/interpolation

Compose rejects file
    → YAML/config structure; run docker compose config
```

------------------------------------------------------------------------

# 31. Must Know

You should be able to explain these without documentation:

-   What Docker Compose is.
-   Dockerfile vs Compose.
-   Service vs container.
-   `image:` vs `build:`.
-   `ports:` uses HOST:CONTAINER.
-   Containers communicate internally without host port publishing when
    they share the appropriate Docker network.
-   Compose service names provide DNS on shared networks.
-   How to attach services to custom networks.
-   Why frontend/backend/database can be segmented across two networks.
-   How a named volume is declared and mounted conceptually.
-   Container lifecycle is separate from volume lifecycle.
-   `docker compose down` does not normally remove named volumes.
-   `docker compose down -v` removes named volumes and can destroy
    persistent state.
-   Basic `depends_on` ordering is not the same as application
    readiness.
-   A healthcheck can distinguish running from healthy.
-   `condition: service_healthy` lets a dependent service wait for
    health.
-   `.env` interpolation and `env_file` are different.
-   Runtime environment changes do not inherently require rebuilding an
    image.
-   `docker compose config` is useful for validation and
    troubleshooting.

------------------------------------------------------------------------

# 32. Should Understand

You should understand these concepts even if you check syntax in
documentation:

-   Compose project naming.
-   Generated default networks.
-   Top-level resources vs service-level resource usage.
-   Healthcheck timing fields.
-   Why application readiness matters.
-   Why service-name DNS is better than hardcoded container IPs.
-   Why a database normally should not have its host port published
    unless required.
-   Why a backend can belong to two networks.
-   Why environment files are not automatically secure secret stores.
-   How Compose recreates containers when service configuration changes.
-   Why PostgreSQL can reuse an initialized volume after container
    replacement.

------------------------------------------------------------------------

# 33. Know It Exists

You do not need mastery yet:

-   Compose secrets.
-   advanced healthcheck configuration
-   profiles
-   overrides/multiple Compose files
-   anchors/extensions
-   scaling services
-   external networks
-   external volumes
-   advanced restart policies
-   production orchestration beyond Compose

These can be introduced when the roadmap requires them.

------------------------------------------------------------------------

# 34. Common Mistakes

## Mistake: treating a service name as a container name

Better model:

``` text
service definition → one or more service containers
```

------------------------------------------------------------------------

## Mistake: using Dockerfile `ENV` syntax inside Compose

Wrong:

``` yaml
ENV: APP_ENV=development
```

Correct concept:

``` yaml
environment:
  APP_ENV: development
```

------------------------------------------------------------------------

## Mistake: putting a service volume mount at the wrong indentation

Wrong ownership can make Compose interpret `volumes` as another service.

Remember:

``` text
Indentation = ownership
```

------------------------------------------------------------------------

## Mistake: assuming `.env` variables automatically enter containers

They do not.

``` text
.env interpolation → Compose configuration

environment/env_file → container environment
```

------------------------------------------------------------------------

## Mistake: assuming `depends_on` means dependency is ready

Basic startup ordering alone is insufficient.

Use a meaningful healthcheck where readiness matters.

------------------------------------------------------------------------

## Mistake: publishing every service port

Internal services can communicate over Docker networks without exposing
their ports to the host.

------------------------------------------------------------------------

## Mistake: using container IP addresses

Prefer:

``` text
database:5432
```

over a disposable container IP.

------------------------------------------------------------------------

## Mistake: running `docker compose down -v` casually

`-v` can remove persistent named volumes.

------------------------------------------------------------------------

# 35. Day 5 Cheat Sheet

## Typical structure

``` yaml
services:
  frontend:
    image: nginx:alpine
    ports:
      - "8080:80"
    networks:
      - app-net

  backend:
    build: ./backend
    env_file:
      - backend.env
    networks:
      - app-net
      - db-net
    depends_on:
      database:
        condition: service_healthy

  database:
    image: postgres:18
    environment:
      POSTGRES_DB: devops
      POSTGRES_PASSWORD: devpassword
    networks:
      - db-net
    volumes:
      - db-data:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d devops"]
      interval: 5s
      timeout: 5s
      retries: 5

networks:
  app-net:
  db-net:

volumes:
  db-data:
```

## Core commands

``` bash
# Create/start
docker compose up
docker compose up -d
docker compose up -d --build

# Status
docker compose ps

# Logs
docker compose logs
docker compose logs backend
docker compose logs -f backend

# Execute
docker compose exec backend sh
docker compose exec backend env

# Configuration
docker compose config

# Images
docker compose build
docker compose pull

# Stop/restart existing
docker compose stop
docker compose start

# Remove containers/networks
docker compose down

# Remove containers/networks AND named volumes
docker compose down -v
```

## Network model

``` text
Frontend ── app-net ── Backend ── db-net ── Database
```

## Persistence model

``` text
Container removed
      ≠
Named volume removed
```

## Readiness model

``` text
running ≠ ready

healthcheck
    ↓
healthy
    ↓
dependent service can start
```

## Configuration model

``` text
Dockerfile ENV
→ image default

Compose environment/env_file
→ container runtime environment

.env + ${VAR}
→ Compose interpolation
```

------------------------------------------------------------------------

# 36. Day 5 Final Takeaways

The key lesson from Day 5 is not memorizing YAML.

It is being able to look at a Compose file and understand the
infrastructure it describes:

``` text
Which services exist?
Which images are used or built?
Which ports are exposed?
Which services can communicate?
Which data persists?
Which runtime variables are injected?
Which service depends on another?
How is readiness determined?
What survives stop/down/removal?
```

The target skill is:

> **Read Compose confidently, modify it safely, understand the Docker
> resources it creates, and consult documentation when exact syntax is
> forgotten.**

That is more useful than trying to memorize every Compose property.

------------------------------------------------------------------------

# Day 5 Result

**PASS**

Strong areas: - Compose architecture - Docker networking model -
service-name DNS - runtime configuration - persistence/lifecycle -
dependency vs readiness distinction - healthchecks - multi-network
segmentation

Current improvement area: - YAML/Compose syntax fluency

That syntax fluency should improve naturally through repeated real
application Dockerization rather than rote memorization.

## Next

**Docker Day 6 --- Real Application Dockerization**

The next stage applies Days 1--5 together to a more realistic
application rather than isolated Docker exercises.
