# Docker Day 9 — Production Docker & Independent Configuration

## Result: PASS — Docker Core Series Complete

### Independent Dockerfile
You independently built and ran the Inventory API. Correct production pattern:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
USER nobody
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

Key correction: exec-form CMD requires the executable and each argument as separate array elements.

Useful `.dockerignore`:

```text
__pycache__/
*.pyc
.git/
.venv/
venv/
.env
```

Dependency manifests should be copied before frequently changing source files so Docker can reuse dependency-installation layers.

### Compose Mental Model

For every deployment ask:

1. SERVICES — what containers exist?
2. IMAGE/BUILD — image or build context?
3. CONFIGURATION — runtime variables/config?
4. NETWORKS — who communicates with whom?
5. PORTS — who needs host access?
6. STORAGE — what must survive replacement?
7. DEPENDENCIES — startup/readiness relationships?

You independently translated requirements into services, builds/images, host publishing, two-network segmentation and named-volume persistence.

### Health Checks & depends_on

Example:

```yaml
healthcheck:
  test: ["CMD", "redis-cli", "ping"]
  interval: 5s
  timeout: 3s
  retries: 5
```

```yaml
depends_on:
  database:
    condition: service_healthy
```

`depends_on` is startup/runtime orchestration, not build-time behavior. It can coordinate initial readiness but does not guarantee that a dependency remains available later. Applications still need appropriate retries/timeouts/error handling.

### Restart Policies

Common policies:

```text
"no"
on-failure
always
unless-stopped
```

For our production-style long-running services we used:

```yaml
restart: unless-stopped
```

### PID 1 & Graceful Shutdown

Exec form:

```dockerfile
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

avoids an unnecessary shell and allows the intended application process to directly receive container signals.

Conceptually:

```text
docker stop
→ termination signal
→ PID 1/application
→ graceful shutdown opportunity
→ forced termination if necessary after grace period
```

### Image Versioning

Prefer traceable versions such as:

```text
inventory-api:1.4.2
inventory-api:a81c9f2
```

over relying on a generic/mutable `latest` tag. Commit-derived tags identify the source revision used for a build and make investigation/rollback easier.

### Production Security Basics

- Run application processes as non-root where practical.
- Do not bake secrets into Dockerfiles or copy `.env` into images.
- Runtime `${DB_PASSWORD}` is preferable to hard-coding credentials in an image/Compose file for local learning.
- Publish only services that require host access.
- Internal APIs/databases generally do not need host `ports:`.
- Persistent state should live outside disposable container writable layers.
- Persistence is not backup.
- Keep production images minimal, reproducible and understandable rather than chasing size alone.

### Independent Troubleshooting Incident

Symptom: Nginx returned HTTP 502.

Evidence:
- Host reached Nginx.
- Gunicorn listened on `0.0.0.0:8000`.
- Nginx proxied to `backend:5000`.
- A disposable container on the relevant Docker network successfully reached `backend:8000/health`.

Root cause:

```text
Nginx → backend:5000 ❌
Backend → listening :8000
```

Correct fix:

```nginx
proxy_pass http://backend:8000;
```

Strong troubleshooting pattern:

```text
Observe
→ Logs
→ Inspect runtime/config
→ Hypothesis
→ Targeted independent test
→ Prove root cause
→ Smallest correct fix
→ Verify
```

The disposable debug-container test independently established Docker DNS, network reachability, backend availability and the correct application port.

### Final Independent Compose Assessment

You independently produced a valid Compose deployment containing:
- frontend built from `./frontend`
- API built from `./api`
- `postgres:18`
- only frontend published as `8080:80`
- frontend/API shared network
- API/database shared network
- frontend isolated from database
- runtime DB variables
- `${DB_PASSWORD}` instead of hard-coded password
- PostgreSQL named volume at `/var/lib/postgresql`
- PostgreSQL health check
- API waits for healthy DB
- `restart: unless-stopped`
- no API/database host ports

Your file passed `docker compose config --quiet`.

Explicit `name:` values under Compose networks are valid but optional unless you specifically need stable/custom Docker network names. Compose otherwise project-scopes generated network names.

## Must Know

- Dockerfile dependency-layer ordering
- `.dockerignore` controls build context
- exec-form CMD argument separation
- `HOST:CONTAINER` port publishing
- service names as Docker DNS hostnames
- host publishing vs internal communication
- network segmentation
- named-volume persistence
- running vs healthy
- `depends_on` limitations
- restart policies
- PID 1/signal basics
- runtime secrets vs baked secrets
- non-root execution
- evidence-based troubleshooting
- DNS success does not prove application reachability
- HTTP 502 points toward an upstream failure but does not by itself identify the root cause

## Should Understand

- production server vs development server
- graceful shutdown
- traceable image tags
- application resilience after dependency outages
- minimal production images
- disposable debugging containers
- persistence vs backup

## Know It Exists

- dedicated application users
- production secret managers
- vulnerability scanning
- image signing/supply-chain controls
- resource limits
- logging/metrics/observability
- Kubernetes/orchestration

## Compose Syntax Reference

```yaml
services:
  frontend:
    image: nginx:alpine
    ports:
      - "8080:80"
    networks:
      - frontend-net
    restart: unless-stopped

  api:
    build: ./api
    environment:
      DB_HOST: db
      DB_PASSWORD: ${DB_PASSWORD}
    networks:
      - frontend-net
      - backend-net
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db-data:/var/lib/postgresql
    networks:
      - backend-net
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "user", "-d", "database"]
      interval: 5s
      timeout: 3s
      retries: 5
    restart: unless-stopped

networks:
  frontend-net:
  backend-net:

volumes:
  db-data:
```

Use this as a syntax reference, not a deployment to copy blindly.

## Troubleshooting Cheat Sheet

```bash
docker ps
docker ps -a
docker logs <container>
docker inspect <container>
docker port <container>

docker compose ps
docker compose logs <service>
docker compose config
docker compose config --quiet
docker compose exec <service> sh

docker network ls
docker network inspect <network>
docker volume ls
docker volume inspect <volume>
```

Disposable debugger:

```bash
docker run --rm -it --network <network> alpine:3.20 sh
apk add --no-cache curl
curl -v http://<service>:<port>/<endpoint>
```

## Docker Graduation

By Day 9 you demonstrated that you can inspect application requirements, independently write a Dockerfile, optimize dependency layers, use `.dockerignore`, run non-root, use a production server, publish ports correctly, independently design Compose architecture, segment networks, configure persistence/runtime variables/health checks/restart policies, inspect running containers, and troubleshoot container-to-container failures using evidence and disposable debugging containers.

**No Day 10 required. Docker core sprint complete.**

Further Docker depth should now come through real projects, CI/CD, cloud deployments and later Kubernetes rather than another fundamentals day.
