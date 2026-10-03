# Docker Day 8 — Three-Service Deployment and Targeted Troubleshooting

## Result: PASS

Built and tested a task-management API deployment with Nginx, a Python/Flask API and PostgreSQL. Practiced runtime inspection, network diagnostics and database persistence.

## Architecture

```text
Host localhost:8080
       |
     Nginx (frontend_net)
       |
     Flask API (frontend_net + backend_net)
       |
     PostgreSQL (backend_net)
       |
   Named volume
```

Only Nginx publishes a host port. The API uses Docker DNS (`db`) to connect to PostgreSQL. Nginx and PostgreSQL have no shared network in the configured architecture; this isolation was configured but not independently penetration-tested.

## Application discovery

- Runtime: Python 3.12; external Python packages: Flask and Psycopg. `os` is part of the standard library.
- Startup: `python3 app.py`.
- Default app bind address: `127.0.0.1`; default port: `5000`.
- Override with `APP_HOST=0.0.0.0`, `APP_PORT=5000`.
- Database environment: `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`.
- `/health` reports the HTTP server is responding; it does not check database connectivity.
- `/tasks` actually queries PostgreSQL and therefore exercises the database connection.

## Dockerfile lesson

```dockerfile
FROM python:3.12-alpine
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py ./
USER nobody
CMD ["python3", "app.py"]
```

Copy dependency manifests before source code to preserve the cached dependency installation layer when application code changes. `ENTRYPOINT ["python3"]` plus `CMD ["api/app.py"]` can also be valid if the copied path matches. Image repository names should be lowercase.

A `.dockerignore` that excludes `requirements.txt` (or `*.txt` without an exception) prevents `COPY requirements.txt ./` from working. Exclude local virtual environments, Python caches, Git metadata and `.env`, but keep build inputs available.

## Compose design

- `frontend`: `nginx:alpine`, publishes `8080:80`, read-only bind mount of `default.conf`, joins `frontend_net`.
- `api`: builds `./api`, sets `APP_HOST=0.0.0.0`, connects to `frontend_net` and `backend_net`, sets `DB_HOST=db` and other DB variables.
- `db`: `postgres:18`, joins `backend_net`, persists `/var/lib/postgresql` using a named volume.
- Database health check with `pg_isready`; `depends_on` with `service_healthy` improves startup coordination but does not guarantee the DB stays available later.
- Nginx forwards requests to `http://api:5000`.
- `${DB_PASSWORD}` is interpolated by Compose from the shell or local `.env`; this is not production-grade secrets management.

Validation and deployment:

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
curl http://localhost:8080/health
curl http://localhost:8080/tasks
```

Actual successful responses observed:

```json
{"status":"healthy"}
[]
```

### Image tag incident

`nginx-alpine` was an incorrect image repository name. Correct reference: `nginx:alpine` (repository `nginx`, tag `alpine`). Read the exact repository/tag in pull errors before assuming an authentication issue.

## Targeted troubleshooting

### Health does not imply database readiness

A successful `/health` response proves the API HTTP endpoint works, not that PostgreSQL is available. Investigate actual DB operations, API error logs, runtime DB variables, database readiness and credentials.

### Runtime inspection

```bash
docker compose exec api printenv DB_HOST
docker compose exec api printenv APP_HOST
docker compose exec api sh
# Inside: cat /app/app.py; env; pwd; ls -la
```

`docker inspect` can also show configured environment and mounts. `docker exec` directly checks the running container's environment and files.

### Loopback-binding incident

Deliberately setting `APP_HOST=127.0.0.1` made the API listen only on its own loopback. The application logs revealed `127.0.0.1:5000`; Nginx could not reach it through the Docker network. Restore `APP_HOST=0.0.0.0` and recreate the API.

Key distinction: sharing a network and resolving a service name do not prove the application is listening on a reachable interface and port.

### Disposable debugging container

```bash
docker network ls
docker run --rm -it --network <actual-frontend-network> alpine:3.20 sh
# Inside:
apk add --no-cache curl
curl -v http://api:5000/health
```

The user successfully received HTTP 200 from the temporary debugging container, confirming service-name resolution, TCP connectivity and an HTTP response independently of Nginx. If Nginx were still returning 502, the next investigation would focus on its actual upstream configuration and runtime state.

Interpret diagnostic results:

- Name resolution failure: investigate DNS/network membership.
- Name resolves, connection refused: investigate listener, target port and process.
- Timeout: investigate reachability, filtering and target availability.
- HTTP 200: that particular client-to-service HTTP path works.
- HTTP 500: HTTP connection worked; investigate application error.

## Persistence verification

Created a row using `psql`, then recreated the database container with:

```bash
docker compose up -d --force-recreate db
docker compose ps
curl http://localhost:8080/tasks
```

Observed response after replacement:

```json
[{"id":1,"title":"Day 8 persistence test"}]
```

Actual mount inspection reported:

```text
Source: /var/lib/docker/volumes/day8-task-api_db-data/_data
Destination: /var/lib/postgresql
```

**Correction:** This is a **Docker named volume**, not a bind mount. Docker manages its host storage location. A bind mount instead uses an explicitly specified host path. Both store data outside the container's writable layer, but their configuration and management differ. Recreating the database container reattached the existing named volume.

A named volume is persistence, not a substitute for database backups.

## Day 8 quick-reference commands

```bash
# Compose state and logs
docker compose ps
docker compose logs --tail=30 api
docker compose logs --tail=30 frontend

# Runtime inspection
docker compose exec api printenv APP_HOST
docker compose exec api printenv DB_HOST
docker compose exec frontend cat /etc/nginx/conf.d/default.conf

# Network inspection
docker network ls
docker network inspect <network>

# Temporary debugger
docker run --rm -it --network <network> alpine:3.20 sh

# Database check
docker compose exec db psql -U taskuser -d tasksdb

# Mount inspection
docker compose ps -q db
docker inspect <container-id> --format '{{json .Mounts}}'

# Recreate and verify
docker compose up -d --force-recreate api
docker compose up -d --force-recreate db
curl http://localhost:8080/health
curl http://localhost:8080/tasks
```

## Must know / next steps

**Must know:** distinguish DNS, TCP and HTTP success; distinguish API health from database health; inspect actual runtime configuration; identify bind mounts versus named volumes; prove persistence by recreating a container and querying real data.

**Next:** Day 9 production Docker: image optimization, security, health checks, restart behavior, signals, image tags/registries and operational practices. A full Day 10 remains conditional on meaningful gaps after Day 9.
