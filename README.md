# BML Print Queue

A web app that replaces the 3D print queue system used by Boilermaker Labs (BML) at Purdue. Students submit print requests with an STL or 3MF file. Lab monitors log in to view the queue, start and finish jobs, track filament usage, and email students when a job's status changes.

> **New to programming?** Start with **[GETTING_STARTED.md](GETTING_STARTED.md)**. It explains step by step, with download links, how to install the tools (Node.js, Git, VS Code, Docker or MySQL), run the site on your own computer, test it, and make changes safely.

---

## Table of contents

- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Building and running locally](#building-and-running-locally)
  - [1. Clone and install](#1-clone-and-install)
  - [2. Set up a MySQL database](#2-set-up-a-mysql-database)
  - [3. Configure environment variables](#3-configure-environment-variables)
  - [4. Create the database schema](#4-create-the-database-schema)
  - [5. Run in development mode](#5-run-in-development-mode)
  - [6. Production build (without Docker)](#6-production-build-without-docker)
  - [7. Production build with Docker](#7-production-build-with-docker)
- [Environment variable reference](#environment-variable-reference)
- [Pages](#pages)
- [Data model](#data-model)
- [API reference](#api-reference)
- [Weekly reset](#weekly-reset)
- [Email notifications](#email-notifications)
- [Deployment](#deployment)
- [Useful commands](#useful-commands)
- [Troubleshooting](#troubleshooting)

---

## Architecture

| Layer     | Technology                                                   | Location         |
|-----------|--------------------------------------------------------------|------------------|
| Frontend  | Vanilla TypeScript, built with [Vite](https://vite.dev) (multi-page) | `src/frontend` |
| Backend   | Node.js, Express 4, TypeScript                               | `src/backend`    |
| Database  | MySQL, accessed through [Prisma](https://www.prisma.io) ORM  | `src/backend/prisma` |
| Auth      | Shared monitor password, which returns a JWT                 | `src/backend/controllers/auth.controller.ts` |
| Email     | Nodemailer over SMTP                                         | `src/backend/services/email.service.ts` |
| Scheduler | `node-cron` for the weekly reset                             | `src/backend/services/scheduler.service.ts` |
| Hosting   | Docker container on a Raspberry Pi, deployed by a self-hosted GitHub Actions runner | `Dockerfile`, `docker-compose.yml`, `.github/workflows/deploy.yml` |

**In development** the frontend (Vite dev server, port `5173`) and the backend (Express, port `3000`) run as two separate processes. The frontend calls the backend at the URL in `VITE_API_URL`.

**In production** the frontend is compiled to static files, and Express serves them from `frontend/dist` along with the `/api` routes, so everything runs on a single port (`3000`).

---

## Project structure

```
.
├── Dockerfile                  # Multi-stage build: frontend + backend -> one image
├── docker-compose.yml          # Production container definition
├── .github/workflows/deploy.yml# Auto-deploy to the Pi on push to main
├── start_server.sh             # Helper that starts both dev servers (on the Pi)
├── package.json                # Root "dev" script that runs both servers together
└── src/
    ├── uploads/                # Uploaded STL/3MF files in dev (git-ignored, created automatically)
    ├── backend/
    │   ├── index.ts            # Express entry point
    │   ├── controllers/        # Request handlers (jobs, users, uploads, auth, admin)
    │   ├── routes/             # Express routers mounted under /api
    │   ├── services/           # Business logic: print jobs, users, email, scheduler
    │   ├── schemas/validation.ts # Zod request validation
    │   ├── lib/prisma.ts       # Prisma client singleton
    │   ├── prisma/
    │   │   ├── schema.prisma   # Database schema
    │   │   └── migrations/     # SQL migrations
    │   └── .env                # Backend config (git-ignored, you create it)
    └── frontend/
        ├── index.html          # Monitor dashboard / print queue
        ├── request.html        # Print request submission form
        ├── users.html          # User and filament usage management
        ├── src/                # main.ts, request.ts, users.ts
        ├── public/             # Static assets (favicon)
        ├── vite.config.ts      # Declares the three HTML entry points
        └── .env                # Frontend config (git-ignored, you create it)
```

---

## Prerequisites

- **Node.js 20+** and **npm** (the Docker image uses `node:20-alpine`)
- **MySQL 8** (or a compatible MariaDB). You can run it locally, in Docker, or on a remote server.
- **Git**
- *(Optional)* **Docker** with Docker Compose, to build the production image
- *(Optional)* An **SMTP account** (for example, a Gmail app password) to test email notifications

---

## Building and running locally

### 1. Clone and install

```bash
git clone <repo-url> BML-Print-Queue-Site
cd BML-Print-Queue-Site

# Backend dependencies
cd src/backend
npm install

# Frontend dependencies
cd ../frontend
npm install

cd ../..
```

> The frontend and backend each have their own `package.json` and `node_modules`. The root `package.json` only holds the combined `dev` script.

### 2. Set up a MySQL database

If you already have MySQL installed, create an empty database:

```sql
CREATE DATABASE bml;
```

If you'd rather run MySQL in Docker:

```bash
docker run -d --name bml-mysql \
  -e MYSQL_ROOT_PASSWORD=devpassword \
  -e MYSQL_DATABASE=bml \
  -p 3306:3306 \
  mysql:8
```

### 3. Configure environment variables

Create **`src/backend/.env`**:

```dotenv
# Database
DATABASE_URL="mysql://root:devpassword@localhost:3306/bml"

# Server
PORT=3000
NODE_ENV=development
# Comma-separated list. Leave unset to allow all origins.
ALLOWED_ORIGINS=http://localhost:5173

# Monitor authentication
MONITOR_PASSWORD=changeme
JWT_SECRET=some-long-random-string
JWT_EXPIRATION=24h
# Optional: a bcrypt hash. If set, it is used instead of MONITOR_PASSWORD for login.
# MONITOR_PASSWORD_HASH=

# Email (optional for local dev; sending fails without it, but the app keeps working)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=you@example.com
SMTP_PASS=your-app-password

# Weekly reset schedule (cron day of week: 0 = Sunday, 1 = Monday, ...)
RESET_DAY=1
RESET_TIMEZONE=America/Indiana/Indianapolis
```

Create **`src/frontend/.env`**:

```dotenv
VITE_API_URL=http://localhost:3000
```

Both `.env` files are git-ignored. Never commit real secrets.

> **Note:** `VITE_API_URL` is baked into the frontend at build time. For a production build served by Express on the same origin, set it to the public URL (for example `https://bmlprintqueue.com`) or to an empty string so requests go to relative `/api/...` paths.

### 4. Create the database schema

From `src/backend`:

```bash
npx prisma migrate deploy   # apply the migrations in prisma/migrations
npx prisma generate         # generate the typed Prisma client
```

If you change `schema.prisma` later, create a new migration with:

```bash
npm run prisma:migrate      # = prisma migrate dev
```

To browse the data in a GUI, run `npm run prisma:studio`.

### 5. Run in development mode

**Option A: two terminals (recommended)**

```bash
# Terminal 1: backend with hot reload (tsx watch) on http://localhost:3000
cd src/backend
npm run dev

# Terminal 2: frontend Vite dev server on http://localhost:5173
cd src/frontend
npm run dev
```

**Option B: one command from the repo root**

```bash
npx concurrently "cd src/backend && npm run dev" "cd src/frontend && npm run dev"
```

(`npm run dev` at the root does the same thing, but `concurrently` isn't listed as a dependency, so install it first with `npm install -D concurrently` or use `npx` as shown above.)

Then open:

| URL                                  | Page                    |
|--------------------------------------|-------------------------|
| http://localhost:5173/               | Monitor queue dashboard |
| http://localhost:5173/request.html   | Submit a print request  |
| http://localhost:5173/users.html     | User management         |
| http://localhost:3000/health         | Backend health check    |

Log in on the dashboard with the `MONITOR_PASSWORD` you set.

In dev, uploaded files are saved to `src/uploads/`.

### 6. Production build (without Docker)

```bash
# Build the frontend -> src/frontend/dist
cd src/frontend
npm run build

# Build the backend -> src/backend/dist
cd ../backend
npx prisma generate
npm run build
```

Express serves the frontend from `../frontend/dist`, relative to the compiled `dist/index.js`. So `dist/` and the frontend build must sit side by side, as in the Docker image:

```
app/
├── dist/index.js        # compiled backend
└── frontend/dist/       # built frontend
```

The simplest way to get that layout is the Docker build below. To run without Docker, copy `src/frontend/dist` to `src/backend/frontend/dist`, then run:

```bash
cd src/backend
NODE_ENV=production npm start   # node dist/index.js on port 3000
```

### 7. Production build with Docker

The `Dockerfile` is a three-stage build:

1. **frontend-builder**: `npm ci`, then `vite build`
2. **backend-builder**: `npm ci`, then `prisma generate`, then `tsc`
3. **production**: production dependencies only, the compiled backend in `/app/dist`, the frontend in `/app/frontend/dist`, and the `CMD` `node dist/index.js`

Build and run it locally:

```bash
docker build -t bml-print-queue .

docker run --rm -p 3000:3000 \
  --env-file src/backend/.env \
  -e NODE_ENV=production \
  -e DATABASE_URL="mysql://root:devpassword@host.docker.internal:3306/bml" \
  -v "$(pwd)/src/uploads:/app/uploads" \
  bml-print-queue
```

Then open http://localhost:3000.

Notes:
- Inside the container, `localhost` refers to the container itself. To reach a MySQL server on your machine, use `host.docker.internal` (Docker Desktop) or the Docker bridge IP `172.17.0.1` (Linux).
- Uploads are stored in `/app/uploads` inside the container. Mount a volume there so they survive restarts.
- The image doesn't run migrations. Run `npx prisma migrate deploy` against the database before the first start.

`docker compose up --build -d` uses `docker-compose.yml`, which is set up for the production Pi: it mounts `/home/bml/uploads` and points at MySQL on the host. Adjust the volume path and `DATABASE_URL` before using it on another machine.

---

## Environment variable reference

### Backend (`src/backend/.env`)

| Variable                | Required | Default                          | Description |
|-------------------------|----------|----------------------------------|-------------|
| `DATABASE_URL`          | Yes      | none                             | MySQL connection string used by Prisma |
| `PORT`                  | No       | `3000`                           | HTTP port |
| `NODE_ENV`              | No       | `development`                    | `production` forces `https` in upload URLs and hides error details |
| `ALLOWED_ORIGINS`       | No       | `*`                              | Comma-separated CORS origins |
| `MONITOR_PASSWORD`      | Yes\*    | `bml2025` (insecure fallback)    | Monitor login password. Also the value of the `x-admin-secret` header for `/api/admin/reset`. |
| `MONITOR_PASSWORD_HASH` | No       | none                             | bcrypt hash. If set, monitor login checks against this instead of `MONITOR_PASSWORD`. |
| `JWT_SECRET`            | Yes\*    | insecure fallback                | Secret used to sign monitor JWTs |
| `JWT_EXPIRATION`        | No       | `24h`                            | JWT lifetime |
| `SMTP_HOST`             | No       | `smtp.gmail.com`                 | SMTP server |
| `SMTP_PORT`             | No       | `587`                            | SMTP port (STARTTLS) |
| `SMTP_USER`             | For email| placeholder                      | SMTP username, also used as the From address |
| `SMTP_PASS`             | For email| placeholder                      | SMTP password or app password |
| `RESET_DAY`             | No       | `1` (Monday)                     | Day of week for the weekly reset (cron, 0–6) |
| `RESET_TIMEZONE`        | No       | `America/Indiana/Indianapolis`   | Timezone for the reset schedule |

\* The app has fallback values, but you must always set these in production.

### Frontend (`src/frontend/.env`)

| Variable       | Description |
|----------------|-------------|
| `VITE_API_URL` | Base URL of the backend, with no trailing slash and without `/api`, e.g. `http://localhost:3000` |

---

## Pages

| Page | File | Who uses it | What it does |
|------|------|-------------|--------------|
| **Queue dashboard** | `index.html` / `src/main.ts` | Lab monitors | Password-gated view of all print jobs. Monitors can start a job (recording estimated filament usage), change its status, download the STL, and filter or sort the queue. |
| **Print request** | `request.html` / `src/request.ts` | Students | Form for name, email, Discord, part name, quantity, color, material, whether the student supplies their own material, special instructions, and an STL/3MF upload (50 MB max). |
| **User management** | `users.html` / `src/users.ts` | Lab monitors | Lists users, their jobs, and filament usage totals. |

---

## Data model

Defined in `src/backend/prisma/schema.prisma`.

**User** (`users` table): `id`, `name`, `email` (unique), `discord?`, `usage` (filament used this week), `createdAt`, `updatedAt`, and a relation to `printJobs`.

**PrintJob** (`print_jobs` table): `id`, `userId`, `partName`, `quantity`, `color`, `material`, `userSuppliedMaterial`, `specialInstructions?`, `stlUrl`, `pickupLocation?`, `status`, `estimatedUsage`, `createdAt`, `updatedAt`, `completedAt?`.

**JobStatus** enum: `PENDING`, `IN_PROGRESS`, `COMPLETED`, `ACTION_NEEDED`, `CANCELLED`, `FAILED`, `WAITING`.

Deleting a user also deletes all of their jobs.

---

## API reference

All routes are prefixed with `/api`. Responses are JSON shaped like `{ success: boolean, ... }`.

### Health
| Method | Path      | Description |
|--------|-----------|-------------|
| GET    | `/health` | Returns `{ status, timestamp, uptime }`. Not under `/api`. |

### Auth: `/api/auth`
| Method | Path       | Description |
|--------|------------|-------------|
| POST   | `/monitor` | Body `{ password }`. Returns `{ token }` (JWT) on success. |
| GET    | `/verify`  | Header `Authorization: Bearer <token>`. Checks whether a token is valid. |

### Print jobs: `/api/jobs`
| Method | Path           | Description |
|--------|----------------|-------------|
| GET    | `/stats`       | Job statistics |
| POST   | `/`            | Create a print job (creates the user by email if needed) |
| GET    | `/`            | List all jobs |
| GET    | `/:id`         | Get one job |
| PATCH  | `/:id`         | Update job fields |
| PATCH  | `/:id/status`  | Body `{ status }`. Change status; may send an email to the student. |
| POST   | `/:id/start`   | Body `{ usage }`. Mark a job in progress and add filament usage to the user. |
| DELETE | `/:id`         | Delete one job |
| DELETE | `/`            | Delete **all** jobs |

### Users: `/api/users`
| Method | Path             | Description |
|--------|------------------|-------------|
| GET    | `/`              | List users |
| GET    | `/:id`           | Get one user |
| GET    | `/:id/stats`     | User statistics |
| PATCH  | `/:id/usage`     | Set a user's usage |
| POST   | `/:id/usage/add` | Add to a user's usage |
| GET    | `/:userId/jobs`  | All jobs for a user |

### Uploads: `/api/uploads`
| Method | Path         | Description |
|--------|--------------|-------------|
| POST   | `/`          | `multipart/form-data` with a `file` field (`.stl` or `.3mf`, 50 MB max). Returns `{ url, filename, originalName, size }`. |
| GET    | `/:filename` | Download an uploaded file |

### Admin: `/api/admin`
| Method | Path                | Description |
|--------|---------------------|-------------|
| POST   | `/reset`            | Run the weekly reset now. Requires the header `x-admin-secret: <MONITOR_PASSWORD>`. |
| GET    | `/scheduler/status` | Scheduler status |

> **Security note:** Only `/api/admin/reset` is checked on the server. The other job and user endpoints don't currently verify the monitor JWT; the frontend sends it, but the backend ignores it. Keep this in mind before exposing the API publicly.

---

## Weekly reset

`scheduler.service.ts` runs at **12:00 AM** on `RESET_DAY` in `RESET_TIMEZONE`. You can also trigger it with `POST /api/admin/reset`. Each run does the following, in order:

1. Finds users with active jobs (`WAITING`, `PENDING`, `IN_PROGRESS`, `ACTION_NEEDED`).
2. Moves all `WAITING` jobs back to `PENDING`.
3. Sets filament `usage` back to 0 for those users.
4. Deletes users who have no active jobs.
5. Deletes `COMPLETED` and `CANCELLED` jobs.
6. Deletes uploaded files that no active job still uses.

---

## Email notifications

`email.service.ts` emails the student when a monitor moves a job to:

- **COMPLETED**: "Your 3D Print Job is Complete"
- **CANCELLED**: "Your 3D Print Job was Cancelled"
- **WAITING**: "Print Job On Hold"

If SMTP isn't configured, the send fails and the error is logged, but the status change still succeeds.

---

## Deployment

Production runs in Docker on a Raspberry Pi.

1. Pushing to `main` triggers `.github/workflows/deploy.yml` on a **self-hosted runner** on the Pi.
2. The runner runs `git pull origin main` in `~/BML-Print-Queue-Site`.
3. It then runs `docker compose up --build -d`, which rebuilds the image and restarts the `bml-print-queue` container on port 3000.

Requirements on the Pi:
- Docker and the Compose plugin (`get-docker.sh` is Docker's convenience install script).
- MySQL running on the host, reachable from the container at `172.17.0.1:3306`.
- `src/backend/.env` with the production secrets (it isn't in git).
- `/home/bml/uploads`, which is mounted into the container for uploaded files.

Run database migrations by hand after schema changes (`npx prisma migrate deploy` with the production `DATABASE_URL`). The deploy workflow doesn't run them.

---

## Useful commands

Backend (`src/backend`):

| Command                    | Description |
|----------------------------|-------------|
| `npm run dev`              | Start the API with hot reload (`tsx watch`) |
| `npm run build`            | Compile TypeScript to `dist/` |
| `npm start`                | Run the compiled server |
| `npm run prisma:generate`  | Regenerate the Prisma client |
| `npm run prisma:migrate`   | Create and apply a dev migration |
| `npm run prisma:push`      | Push the schema to the DB without a migration (prototyping only) |
| `npm run prisma:studio`    | Open Prisma Studio |

Frontend (`src/frontend`):

| Command           | Description |
|-------------------|-------------|
| `npm run dev`     | Start the Vite dev server (port 5173) |
| `npm run build`   | Build static files to `dist/` |
| `npm run preview` | Preview the production build |

---

## Troubleshooting

- **`@prisma/client did not initialize yet`**: run `npx prisma generate` in `src/backend`.
- **`Can't reach database server`**: check `DATABASE_URL` and that MySQL is running. From inside Docker, use `host.docker.internal` or `172.17.0.1` instead of `localhost`.
- **Frontend requests go to `undefined/api/...`**: `VITE_API_URL` isn't set. Create `src/frontend/.env` and restart Vite.
- **CORS errors in the browser**: add the frontend origin (e.g. `http://localhost:5173`) to `ALLOWED_ORIGINS`, or leave it unset.
- **Blank page at `http://localhost:3000` in dev**: expected. In dev, use the Vite server on port 5173. Port 3000 serves the UI only after a production build.
- **Upload rejected**: only `.stl` and `.3mf` files up to 50 MB are accepted.
- **Emails not sending**: check the `SMTP_*` variables. Gmail requires an [app password](https://support.google.com/accounts/answer/185833).
- **`npm run migrate` / `npm run db:setup` fail**: they call a `migrate.js` file that isn't in the repo. Use `npx prisma migrate deploy` instead.
