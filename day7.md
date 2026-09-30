# Docker Day 7 --- Troubleshooting & Debugging

## Outcome

Day 7 focused on evidence-based diagnosis:

**Observe → Gather evidence → Form hypothesis → Inspect → Root cause →
Fix → Verify**

## Incident 1 --- Container exits

-   `Exited (0)` means successful termination, not necessarily a crash.
-   The shell script was PID 1/main process and completed normally.
-   A server container needs its actual long-running server process as
    the main process.

## Incident 2 --- Wrong published port

Application listened on container port 5000, but deployment used:

``` bash
docker run -p 8080:8000 ...
```

Correct:

``` bash
docker run -p 8080:5000 ...
```

`EXPOSE 5000` is metadata/documentation. It does not create the
host-to-container mapping.

## Incident 3 --- Container networking

Frontend and backend were placed on different networks. Nginx reported:

``` text
host not found in upstream "backend"
```

The configuration file was found; the hostname `backend` could not be
resolved through a shared Docker network.

Correct architecture:

``` text
frontend → app_net ← backend
```

Publishing the backend to the host is not the proper fix for an intended
container-to-container path.

## Incident 4 --- Bind mount path

Application read:

``` text
/app/config.txt
```

but the bind mount targeted:

``` text
/app/settings/config.txt
```

The application therefore continued reading the image's original file.

Mounting onto `/app/config.txt` obscures the image's original file while
the mount exists; it does not delete or overwrite the image content.

## Incident 5 --- Persistence

Original PostgreSQL data remained in the named volume `company-db-data`.
The replacement container accidentally used `company-db-new`.

**Container lifecycle ≠ named-volume lifecycle.**

Reconnect the correct volume to recover the data.

For the PostgreSQL 18 lab, persistent data was mounted at
`/var/lib/postgresql`. Initialization variables such as `POSTGRES_DB`
and `POSTGRES_PASSWORD` apply when initializing a fresh cluster; an
already initialized volume is reused rather than reinitialized.

A volume is not a backup.

## Incident 6 --- Loopback binding

The API listened on:

``` text
127.0.0.1:5000
```

Nginx was another container, so its request arrived through the API
container's Docker network interface.

Correct server binding:

``` text
0.0.0.0:5000
```

`127.0.0.1` = this container's loopback only.

`0.0.0.0` = all IPv4 interfaces in the container. This does not by
itself mean public Internet exposure.

## Runtime inspection with docker exec

Enter an existing running container:

``` bash
docker exec -it <container> sh
docker compose exec <service> sh
```

Useful checks:

``` bash
whoami
pwd
ls -la
cat <file>
env
printenv APP_ENV
ps
ps aux
ss -lnt
```

Minimal images may not contain `ss`, `curl`, `ping`, Bash, or full
process utilities. A missing diagnostic command is not evidence that the
corresponding subsystem is broken.

You can also execute one command without opening a shell:

``` bash
docker exec <container> cat /app/server.py
docker compose exec api printenv APP_ENV
```

## docker exec vs docker run

``` bash
docker exec -it container sh
```

starts another process inside an **existing running container**. Exiting
that shell does not stop the main application.

``` bash
docker run -it image sh
```

creates a **new container** from the image and uses `sh` as that new
container's main process. When that shell exits, the new container
stops.

`docker exec` does not run a process "on top of PID 1"; it adds another
process to the existing container.

## Listening sockets

When available:

``` bash
ss -lnt
```

Useful evidence:

``` text
127.0.0.1:5000 → loopback only
0.0.0.0:5000   → all IPv4 interfaces
```

This can expose a bind-address problem without requiring detailed
knowledge of application source code.

## Disposable debug containers

Instead of adding debugging packages to a minimal production image:

``` bash
docker run --rm -it --network <network> alpine:3.20 sh
```

Then, where appropriate:

``` bash
ping -c 2 <service>
apk add --no-cache curl
curl http://<service>:<port>
```

Example reasoning:

``` text
DNS resolves service? YES
Connection to port?   NO
```

That eliminates name-resolution failure and directs investigation toward
the target port, bind address, process state, or other connectivity
controls.

Benefits: - production image stays minimal - debugging tools remain
temporary - application image/runtime is not unnecessarily modified -
`--rm` cleans up the debug container after exit

## Troubleshooting framework

### Container not running

``` text
docker ps -a
→ logs
→ inspect state/exit code
→ determine crash vs normal completion
```

### Host cannot reach application

Check: - container running? - correct published host/container ports? -
application listening on expected port? - correct bind address? -
process healthy?

### Container cannot reach container

Check: - both running? - shared network? - service name resolves? -
correct destination port? - target listens on reachable interface? -
target application healthy?

### Configuration ignored

Check: - actual runtime environment - exact mount source/target - exact
path application reads - image config vs runtime config - mount
obscuring

### Persistent data missing

Check: - exact volume attached - old volume still exists? - correct
mount target? - accidentally created fresh volume? - application's
initialization behavior?

## Must Know

-   Main process lifecycle controls container lifecycle.
-   Exit code 0 can be normal successful termination.
-   Logs and runtime state are evidence.
-   `EXPOSE` does not publish ports.
-   Host→container and container→container networking are different.
-   Shared network membership does not prove the application accepts
    connections.
-   Successful Docker DNS does not prove the target port/application
    works.
-   `127.0.0.1` is container-local loopback.
-   `0.0.0.0` listens on all IPv4 interfaces.
-   Bind mounts must target the path actually read.
-   Mounts obscure rather than delete underlying image content.
-   Named volumes survive ordinary container deletion.
-   `docker exec` is a core runtime-inspection tool.
-   Test a hypothesis before declaring it the root cause.
-   Verify after every fix.

## Should Understand

-   exit codes
-   Nginx 502/upstream errors as localization evidence
-   service-name discovery
-   environment/filesystem/process/socket inspection
-   minimal-image debugging limitations
-   disposable debug containers
-   PostgreSQL initialization with persistent data

## Know It Exists

-   specialized debug/toolbox images
-   deeper namespace/container debugging
-   production observability
-   network-policy/firewall troubleshooting
-   container security diagnostics

## Command Cheat Sheet

``` bash
# State
docker ps
docker ps -a
docker compose ps
docker compose ps -a

# Logs
docker logs <container>
docker logs -f <container>
docker compose logs
docker compose logs <service>

# Inspect
docker inspect <container>
docker port <container>
docker network ls
docker network inspect <network>
docker volume ls
docker volume inspect <volume>
docker compose config

# Runtime inspection
docker exec -it <container> sh
docker compose exec <service> sh
docker exec <container> env
docker exec <container> printenv APP_ENV
docker exec <container> cat /path/to/file

# Temporary debugger
docker run --rm -it --network <network> alpine:3.20 sh

# Rebuild and verify
docker compose up -d --build
docker compose ps
curl http://localhost:<port>
```

## Day 7 Result --- PASS

Strong areas: - process-lifecycle diagnosis - logs and exit-code
reasoning - host/container port mapping - Docker network inspection -
bind-mount path diagnosis - volume lifecycle and PostgreSQL
persistence - systematic elimination of working subsystems

New skill: - runtime inspection using `docker exec` - inspecting files,
environment, processes, and listening sockets - disposable debugging
containers

Main improvement target: **When a hypothesis looks plausible, test it
with runtime evidence before declaring it the root cause.**
