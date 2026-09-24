# Docker Day 3 — Networking, Ports & Docker DNS

## Day 3 Goal

Day 3 focused on how containers communicate with:

- themselves
- other containers
- the Docker host
- services across multiple Docker networks

The central idea is:

```text
Container networking
≠
Host port publishing
```

A container can communicate with another container without exposing that service to the host.

---

# 1. Every Container Has Its Own Network Namespace

Containers do not all share one networking environment.

Each container has its own network namespace containing its own:

- network interfaces
- IP addresses
- routing information
- loopback interface
- network view

Conceptually:

```text
HOST NETWORK NAMESPACE
└── localhost

CONTAINER A NETWORK NAMESPACE
└── localhost

CONTAINER B NETWORK NAMESPACE
└── localhost
```

These are separate networking contexts.

---

# 2. What `localhost` Actually Means

`localhost` means the loopback interface of the **current network namespace**.

Usually:

```text
localhost → 127.0.0.1
```

Therefore:

```text
Host localhost
→ Host

Container A localhost
→ Container A

Container B localhost
→ Container B
```

If a backend runs in Container B:

```text
Container A
localhost:3000
```

does **not** mean:

```text
Container B:3000
```

It points back to Container A itself.

### Core rule

> Inside a container, `localhost` refers to that container's own network namespace.

---

# 3. Docker Bridge Networks

A Docker bridge network can be understood conceptually as a virtual network/switch connecting containers.

```text
          Docker Bridge Network
                 │
        ┌────────┼────────┐
        ▼        ▼        ▼
     frontend  backend  database
```

Containers attached to the same appropriate network can communicate directly.

For same-subnet container communication, traffic does not need to leave through the network's default gateway.

The gateway becomes relevant mainly when traffic needs to leave that local Docker subnet.

---

# 4. Default Bridge vs User-Defined Bridge

Docker provides a default bridge network, but user-defined bridge networks are preferable for application architectures.

Create one:

```bash
docker network create app-network
```

List networks:

```bash
docker network ls
```

Inspect:

```bash
docker network inspect app-network
```

Attach an existing container:

```bash
docker network connect app-network my-container
```

Detach:

```bash
docker network disconnect app-network my-container
```

User-defined bridge networks provide convenient Docker DNS/name resolution between attached containers.

---

# 5. Docker DNS

Instead of discovering and hardcoding container IP addresses, containers on an appropriate user-defined network can communicate using names.

Example:

```text
backend
   │
   │ database:5432
   ▼
Docker DNS
   │
   ▼
current database container IP
```

Prefer:

```text
database:5432
```

instead of:

```text
172.x.x.x:5432
```

because container IP addresses can change when containers are removed and recreated.

### Important nuance

The DNS name is not some permanent record that survives deletion of the container.

Conceptually:

```text
database container exists
        ↓
attached to network
        ↓
name resolves to current endpoint

database container deleted
        ↓
old endpoint disappears

new named container created
        ↓
Docker DNS resolves its current endpoint
```

The stable abstraction you normally program against is the service/container name rather than a hardcoded disposable IP.

---

# 6. Internal Container Communication

Suppose:

```text
backend
   │
   │ database:5432
   ▼
database
```

If both containers share the correct Docker network, the backend does **not** need PostgreSQL to be published with:

```bash
-p 5432:5432
```

for this internal communication.

The containers communicate through the Docker network using the database's internal port.

### Core rule

```text
Container → Container
same Docker network
→ host port publishing not required
```

---

# 7. Port Publishing

Port publishing is used when the **host** needs access to a container service.

Syntax:

```bash
-p HOST_PORT:CONTAINER_PORT
```

Example:

```bash
docker run -p 9000:80 nginx
```

means:

```text
HOST                         CONTAINER

localhost:9000 ───────────→ port 80
```

The Nginx process still listens on its container port.

Docker creates the host-to-container mapping.

### Remember the order

```text
HOST : CONTAINER
```

Example:

```bash
-p 8080:3000
```

means:

```text
Host port 8080
      ↓
Container port 3000
```

---

# 8. `EXPOSE` vs `-p`

These are not the same thing.

Dockerfile:

```dockerfile
EXPOSE 3000
```

documents that the image/application is intended to use container port 3000.

It does **not** publish that port to the host.

Actual host publishing:

```bash
docker run -p 8080:3000 myapp
```

Mental model:

```text
EXPOSE
→ image metadata/documentation

-p
→ runtime host-to-container port mapping
```

Automatic publishing with:

```bash
docker run -P myapp
```

can publish exposed ports to Docker-selected host ports.

Inspect mappings:

```bash
docker ps
docker port <container>
```

---

# 9. Application Binding

Networking can be configured correctly while the application itself is listening on the wrong interface.

Two important addresses:

```text
127.0.0.1
0.0.0.0
```

### `127.0.0.1`

Means:

```text
listen only on this network namespace's loopback interface
```

If an application inside a container binds only to:

```text
127.0.0.1:3000
```

another container may not be able to reach it through the container's network interface even though both containers share a Docker network.

### `0.0.0.0`

Means:

```text
listen on all available IPv4 interfaces
```

For a containerized server that must accept connections through its Docker network interface, binding to:

```text
0.0.0.0
```

is commonly required.

### Important

`0.0.0.0` by itself does **not** mean:

```text
publicly exposed to the Internet
```

Exposure depends on additional infrastructure such as Docker publishing, host firewalling, cloud networking, reverse proxies, etc.

---

# 10. Three Different Networking Questions

Keep these separate:

```text
1. Application binding
   → Where is the process listening?

2. Docker network membership
   → Which containers have a network path to each other?

3. Port publishing
   → Can/how does the host reach the container service?
```

A problem in one layer does not automatically imply a problem in the others.

---

# 11. Network Segmentation

Containers do not all need to belong to the same network.

Consider:

```text
Host
 │
 ▼
Frontend
 │
 │ user-net
 ▼
Backend
 │
 │ server-net
 ▼
Database
```

Network membership:

| Container | user-net | server-net |
|---|---|---|
| Frontend | Yes | No |
| Backend | Yes | Yes |
| Database | No | Yes |

This creates:

```text
Frontend ↔ Backend     ✓
Backend  ↔ Database    ✓
Frontend ↔ Database    ✗ direct shared network
```

The backend acts as the application tier connecting the frontend-facing and database-facing network segments.

### Important distinction

Network segmentation controls which containers have direct network connectivity.

Port publishing controls host access.

These are related but different security/architecture decisions.

---

# 12. Backend on Multiple Networks

A container can be attached to multiple Docker networks.

Example:

```text
             user-net
Frontend ───────────── Backend
                         │
                         │ server-net
                         ▼
                      Database
```

The backend needs:

```text
user-net
```

to communicate with the frontend, and:

```text
server-net
```

to communicate with the database.

The frontend does not need direct membership in `server-net`.

The database does not need direct membership in `user-net`.

---

# 13. Publishing Only What Needs Host Access

In a three-tier lab:

```text
Host
 │
 │ published port
 ▼
Frontend
 │
 │ internal Docker networking
 ▼
Backend
 │
 │ internal Docker networking
 ▼
Database
```

only the frontend may need a host-published port.

The backend and database can remain reachable only through their required Docker networks.

### Core principle

> Do not publish a port merely because two containers need to communicate.

Internal Docker networking handles container-to-container traffic.

---

# 14. Practical DNS Experiment

A useful Day 3 experiment used a custom user-defined network.

Conceptually:

```text
web
 │
 │ user-defined bridge
 ▼
client
```

The client could resolve the web container by name.

For example:

```bash
getent hosts web
```

or an HTTP request could use:

```text
http://web
```

instead of discovering the container IP manually.

When the relevant network relationship was deliberately broken, name resolution/connectivity failed as expected.

This demonstrated that Docker DNS depends on the appropriate network relationship.

---

# 15. Container IPs Are Disposable

Container IPs are implementation details that can change.

Bad application configuration:

```text
DATABASE_HOST=172.18.0.4
```

Better:

```text
DATABASE_HOST=database
```

Why?

```text
database container removed
        ↓
new database container created
        ↓
possibly different IP
```

The service name gives the application a much more useful abstraction.

---

# 16. Browser-Side Frontend Caveat

An important nuance appeared in the Day 3 architecture.

Suppose Docker contains:

```text
frontend
backend
```

and Docker DNS can resolve:

```text
backend
```

from containers on the correct network.

That does **not** mean JavaScript executing in a user's browser can automatically resolve:

```text
http://backend:3000
```

Why?

Because browser-side JavaScript runs in the user's browser, not inside the frontend container's Docker network namespace.

```text
Docker Network

frontend container
backend container
      ↑
      │ Docker DNS works here


User Browser
      │
      └── not automatically part of Docker network
```

A real deployment may use a publicly reachable API hostname or a reverse proxy so the browser can reach the backend.

The Day 3 lab treated the frontend as a containerized service participating in Docker networking; later application Dockerization must account for where code actually executes.

---

# 17. Networking Troubleshooting

When a service is unreachable, do not immediately recreate everything.

Use a layered investigation.

### 1. Does the container exist and run?

```bash
docker ps
docker ps -a
```

### 2. Is the application/main process actually running?

```bash
docker logs <container>
docker inspect <container>
```

### 3. Is the application listening on the expected internal port?

Check application configuration and process behavior.

### 4. Is it bound correctly?

```text
127.0.0.1
vs
0.0.0.0
```

### 5. Do the required containers share the correct network?

```bash
docker network inspect <network>
```

### 6. Are you using the correct service/container name?

Use Docker DNS names rather than stale IPs.

### 7. Does DNS resolve?

For example:

```bash
getent hosts database
```

### 8. Is host access actually required?

If yes, check port publishing.

```bash
docker ps
docker port <container>
```

### 9. Is the mapping reversed?

Correct:

```text
HOST:CONTAINER
```

### 10. Follow evidence

Useful commands:

```bash
docker logs <container>
docker inspect <container>
docker network inspect <network>
docker port <container>
```

---

# 18. Troubleshooting Mental Model

```text
Service unreachable
       │
       ▼
Container running?
       │
       ▼
Process running?
       │
       ▼
Correct internal port?
       │
       ▼
Correct bind address?
       │
       ▼
Correct Docker network?
       │
       ▼
Correct service name / DNS?
       │
       ▼
Need host access?
       │
       └── Yes → inspect -p mapping
```

The goal is to identify which layer is broken rather than treating "networking" as one giant subsystem.

---

# Day 3 Final Lab

The final architecture was:

```text
Host
 │
 │ published frontend port
 ▼
Frontend
 │
 │ user-net
 ▼
Backend
 │
 │ server-net
 ▼
Database
```

More precisely:

```text
                    Docker Host

          user-net               server-net

Frontend ───────── Backend ───────── Database
   │
   │ published port
   ▼
 Host Browser
```

The backend belonged to both networks.

The frontend and database did not share a direct network.

## Lab concepts combined

The lab incorporated knowledge from previous days as well:

- custom Docker image
- Dockerfile
- build-time `ARG`
- runtime environment-variable override
- non-root user
- `ENTRYPOINT` + `CMD`
- PID 1/container lifecycle
- two user-defined bridge networks
- backend connected to both networks
- frontend as the host-published service
- database isolated from direct frontend/host access
- Docker DNS
- deliberate network/DNS failure testing
- image immutability/version testing
- inspection and cleanup

A custom HTML file was also placed into Nginx during the exercise.

The important assessment was not memorizing Nginx's filesystem path; using documentation/search to discover implementation-specific details is normal engineering practice.

The Docker knowledge being tested was how the service was:

```text
configured
networked
published
tested
debugged
```

---

# Day 3 Command Cheat Sheet

## Networks

List:

```bash
docker network ls
```

Create:

```bash
docker network create app-network
```

Inspect:

```bash
docker network inspect app-network
```

Connect existing container:

```bash
docker network connect app-network my-container
```

Disconnect:

```bash
docker network disconnect app-network my-container
```

Remove:

```bash
docker network rm app-network
```

---

## Start Container on a Network

```bash
docker run \
  --name backend \
  --network app-network \
  image
```

---

## Publish Port

```bash
docker run \
  -p 8080:3000 \
  image
```

Remember:

```text
HOST:CONTAINER
```

---

## Publish in Detached Mode

```bash
docker run -d \
  --name web \
  -p 8080:80 \
  nginx
```

---

## Automatic Publishing of Exposed Ports

```bash
docker run -P image
```

---

## Inspect Port Mapping

```bash
docker ps
docker port <container>
```

---

## DNS Test

From an appropriate container:

```bash
getent hosts <container-name>
```

Example:

```bash
getent hosts database
```

---

## Test HTTP Connectivity

If `curl` is available:

```bash
curl http://web
```

or:

```bash
curl http://backend:3000
```

---

## Inspect Container Networking

```bash
docker inspect <container>
```

---

## Inspect Network Membership

```bash
docker network inspect <network>
```

---

## Logs

```bash
docker logs <container>
docker logs -f <container>
```

---

# Day 3 Mental Models

## Localhost

```text
Host localhost        → Host
Container A localhost → Container A
Container B localhost → Container B
```

---

## Port Publishing

```text
Host:8080
    │
    │ -p 8080:3000
    ▼
Container:3000
```

---

## Internal Communication

```text
Backend
   │
   │ database:5432
   ▼
Database

No host -p required
```

---

## Docker DNS

```text
service name
    │
    ▼
Docker DNS
    │
    ▼
current container endpoint/IP
```

---

## Segmentation

```text
Frontend
   │
 user-net
   │
Backend
   │
server-net
   │
Database
```

---

## Three Separate Questions

```text
Application binding
→ where process listens

Docker networking
→ who has a network path

Port publishing
→ how host reaches service
```

---

# Must Know

- Every container has its own network namespace.
- `localhost` means the current namespace itself.
- Containers on the same appropriate network can communicate directly.
- User-defined bridge networks provide useful Docker DNS/name resolution.
- Prefer container/service names to hardcoded container IPs.
- Container IPs can change after recreation.
- `-p` uses `HOST_PORT:CONTAINER_PORT`.
- `EXPOSE` does not publish a port.
- Container-to-container communication does not require host publishing.
- A backend can belong to multiple Docker networks.
- Network segmentation can prevent unnecessary direct connectivity.
- `127.0.0.1` and `0.0.0.0` describe application binding behavior.
- `0.0.0.0` alone does not mean "public Internet."
- Application binding, Docker networking, and host port publishing are separate layers.
- Docker DNS names exist in the context of appropriate Docker network membership.

# Should Understand

- Default bridge vs user-defined bridge.
- Why hardcoded container IPs are fragile.
- Why only externally needed services should normally be published.
- Why frontend/backend/database can use separate networks.
- How to inspect network membership and port mappings.
- Why a browser is not automatically inside the Docker network.
- Why a service can be running yet unreachable because of its bind address.
- Why troubleshooting should move layer by layer.

# Know It Exists

- Docker automatically manages virtual interfaces/routes for bridge networking.
- Real deployments often use reverse proxies/public API hostnames between browser-facing applications and backend services.
- More advanced Docker network drivers exist beyond the bridge networking covered here.

---

# Day 3 Core Rules

1. **`localhost` means the current network namespace.**
2. **Prefer names over disposable container IPs.**
3. **Same-network container traffic does not require `-p`.**
4. **`-p` is `HOST:CONTAINER`.**
5. **`EXPOSE` documents; it does not publish.**
6. **Publish only services that require host access.**
7. **A container can belong to multiple networks.**
8. **Use network segmentation to restrict unnecessary direct connectivity.**
9. **Check application binding when networking looks correct but a service is unreachable.**
10. **Troubleshoot networking layer by layer instead of guessing.**
