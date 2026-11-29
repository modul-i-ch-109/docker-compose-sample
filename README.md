# Docker Compose Sample

### React frontend + Node.js/Express backend + MongoDB

A small todo app in three parts. The frontend and the backend each come
with a `Dockerfile`. **What is missing is the `docker-compose.yml`** that
starts everything together - you write it yourself (assignment 4.3).

![Todo app in the browser](./output.png)

---

## What is in the repository

```
.
├── backend/               ← Node.js/Express API
│   ├── Dockerfile
│   ├── server.js          ← starts the API on port 3000
│   ├── routes/index.js    ← endpoints below /api
│   └── config/config.json ← address of the database
├── frontend/              ← React app (Vite dev server)
│   ├── Dockerfile
│   ├── vite.config.js     ← port and forwarding to the backend
│   └── src/
└── README.md
```

| Part | Based on | Port in the container | Important for your compose file |
| --- | --- | --- | --- |
| Database | image `mongo:8.3.17` from Docker Hub | 27017 | stores all data in `/data/db` |
| Backend | `backend/Dockerfile` | 3000 | expects the database at the host name **`mongo`** |
| Frontend | `frontend/Dockerfile` | 3000 | forwards `/api` to the host name **`backend`** |

---

## Hints

### Host names are service names

The backend connects to `mongodb://mongo:27017/TodoApp`
(`backend/config/config.json`). The frontend forwards every request to
`/api` to `http://backend:3000` (`proxy` in `frontend/vite.config.js`).

In a Docker network the built-in DNS resolves every **service name** to the
IP address of its container. So choose your service names such that these
two addresses work - or adapt the files.

### The Dockerfiles

Both Dockerfiles have a stage `development`. It installs the dependencies
with `npm ci`, copies the code and starts the dev server on port 3000. The
containers run as user `node`, not as `root`.

The browser only talks to the frontend (port 3000). It cannot reach the
backend or the database directly: the frontend forwards `/api` internally.

### Networks

Without networks of your own, all services end up in the same `default`
network and see each other. With two networks (e.g. `frontend-net` and
`backend-net`) the frontend only reaches the backend, and the database is
visible to the backend only.

### Persistence

A container loses everything stored inside it when it is removed. A
**named volume** on `/data/db` keeps the data of the database outside the
container, so it survives `docker compose down`.

### `docker compose` or `docker-compose`?

`docker compose` (with a space) is Docker's current Compose plugin. The old
`docker-compose` (with a hyphen) is no longer developed. Both read the same
`docker-compose.yml`.

---

## Testing

1. Build the images and start:

   ```powershell
   docker compose up -d --build
   docker compose ps
   ```

2. Open <http://localhost:3000> and add a todo.
   If something fails, check the log, e.g. `docker compose logs -f backend`.
   The backend retries the database connection every 2 seconds until it
   succeeds.

3. Check persistence: stop, start again - the todo must still be there.

   ```powershell
   docker compose down
   docker compose up -d
   ```

4. Check the network separation: the backend finds the database, the
   frontend does not.

   ```powershell
   docker compose exec backend getent hosts mongo
   docker compose exec frontend getent hosts mongo
   ```

   The first command prints an IP address, the second prints nothing.
   `backend`, `frontend` and `mongo` are your service names here.

5. Remove everything including the data:

   ```powershell
   docker compose down -v
   ```

---

## Maintenance

- Versions are fixed: Node.js `26.13.1` in the Dockerfiles (with digest),
  npm packages through `package-lock.json`.
- The CI (`.github/workflows/ci.yml`) checks every push to `main` and every
  pull request: backend formatting, frontend tests and build, `npm audit`
  and the build of both images.
