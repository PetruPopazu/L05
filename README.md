# DormLink

Web application for student dormitory services at **Politehnica University of Bucharest (UPB)** (Regie and Leu complexes):

- **Authentication** – register / login with JWT; roles `STUDENT`, `ADMIN`, `MAINTENANCE`
- **Study room reservations** – list rooms, see occupancy, book / cancel slots without double-booking
- **Maintenance tickets** – students report issues; staff follow a status workflow and comment

Stack: **React + Vite (TypeScript)**, **Node.js + Express (TypeScript)**, **PostgreSQL 16**, run with **Docker Compose**.

PlantUML sources of the diagrams: [`docs/diagrams/`](docs/diagrams/) (`architecture.puml`, `erd.puml`, `ticket-states.puml`).

## Architecture

![App Dashboard](./docs/pngs/DormLink_Architecture-vf.png)

The browser loads the SPA from `frontend`, then calls the `backend` API directly (URL baked in at build time via `VITE_API_URL`).
The backend validates input (zod), authenticates with a JWT (Bearer header or `dormlink_token` HttpOnly cookie; passwords hashed with argon2id),
authorises by role, and talks to PostgreSQL.

## Services

| Service | Technology | Port | Purpose |
|---|---|---|---|
| `db` (`dormlink-db`) | PostgreSQL 16 | 5432 | Users, rooms, reservations, tickets, comments. Schema from `db/init.sql` on first start (volume `dormlink_pgdata`) |
| `backend` (`dormlink-backend`) | Node 22, Express 4, TypeScript, pg, zod, argon2, jsonwebtoken | 4000 | REST API under `/api/v1`; seeds 3 demo users when the `users` table is empty; health check `GET /api/v1/health` |
| `frontend` (`dormlink-frontend`) | React 18, Vite 6, TypeScript (`vite preview`) | 5173 | Sign-in/register, study rooms & reservations, tickets |

There is no Redis or other service in the current code.

## Repository structure

```
DormLink/
├── backend/             Express API (src/, tests/, Dockerfile)
├── frontend/            React app (src/, tests/, Dockerfile)
├── db/init.sql          schema + 4 study rooms
├── docs/diagrams/       PlantUML diagrams
├── scripts/             PowerShell (.ps1) and bash (.sh) helper scripts
├── docker-compose.yaml
├── .env.example
└── package.json         root npm shortcuts (install:all, test, build, ...)
```

## Quick start

Prerequisites: **Docker Desktop** (Compose v2) and **Node.js 20+** (local dev and tests). Run everything from the repository root in PowerShell.
If scripts are blocked: `powershell -ExecutionPolicy Bypass -File scripts\<name>.ps1`.

### A. Docker Compose (recommended)

```powershell
Copy-Item .env.example .env        # optional, defaults already work
docker compose up --build -d       # or: powershell -File scripts\docker-up.ps1
docker compose ps                  # wait until the services are healthy
```

Open <http://localhost:5173> (app) and <http://localhost:4000/api/v1/health> (API).

```powershell
docker compose down                # stop, keep the database
docker compose down -v             # stop and delete the database (fresh schema + re-seed)
```

`db/init.sql` only runs on an empty database volume. If you change `VITE_API_URL`, rebuild: `docker compose up --build -d frontend`.

### B. Local development (hot reload)

PostgreSQL in Docker; backend and frontend run on your machine.

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup.ps1   # once: creates .env files, npm install
powershell -ExecutionPolicy Bypass -File scripts\dev.ps1     # db container + backend + frontend (new windows)
```

Manual equivalent:

```powershell
Copy-Item backend\.env.example backend\.env      # set a real JWT_SECRET (min. 16 chars)
Copy-Item frontend\.env.example frontend\.env
npm run install:all
docker compose up -d db
cd backend;  npm run dev      # API on :4000
cd frontend; npm run dev      # UI on :5173
```

Own PostgreSQL instead of Docker: load `db/init.sql` into it, set `DATABASE_URL` in `backend/.env`, run `scripts\dev.ps1 -SkipDb`.

### Helper scripts

Each script also exists as a bash `.sh` equivalent in `scripts/`.

| Script | What it does |
|---|---|
| `scripts\setup.ps1` | Checks Node/npm/Docker, creates `.env` files from the examples (never overwrites), runs `npm install` in `backend` and `frontend` |
| `scripts\docker-up.ps1` | `docker compose up --build -d`, waits for the health check, prints URLs and demo logins |
| `scripts\docker-down.ps1 [-Reset]` | Stops the stack; `-Reset` also deletes the database volume |
| `scripts\dev.ps1 [-SkipDb]` | Starts the db container (unless skipped), then backend (`tsx watch`) and frontend (Vite) |
| `scripts\test.ps1 [-Coverage]` | Runs backend + frontend unit tests |

There is no migration tool: the schema comes from `db/init.sql`, and the demo users are seeded by the backend at startup.

## Environment variables

**Root `.env`** (read by `docker compose`; every value has a default in `docker-compose.yaml`):

| Variable | Default | Description |
|---|---|---|
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | `dormlink` / `dormlink_secret_2026` / `dormlink` | Database credentials – change outside local use |
| `JWT_SECRET` | `dormlink_super_secret_jwt_key_2026_upb` | JWT signing secret – change outside local use |
| `CORS_ORIGIN` | `http://localhost:5173` | Origin allowed by the API |
| `VITE_API_URL` | `http://localhost:4000/api/v1` | API URL baked into the frontend at build time |

**`backend/.env`** (local dev; validated in `src/config/env.ts`):

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | – (required) | e.g. `postgresql://dormlink:dormlink_secret_2026@localhost:5432/dormlink` |
| `JWT_SECRET` | – (required) | at least 16 characters |
| `JWT_EXPIRES_IN` | `8h` | JWT lifetime |
| `PORT` | `4000` | HTTP port |
| `CORS_ORIGIN` | `http://localhost:5173` | Allowed browser origin |
| `NODE_ENV` | `development` | In `production` the cookie is `Secure` |

**`frontend/.env`**: `VITE_API_URL` (default `http://localhost:4000/api/v1`).

## Demo accounts

Created on the first backend start. Password for all: **`DormLink2026!`**

| Role | Email |
|---|---|
| STUDENT | `student@stud.upb.ro` |
| ADMIN | `admin@upb.ro` |
| MAINTENANCE | `mentenanta@upb.ro` |

## API reference

Base URL `http://localhost:4000/api/v1` · JSON · auth via `Authorization: Bearer <token>` (or the `dormlink_token` cookie).
Errors: `{ "error": "message" }`; validation errors (`400`) add `"details": { "<field>": [...] }`. Other codes: `401` no/invalid token, `403` wrong role, `404`, `409` conflict, `500`.

### Health

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/health` | none | Checks DB connectivity. `200 {status:"ok", service, timestamp}` or `503 {status:"degraded"}` |

### Auth service (`/auth`)

| Method | Path | Auth / role | Request body | Response |
|---|---|---|---|---|
| POST | `/auth/register` | public | `email` (valid, ≤255, lower-cased), `password` (8–128), `fullName` (2–120), `role` (`STUDENT`\|`ADMIN`\|`MAINTENANCE`, default `STUDENT`), `dormitoryComplex` (`REGIE`\|`LEU`), `dormitoryBuilding` (1–50), `roomNumber` (optional, ≤20) | `201 { token, user }` + sets `dormlink_token` cookie. `409` if the email exists |
| POST | `/auth/login` | public | `email`, `password` | `200 { token, user }` + cookie. `401 "Invalid email or password."` for unknown email *or* wrong password |
| POST | `/auth/logout` | public | – | `200 { message }`, clears the cookie |
| GET | `/auth/me` | any authenticated | – | `200 { user }` (the JWT payload) |

`user` = `{ id, email, fullName, role, dormitoryComplex, dormitoryBuilding }`.

### Study rooms service (`/rooms`) – US-01

| Method | Path | Auth / role | Description |
|---|---|---|---|
| GET | `/rooms` | `STUDENT`, `ADMIN` | Active study rooms ordered by complex, building, name → `{ rooms: [{ id, name, dormitory_complex, dormitory_building, floor, capacity, opening_time, closing_time }] }` |
| GET | `/rooms/:id/schedule` | `STUDENT`, `ADMIN` | Occupancy of one room: upcoming `CONFIRMED` reservations (`end_time >= now`), ordered by start → `{ schedule: [{ id, start_time, end_time, status, reserved_by }] }`. `400` bad id, `404` unknown room |

### Reservations service (`/reservations`)

| Method | Path | Auth / role | Request | Response / rules |
|---|---|---|---|---|
| POST | `/reservations` | `STUDENT` | `{ roomId, startTime, endTime }` (ISO-8601 with offset) | `201 { reservation }`. Rules: end > start; must start in the future; **max 4 h**; room must exist & be active; must be on **one day** and within the room's opening hours (Europe/Bucharest time); **no overlap** with another `CONFIRMED` reservation of the room (`409`). Runs in a transaction with a `FOR UPDATE` lock on the room row |
| GET | `/reservations/my` | `STUDENT` | – | `{ reservations }` of the current user (with room name/complex/building) |
| GET | `/reservations` | `ADMIN` | – | `{ reservations }` of all users, incl. student name, email, complex, building, room |
| DELETE | `/reservations/:id` | `STUDENT` | – | Cancels (status → `CANCELLED`) → `200 { reservation }`. `403` if not your own, `400` if already cancelled or already started, `404` unknown |

### Tickets service (`/tickets`)

| Method | Path | Auth / role | Request | Response / rules |
|---|---|---|---|---|
| POST | `/tickets` | any authenticated | `title` (4–150), `description` (10–2000), `category` (`PLUMBING`\|`ELECTRICAL`\|`FURNITURE`\|`INTERNET`\|`CLEANING`\|`OTHER`), `customCategory` (**required when** category is `OTHER`, ≤100; ignored otherwise), `location` (2–150), `priority` (`LOW`\|`MEDIUM`\|`HIGH`\|`URGENT`, default `MEDIUM`) | `201 { ticket }` (status `OPEN`) |
| GET | `/tickets` | any authenticated | – | `STUDENT`: only own tickets; `ADMIN`/`MAINTENANCE`: all tickets. Each ticket includes creator info and its `comments[]` |
| PATCH | `/tickets/:id/status` | `ADMIN`, `MAINTENANCE` | `{ status }` | `200 { ticket }`. Allowed transitions below; same status → no-op `200`; invalid → `400`; unknown id → `404` |
| POST | `/tickets/:id/comments` | `ADMIN`, `MAINTENANCE` | `{ body }` (1–1500) | `201 { comment: { id, ticket_id, body, created_at, author_name, author_role } }` |

**Ticket status workflow**

![App Dashboard](./docs/pngs/DormLink_Ticket_States.png)

## Data model

![App Dashboard](./docs/pngs/DormLink_ERD.png)

## Testing

```powershell
npm run install:all   # once
npm test              # backend + frontend (also: npm run test:backend / test:frontend / test:coverage)
```

[Vitest](https://vitest.dev) tests run without PostgreSQL or Docker (database and `fetch` are mocked). They cover password hashing, JWT and auth/role middleware,
register/login, rooms, reservation rules (overlap, hours, 4 h limit, cancel), the ticket status workflow, and the frontend auth flow.
The overlap and opening-hours checks run in SQL, so the tests simulate the database's answer instead of executing that SQL.

## Roadmap / known limitations

- Not implemented yet: Redis, PWA manifest / service worker, washing-machine status, presence tracking, announcements.
- The occupancy API (`GET /rooms/:id/schedule`) exists, but the UI does not show a calendar yet.
- `POST /auth/register` lets a caller choose any `role` – restrict it before real use.
- Change the default secrets and demo accounts, and serve over HTTPS and a real web server (not `vite preview`), before deploying.
