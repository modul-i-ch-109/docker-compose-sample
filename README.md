<p align="center">
  <img src="docs/img/banner.svg" alt="Docker Compose Sample: React frontend, Express backend and MongoDB" width="100%">
</p>

<p align="center">
  <img alt="Node.js 26.13.1" src="https://img.shields.io/badge/Node.js-26.13.1-5FA04E?logo=nodedotjs&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black">
  <img alt="Express 5" src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white">
  <img alt="MongoDB 8.3.17" src="https://img.shields.io/badge/MongoDB-8.3.17-47A248?logo=mongodb&logoColor=white">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-blue">
</p>

A small todo app in three parts: a **React** frontend, a **Node.js/Express**
backend and a **MongoDB** database. The frontend and the backend each come
with a `Dockerfile`.

> [!IMPORTANT]
> **Your task (assignment 4.3):** write the `docker-compose.yml` that builds
> and starts all three parts together. It is intentionally missing from this
> repository.

## Contents

- [Requirements](#requirements)
- [Repository structure](#repository-structure)
- [The building blocks](#the-building-blocks)
- [Hints](#hints)
- [Test your solution](#test-your-solution)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Requirements

- [Docker Desktop](https://docs.docker.com/desktop/) or Docker Engine with
  the [Compose plugin](https://docs.docker.com/compose/install/)
- Port `3000` free on your machine
- No local Node.js or MongoDB needed: everything runs in containers

## Repository structure

```text
.
├── backend/                ← Node.js/Express API
│   ├── Dockerfile
│   ├── server.js           ← starts the API on port 3000
│   ├── routes/index.js     ← endpoints below /api
│   └── config/config.json  ← address of the database
├── frontend/               ← React app (Vite dev server)
│   ├── Dockerfile
│   ├── vite.config.js      ← port and forwarding to the backend
│   └── src/
├── docs/img/               ← images of this README
└── README.md
```

## The building blocks

| Part | Based on | Port in the container | Important for your compose file |
| --- | --- | --- | --- |
| Database | image `mongo:8.3.17` from Docker Hub | `27017` | stores all data in `/data/db` |
| Backend | `backend/Dockerfile` | `3000` | expects the database at the host name **`mongo`** |
| Frontend | `frontend/Dockerfile` | `3000` | forwards `/api` to the host name **`backend`** |

Both Dockerfiles have a stage `development`: it installs the dependencies
with `npm ci`, copies the code and starts the dev server on port `3000`.
The containers run as the unprivileged user `node`, not as `root`.

When it works, <http://localhost:3000> shows the app:

<p align="center">
  <img src="docs/img/app-screenshot.png" alt="The todo app in the browser" width="720">
</p>

## Hints

<details>
<summary><strong>Host names are service names</strong></summary>

The backend connects to `mongodb://mongo:27017/TodoApp`
(`backend/config/config.json`). The frontend forwards every request to
`/api` to `http://backend:3000` (`proxy` in `frontend/vite.config.js`).

In a Docker network the built-in DNS resolves every **service name** to the
IP address of its container. Choose your service names so that these two
addresses work - or adapt the files.

</details>

<details>
<summary><strong>Only one port to the outside</strong></summary>

The browser only talks to the frontend (port `3000`). It never reaches the
backend or the database directly: the frontend forwards `/api` internally.
Publish only what the browser needs.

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
`docker-compose.yml`.

</details>

## Test your solution

1. Build the images and start everything:

   ```sh
   docker compose up -d --build
   docker compose ps
   ```

2. Open <http://localhost:3000> and add a todo.

3. **Persistence:** stop and start again - the todo must still be there.

   ```sh
   docker compose down
   docker compose up -d
   ```

4. **Network separation:** the backend finds the database, the frontend
   does not. Use your service names:

   ```sh
   docker compose exec backend getent hosts mongo    # prints an IP address
   docker compose exec frontend getent hosts mongo   # prints nothing
   ```

5. Clean up, including the data:

   ```sh
   docker compose down -v
   ```

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Page loads, but no todos appear | `docker compose logs backend` - the backend retries the database connection every 2 seconds until it succeeds |
| `mongo` container exits right after the start | `docker compose logs mongo` - use exactly `mongo:8.3.17`; older 8.3 releases do not start on Linux kernel 6.19 or newer |
| `port is already allocated` | another program uses port `3000`; stop it or change the host side of the port mapping |
| Changes to the code have no effect | rebuild the images: `docker compose up -d --build` |

## License

[MIT](LICENSE)
