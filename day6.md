# Docker Day 6 --- Real Application Dockerization

## Outcome

Day 6 moved from isolated Docker concepts to containerizing an
unfamiliar real application.

**Core workflow:** Inspect → Understand → Design Image → Design Runtime
→ Build → Run → Test → Debug.

The DevOps skill is not already knowing every framework. It is learning
how to inspect a repository and determine its deployment contract.

## 1. Application Discovery

Before writing a Dockerfile, investigate:

-   Language/runtime required
-   Dependency manifests and installation method
-   Build step, if any
-   Start command
-   Listening port and bind address
-   Runtime environment variables/configuration
-   External services
-   Persistent state requirements

For the Day 6 backend:

-   Runtime: Node.js
-   Dependency manifest: `package.json`
-   Lockfile: `package-lock.json`
-   Install: `npm ci`
-   Start: `npm start`
-   `npm start` resolves through `package.json` to `node src/server.js`
-   Default port: 3000
-   Bind address: `0.0.0.0`
-   Runtime configuration: `PORT`, `APP_ENV`

`package.json` declares scripts and dependency requirements.
`package-lock.json` records the resolved dependency tree/versions.
`node_modules/` contains installed dependencies.

## 2. Backend Image

Final Dockerfile:

``` dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY src/ ./src/

USER node

CMD ["npm", "start"]
```

The ordering is intentional:

``` text
COPY dependency manifests
        ↓
RUN npm ci
        ↓
COPY application source
```

If only `src/server.js` changes, the dependency manifests remain
unchanged, so Docker can normally reuse the cached `npm ci` layer.

### Filesystem-layout lesson

`COPY src/ .` would put `server.js` at `/app/server.js`, but this
application expects `/app/src/server.js`.

Correct:

``` dockerfile
COPY src/ ./src/
```

A Dockerfile can be syntactically valid while creating a filesystem
incompatible with the application.

## 3. `.dockerignore`

Example:

``` text
node_modules
npm-debug.log
.git
.env
```

It keeps unnecessary files out of the build context, reduces context
size, avoids copying host `node_modules`, and reduces accidental
inclusion of files such as `.env`.

`.dockerignore` is not secret management.

Do not mechanically ignore every generated file. Ignore files that
should not enter the build context. A host-generated frontend `dist/`
can be ignored when Docker performs the authoritative build itself.

## 4. Binding and Publishing

`0.0.0.0` means the application listens on all IPv4 interfaces inside
the container. Binding only to `127.0.0.1` restricts it to loopback and
can prevent traffic arriving through the container network from reaching
it.

``` bash
docker run -p 8080:3000 ...
```

means:

``` text
Host :8080 → Container :3000
```

`EXPOSE 3000` is image metadata/documentation. It is not required for
`-p 8080:3000` to work.

## 5. Runtime Configuration

`PORT` and `APP_ENV` are runtime configuration.

Principle: **build the artifact once; configure it at deployment/runtime
where appropriate.**

Changing ordinary runtime configuration should not require rebuilding an
otherwise identical image.

## 6. Multi-Stage Builds

The frontend used Vite to produce a production artifact:

``` text
source → npm run build → dist/
```

Build environment:

``` text
Node + npm + dependencies + source + build tooling
```

Runtime environment:

``` text
Nginx + dist/
```

Multi-stage Dockerfile:

``` dockerfile
FROM node:22-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

The build-stage layers are not automatically part of the final runnable
image. Docker/BuildKit may retain build cache locally, but the final
runtime image uses the final stage plus artifacts copied into it.

### Backend correction

The simple backend **does require `node_modules` at runtime** because
Express and its other runtime dependencies live there.

It did not particularly need a multi-stage build because there was no
separate compilation/static build artifact that allowed us to discard
Node and its runtime dependencies. More complex backends can still
benefit from multi-stage builds.

## 7. Browser DNS and Reverse Proxy

Docker service names such as `backend` are resolvable by containers
sharing the relevant Docker network.

Browser JavaScript runs in the user's browser, not inside the frontend
container, so the browser cannot rely on Docker's internal DNS.

Architecture:

``` text
Browser
   │ localhost:8080/api
   ▼
Frontend / Nginx :80
   │ reverse proxy → backend:3000
   ▼
Backend / Express :3000
```

Nginx is inside Docker and shares a network with the backend, so it can
resolve `backend`.

Only the frontend needs a host-published port.

## 8. Compose Architecture

``` yaml
services:

  frontend:
    build: ./frontend
    ports:
      - "8080:80"
    networks:
      - app_net

  backend:
    build: ./backend
    networks:
      - app_net
    environment:
      APP_ENV: production

networks:
  app_net:
```

Key points:

-   Separate images for frontend and backend
-   Frontend published to host
-   Backend remains internal
-   Both services share `app_net`
-   Backend runtime configuration supplied through Compose
-   Service name `backend` provides the internal target name

## 9. Request Journey

For `http://localhost:8080/api`:

``` text
Client
  ↓
Host :8080
  ↓
Docker port publishing
  ↓
Frontend container / Nginx :80
  ↓
Nginx matches /api
  ↓
proxy_pass → backend:3000
  ↓
Docker service discovery
  ↓
Backend container :3000
  ↓
Express
  ↓
JSON response
  ↓
Nginx
  ↓
Client
```

The backend does not need a host-published port.

## 10. Troubleshooting Exercise

Broken architecture:

``` text
frontend → app_net
backend  → backend_net
```

Symptom:

``` text
curl localhost:8080/api
→ 502 Bad Gateway
```

The 502 showed that the request reached Nginx but Nginx could not
successfully reach its upstream.

Investigation:

1.  Observe the failure.
2.  Check Compose logs.
3.  Identify Nginx/upstream errors.
4.  Inspect Docker networks.
5.  Find frontend alone on `app_net`.
6.  Find backend alone on `backend_net`.
7.  Identify missing shared network as root cause.
8.  Attach both services to a shared network.
9.  Re-test.

Principle: **use evidence to narrow the failing subsystem instead of
randomly changing configuration.**

## 11. Generic Containerization Workflow

When handed an unfamiliar repository:

### Inspect

Determine the actual architecture first. Do not assume it has a
frontend/backend or uses Node conventions.

Find: - runtime - dependencies and lockfiles - install command - build
command - start command - required source/artifacts - ports/bind
address - runtime configuration - external services - persistent data

### Design images

For each independently deployable service: - choose base/runtime image -
set working directory - copy dependency manifests strategically -
install dependencies - copy required source/artifacts - build if
required - use a minimal runtime stage where useful - use non-root where
appropriate - define startup command

### Design runtime

Decide: - services - networks - host-published ports -
environment/configuration - volumes - health checks -
dependency/readiness behavior - secrets

Then:

**Build → Run → Test → Observe → Debug → Fix → Verify**

## Must Know

-   Inspect before writing Docker configuration.
-   Runtime requirements and build requirements can differ.
-   Copy dependency manifests before frequently changing source when
    possible for cache reuse.
-   Preserve the filesystem structure expected by the application.
-   `.dockerignore` controls build-context inclusion.
-   Runtime configuration generally should not require rebuilding the
    same artifact.
-   Multi-stage builds separate build tooling from final runtime
    requirements.
-   Containers need shared network connectivity for direct internal
    communication.
-   Compose/user-defined networks provide service-name discovery.
-   Internal communication does not require host port publishing.
-   Browser-side code cannot directly rely on Docker internal DNS.
-   Reverse proxies can route public/browser traffic to internal
    services.
-   Troubleshoot from evidence.

## Should Understand

-   `package.json` vs `package-lock.json`
-   `npm ci`
-   build artifact vs source
-   build stage vs runtime stage
-   Docker cache invalidation
-   `0.0.0.0` vs `127.0.0.1`
-   why a 502 helps localize a reverse-proxy failure

## Know It Exists

-   BuildKit build cache
-   advanced multi-stage backend builds
-   advanced Nginx/reverse-proxy configuration
-   production image hardening and optimization

## Command Cheat Sheet

``` bash
docker build -t day6-api:v3 .

docker run --rm -d \
  --name day6-api \
  -p 8080:3000 \
  -e APP_ENV=production \
  day6-api:v3

docker history day6-api:v3
docker images

docker compose config
docker compose up -d --build
docker compose ps
docker compose logs
docker compose logs frontend
docker compose logs backend

docker network ls
docker network inspect <network>
docker inspect <container>

curl http://localhost:8080/api
```

## Day 6 Result

**PASS**

Demonstrated: - application discovery - independent backend Dockerfile
design - dependency-layer/cache reasoning - correct filesystem layout -
multi-stage build understanding - Compose architecture design - internal
networking/service discovery - reverse-proxy request flow -
evidence-based troubleshooting

Primary area to improve: repeated practice translating unfamiliar
repositories into Docker requirements.
