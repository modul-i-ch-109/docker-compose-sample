<p align="center">
  <img src=".github/assets/banner.svg" alt="docker-compose-sample - student template for ICT module 109: React, Express and MongoDB with Docker Compose" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/node-26.13.1-5fa04e" alt="Node.js 26.13.1">
  <img src="https://img.shields.io/badge/react-19-61dafb" alt="React 19">
  <img src="https://img.shields.io/badge/express-5-1a1a1a" alt="Express 5">
  <img src="https://img.shields.io/badge/mongodb-8.3.17-47a248" alt="MongoDB 8.3.17">
</p>

# docker-compose-sample

Student template for ICT module 109: a small todo app with a React
frontend, a Node.js/Express backend and a MongoDB database. Frontend and
backend come with a Dockerfile in `dockerfiles/`; the
`docker-compose/docker-compose.yml` that runs all three together is the
assignment.

> [!IMPORTANT]
> **Assignment 4.3:** write `docker-compose/docker-compose.yml` for this
> repository.
> It is intentionally missing - see [Quick start](#quick-start) and
> [Hints](#hints).

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Hints](#hints)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [Security](#security)
- [Design notes](#design-notes)
- [Limitations](#limitations)
- [Development](#development)
- [License](#license)

## Features

- **Two images to build** - `dockerfiles/Dockerfile.backend` and
  `dockerfiles/Dockerfile.frontend`, each with a stage `development`.
- **One image to pull** - MongoDB `mongo:8.3.17` from Docker Hub.
- **Real service-to-service traffic** - the frontend forwards `/api` to
  the backend, the backend stores todos in MongoDB; both use host names,
  not IP addresses.
- **Ready to verify** - a test checklist for the page, the API,
  persistence and network separation.
- **Current stack** - React 19 with Vite, Express 5, Mongoose 9,
  Node.js 26 pinned by digest; containers run as the unprivileged user
  `node`.

## How it works

```mermaid
flowchart LR
  B[Browser] -->|http://localhost:3000| F[frontend<br/>React, Vite dev server]
  F -->|/api| A[backend<br/>Express API]
  A -->|mongodb://mongo:27017| M[(mongo<br/>MongoDB)]
```

1. The browser loads the React app from the frontend on port `3000`.
2. The app calls `/api/...`; the Vite dev server in the frontend container
   forwards these requests to `http://backend:3000`.
3. The backend reads and writes todos in `mongodb://mongo:27017/TodoApp`.
4. MongoDB keeps its data in `/data/db` inside its container.

Your `docker-compose.yml` decides which of these connections exist, what is
reachable from the host and where the data survives.

## Requirements

| Component | Requirement |
|---|---|
| Docker | [Docker Desktop](https://docs.docker.com/desktop/) or Docker Engine with the [Compose plugin](https://docs.docker.com/compose/install/) |
| Port | `3000` free on your machine |
| Browser | any current browser |

Node.js and MongoDB do not need to be installed: everything runs in
containers.

## Quick start

1. Fork or clone this repository.
2. Create the folder `docker-compose/` and in it `docker-compose.yml` with
   three services: the database, the backend and the frontend (see
   [Hints](#hints)).
3. Build and start - all `docker compose` commands run in `docker-compose/`:

   ```sh
   cd docker-compose
   docker compose up -d --build
   ```

4. Open <http://localhost:3000> and add a todo:

   <p align="center">
     <img src="docs/img/app-screenshot.png" alt="The todo app in the browser" width="720">
   </p>

5. Check your solution with the [test checklist](#usage).

## Hints

| Part | Based on | Port in the container | Important for your compose file |
|---|---|---|---|
| Database | image `mongo:8.3.17` | `27017` | stores all data in `/data/db` |
| Backend | `dockerfiles/Dockerfile.backend` | `3000` | expects the database at the host name **`mongo`** |
| Frontend | `dockerfiles/Dockerfile.frontend` | `3000` | forwards `/api` to the host name **`backend`** |

<details>
<summary><strong>Build context and Dockerfile</strong></summary>

The Dockerfiles copy the code from `app/backend/` and `app/frontend/`. The
build context must therefore be the **repository root**, and the
Dockerfile is not in the context root but in `dockerfiles/`. Seen from
`docker-compose/docker-compose.yml`, the repository root is `..`.

</details>

<details>
<summary><strong>Host names are service names</strong></summary>

The backend connects to `mongodb://mongo:27017/TodoApp`
(`app/backend/config/config.json`). The frontend does not proxy: the
browser calls the backend directly at `VITE_API_URL` (default
`http://localhost:3001`, see `app/frontend/src/App.jsx`).

In a Docker network the built-in DNS resolves every **service name** to the
IP address of its container. Choose your service names so that these two
addresses work - or adapt the files.

</details>

<details>
<summary><strong>Publish only what the browser needs</strong></summary>

The browser loads the app from the frontend (port `3000`) and calls the API
on the backend directly (port `3001`). The database is never reachable from
outside. Publish only what the browser needs.

</details>

<details>
<summary><strong>Dedicated networks</strong></summary>

Without networks of your own, all services end up in the same `default`
network and see each other. With two networks (e.g. `frontend-net` and
`backend-net`) the frontend only reaches the backend, and the database is
visible to the backend only.

</details>

<details>
<summary><strong>Persistence</strong></summary>

A container loses everything stored inside it when it is removed. A
**named volume** on `/data/db` keeps the data of the database outside the
container, so it survives `docker compose down`.

</details>

<details>
<summary><strong><code>docker compose</code> or <code>docker-compose</code>?</strong></summary>

`docker compose` (with a space) is Docker's current Compose plugin. The old
`docker-compose` (with a hyphen) is no longer developed. Both read the same
`docker-compose.yml` in the current directory, or the file given with
`-f` (from the repository root:
`docker compose -f docker-compose/docker-compose.yml up -d`).

</details>

## Usage

Test checklist for your `docker-compose.yml` (run in `docker-compose/`):

| Check | Command | Expected |
|---|---|---|
| All services run | `docker compose ps` | three services, state *running* |
| App works | open <http://localhost:3000>, add a todo | the todo appears in the list |
| Persistence | `docker compose down`, then `docker compose up -d` | the todo is still there |
| Backend reaches the database | `docker compose exec backend getent hosts mongo` | an IP address |
| Frontend is separated from the database | `docker compose exec frontend getent hosts mongo` | no output |
| Clean up | `docker compose down -v` | containers, networks and the volume are gone |

`backend`, `frontend` and `mongo` stand for your service names.

## Troubleshooting

| Symptom | Check |
|---|---|
| Page loads, but no todos appear | `docker compose logs backend` - the backend retries the database connection every 2 seconds until it succeeds |
| `mongo` exits right after the start | `docker compose logs mongo` - use exactly `mongo:8.3.17` (see [Design notes](#design-notes)) |
| `port is already allocated` | another program uses port `3000`; stop it or change the host side of the port mapping |
| Code changes have no effect | rebuild the images: `docker compose up -d --build` |

## Security

- Both containers run as the unprivileged user `node`, not as `root`.
- Base images are pinned by version and digest (`node:26.13.1-slim@sha256:...`);
  dependencies are locked in `package-lock.json` and installed with
  `npm ci`.
- Only the frontend needs a published port; the API and the database stay
  inside Docker networks.
- The app has no authentication and runs development servers - for local
  learning only, not for the internet.

## Design notes

- **Development stage only.** Both Dockerfiles build a `development` stage
  that runs the dev servers (Vite, nodemon); the exercise is about
  orchestration, not about production builds.
- **Host names in config files.** The database address
  (`app/backend/config/config.json`) and the API target
  (`app/frontend/vite.config.js`) use host names, so the compose file
  decides the wiring.
- **Folder layout.** Code in `app/`, Dockerfiles in `dockerfiles/`, the
  compose file in `docker-compose/` - the same layout as the other
  container exercises of the module.
- **MongoDB 8.3.17.** Earlier 8.3 releases refuse to start on Linux kernel
  6.19 or newer ("known incompatibility", SERVER-121912); 8.3.17 starts on
  older and newer kernels.

## Limitations

- No production build (static frontend behind a web server) and no
  authentication.
- Todos can be added and listed, not edited or deleted.

## Development

Run the checks locally (Node.js 26):

```sh
(cd app/backend && npm ci && npm run lint)
(cd app/frontend && npm ci && npm test && npm run build)
docker build -f dockerfiles/Dockerfile.backend -t backend .
docker build -f dockerfiles/Dockerfile.frontend -t frontend .
```

| Path | Content |
|---|---|
| `app/backend/` | Express API: `server.js`, routes in `routes/`, Mongoose model in `models/`, settings in `config/` |
| `app/frontend/` | React app: `src/`, Vite config `vite.config.js`, tests `src/*.test.jsx` |
| `dockerfiles/` | `Dockerfile.backend`, `Dockerfile.frontend` (build context: repository root) |
| `docker-compose/` | your `docker-compose.yml` |
| `.dockerignore` | keeps `node_modules`, builds and logs out of the build context |
| `docs/img/` | images of this README |
| `.github/assets/` | banner |

## License

[MIT](LICENSE). The app is based on the
[`react-express-mongodb`](https://github.com/docker/awesome-compose/tree/master/react-express-mongodb)
sample of [docker/awesome-compose](https://github.com/docker/awesome-compose)
(CC0 1.0).
