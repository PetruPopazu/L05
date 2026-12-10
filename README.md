# DormLink

DormLink is a web application for student dormitory services at **Politehnica University of Bucharest (UPB)**
(Regie and Leu complexes). It currently provides:

- **Authentication** – register / login with JWT, three roles: `STUDENT`, `ADMIN`, `MAINTENANCE`
- **Study room reservations** – list rooms, see occupancy (schedule), book / cancel slots with no double-booking
- **Maintenance tickets** – students report issues, staff follow a status workflow and comment

> **Implementation status.** The code in this repository is a **React + Node.js/Express + PostgreSQL** application
> run with **Docker Compose**. Redis, PWA features (service worker / manifest), washing-machine status,
> presence tracking and announcements are **not implemented yet** (see [Roadmap](#roadmap--known-limitations)).

---

## Table of contents

1. [Architecture](#architecture)
2. [Services](#services)
3. [Repository structure](#repository-structure)
4. [Quick start](#quick-start)
   - [A. Docker Compose (recommended)](#a-docker-compose-recommended)
   - [B. Local development (hot reload)](#b-local-development-hot-reload)
5. [Scripts reference](#scripts-reference)
6. [Environment variables](#environment-variables)
7. [Demo accounts](#demo-accounts)
8. [API reference](#api-reference)
9. [Data model](#data-model)
10. [Testing](#testing)
11. [Roadmap / known limitations](#roadmap--known-limitations)
12. [Troubleshooting](#troubleshooting)

---

## Architecture

```mermaid
flowchart LR
    U["User's browser<br/>(Student / Admin / Maintenance)"]

    subgraph DC["Docker Compose network"]
        FE["frontend<br/>React 18 + Vite + TypeScript<br/>served by 'vite preview' :5173"]
        BE["backend<br/>Node.js 22 + Express 4 + TypeScript<br/>REST API :4000 /api/v1"]
        DB[("db<br/>PostgreSQL 16<br/>:5432")]
    end

    U -- "HTTP :5173 (static SPA)" --> FE
    U -- "REST/JSON + JWT (Bearer or HttpOnly cookie)" --> BE
    BE -- "SQL via pg pool" --> DB
    DBINIT["db/init.sql<br/>schema + 4 study rooms"] -. "mounted into /docker-entrypoint-initdb.d<br/>(first start only)" .-> DB
```

The browser loads the single-page app from the **frontend** container, then calls the **backend** REST API directly
(the API URL is baked into the frontend at build time through `VITE_API_URL`). The backend validates every request
(zod), authenticates with JWT, authorises by role, and talks to **PostgreSQL**. On first start it seeds three demo users.

<details>
<summary>ASCII version of the diagram</summary>

```
  +--------------------+          +--------------------------------------------------------+
  |  Browser (SPA)     |          |                 Docker Compose network                 |
  |  Student / Admin / | :5173    |  +-----------------+        +-----------------------+  |
  |  Maintenance       |--------->|  | frontend        |        | backend               |  |
  |                    |          |  | React + Vite    |        | Express REST API      |  |
  |                    | :4000    |  | (vite preview)  |        | JWT + RBAC + zod      |  |
  |                    |-------------------------------------->|  /api/v1/*            |  |
  +--------------------+          |  +-----------------+        +-----------+-----------+  |
                                  |                                         | SQL (pg)     |
                                  |                              +----------v-----------+  |
                                  |   db/init.sql (first start)  | db                   |  |
                                  |   ------------------------>  | PostgreSQL 16 :5432  |  |
                                  |                              +----------------------+  |
                                  +--------------------------------------------------------+
```
</details>

### Authentication & authorisation flow

1. `POST /auth/register` or `/auth/login` verifies credentials (passwords hashed with **argon2id**).
2. The backend signs a **JWT** (`HS256`, default lifetime `8h`) containing `id, email, fullName, role, dormitoryComplex, dormitoryBuilding`,
   returns it in the JSON body **and** sets it as an `HttpOnly` cookie `dormlink_token`.
3. The frontend keeps the token in `localStorage` and sends `Authorization: Bearer <token>` (the cookie is also accepted).
4. `authenticate` middleware verifies the token; `authorizeRoles(...)` middleware enforces the role per route.

---

## Services

| Service (compose name) | Container | Technology | Port | Purpose |
|---|---|---|---|---|
| `db` | `dormlink-db` | PostgreSQL 16 (`postgres:16-alpine`) | `5432` | Stores users, study rooms, reservations, tickets, comments. Schema created from `db/init.sql` on first start (volume `dormlink_pgdata`). Has a `pg_isready` health check. |
| `backend` | `dormlink-backend` | Node.js 22, Express 4, TypeScript, `pg`, `zod`, `argon2`, `jsonwebtoken`, `helmet`, `cors`, `cookie-parser` | `4000` | REST API under `/api/v1`: auth, rooms, reservations, tickets, health. Starts after `db` is healthy; seeds demo users if the `users` table is empty. Health check: `GET /api/v1/health`. |
| `frontend` | `dormlink-frontend` | React 18, TypeScript, Vite 6 (built, then served by `vite preview`) | `5173` | Single-page UI: sign-in / register, study rooms & reservations, maintenance tickets. Starts after `backend` is healthy. |

There is **no Redis container** and no separate worker/queue service in the current code.

### Backend modules

| Module | File | Responsibility |
|---|---|---|
| Config | `backend/src/config/env.ts` | Validates environment variables with zod (process exits on invalid config) |
| Database | `backend/src/config/db.ts` | `pg` connection pool (max 25) |
| Seed | `backend/src/config/seed.ts` | Creates the 3 demo accounts when the users table is empty |
| Auth middleware | `backend/src/middle/auth.ts` | `authenticate` (JWT from Bearer header or cookie), `authorizeRoles(...roles)` |
| Error handler | `backend/src/middle/errorHandler.ts` | `AppError`; maps zod errors to `400`, `AppError` to its status, anything else to `500` |
| Routes | `backend/src/routes/*.routes.ts` | `auth`, `rooms`, `reservations`, `tickets` |

### Frontend modules

| Module | File | Responsibility |
|---|---|---|
| App shell | `frontend/src/App.tsx` | Auth screen (login/register + demo buttons), dashboard with tabs |
| Auth state | `frontend/src/context/AuthContext.tsx` | `AuthProvider` / `useAuth`: restores session via `GET /auth/me`, `loginSuccess`, `logout` |
| API client | `frontend/src/api/client.ts` | `apiFetch` (adds Bearer token, JSON, cookies) and `ApiError` |
| Study rooms | `frontend/src/components/StudyRoomsPanel.tsx` | Room list, booking form (students), reservations list / cancel |
| Tickets | `frontend/src/components/TicketsPanel.tsx` | Create tickets, status updates and comments (staff) |
| Navbar | `frontend/src/components/Navbar.tsx` | User info and logout |

---

## Repository structure

```
DormLink/
├── docker-compose.yaml        # db + backend + frontend
├── .env.example               # variables used by docker compose
├── package.json               # convenience npm scripts (install:all, test, docker:up, ...)
├── README.md
├── db/
│   └── init.sql               # schema + seed of 4 study rooms
├── scripts/                   # setup / docker-up / docker-down / dev / test  (.ps1 and .sh)
├── backend/
│   ├── Dockerfile
│   ├── .env.example           # variables for local (non-Docker) backend
│   ├── vitest.config.mts
│   ├── src/                   # config/, middle/, routes/, types/, index.ts
│   └── tests/                 # unit tests (database mocked)
└── frontend/
    ├── Dockerfile
    ├── .env.example
    ├── vitest.config.mts
    ├── src/                   # api/, components/, context/, App.tsx, main.tsx
    └── tests/                 # unit tests (API mocked)
```

---

## Quick start

### Prerequisites

| Tool | Needed for | Notes |
|---|---|---|
| **Docker Desktop** (Compose v2) | Docker way, and PostgreSQL for local dev | <https://www.docker.com/products/docker-desktop/> |
| **Node.js 20+** (22 recommended) and npm | Local dev, running tests | <https://nodejs.org> |

> **Windows / PowerShell:** if scripts are blocked, run them as `powershell -ExecutionPolicy Bypass -File scripts\<name>.ps1`
> (or once per window: `Set-ExecutionPolicy -Scope Process Bypass`). All commands below are run from the repository root.

### A. Docker Compose (recommended)

Starts PostgreSQL, the API and the web app. Nothing but Docker is required.

**PowerShell**

```powershell
# optional: copy the example env file (defaults already work without it)
Copy-Item .env.example .env

docker compose up --build -d      # build images and start in the background
docker compose ps                 # all three services should become "healthy"/"running"
docker compose logs -f backend    # follow API logs (Ctrl+C to leave)
```

or simply: `powershell -File scripts\docker-up.ps1` (creates `.env`, starts everything, waits for the health check).

**bash (Linux / macOS / Git Bash / WSL)**

```bash
cp .env.example .env              # optional
docker compose up --build -d
# or: ./scripts/docker-up.sh
```

Then open:

- Web app: <http://localhost:5173>
- API health: <http://localhost:4000/api/v1/health>

Stop / reset:

```powershell
docker compose down               # stop (database data is kept in the dormlink_pgdata volume)
docker compose down -v            # stop AND delete the database -> fresh schema + re-seed on next start
# or: powershell -File scripts\docker-down.ps1 [-Reset]     ./scripts/docker-down.sh [--reset]
```

> `db/init.sql` runs only when the database volume is **empty** (first start). After changing it, run `docker compose down -v`.
> If you change `VITE_API_URL`, rebuild the frontend: `docker compose up --build -d frontend`.

### B. Local development (hot reload)

PostgreSQL runs in Docker, backend and frontend run on your machine with auto-reload.

**PowerShell**

```powershell
# 1) one-time: create .env files and install dependencies
powershell -ExecutionPolicy Bypass -File scripts\setup.ps1

# 2) start db container + backend + frontend (the last two open in new windows)
powershell -ExecutionPolicy Bypass -File scripts\dev.ps1
```

Manual equivalent:

```powershell
Copy-Item .env.example .env
Copy-Item backend\.env.example  backend\.env       # set a real JWT_SECRET (min. 16 chars)
Copy-Item frontend\.env.example frontend\.env
npm run install:all                                 # = npm install in backend and frontend

docker compose up -d db                             # PostgreSQL on localhost:5432 (schema loaded from db/init.sql)

# terminal 1
cd backend;  npm run dev                            # API on http://localhost:4000
# terminal 2
cd frontend; npm run dev                            # UI  on http://localhost:5173
```

**bash**

```bash
./scripts/setup.sh
./scripts/dev.sh                 # db + backend + frontend in one terminal (Ctrl+C stops both)
```

**Using your own PostgreSQL instead of Docker:** create a database, load the schema
(`psql -U <user> -d <db> -f db/init.sql`), put its connection string in `backend/.env` as `DATABASE_URL`,
and start with `scripts\dev.ps1 -SkipDb` (or `./scripts/dev.sh --skip-db`).

**Production-style build without Docker**

```powershell
cd backend;  npm run build; npm start     # compiles to backend/dist and runs it
cd frontend; npm run build; npm run preview
```

---

## Scripts reference

### Helper scripts (`scripts/`)

| PowerShell | bash | What it does |
|---|---|---|
| `scripts\setup.ps1` | `scripts/setup.sh` | Checks Node/npm/Docker, creates `.env`, `backend/.env`, `frontend/.env` from the examples (never overwrites), runs `npm install` in `backend` and `frontend` |
| `scripts\docker-up.ps1` | `scripts/docker-up.sh` | `docker compose up --build -d`, waits until `/api/v1/health` is OK, prints URLs and demo logins |
| `scripts\docker-down.ps1 [-Reset]` | `scripts/docker-down.sh [--reset]` | Stops the stack; `-Reset` / `--reset` also deletes the database volume |
| `scripts\dev.ps1 [-SkipDb]` | `scripts/dev.sh [--skip-db]` | Starts the `db` container (unless skipped), then backend (`tsx watch`) and frontend (Vite) |
| `scripts\test.ps1 [-Coverage]` | `scripts/test.sh [--coverage]` | Runs the backend and frontend unit tests (no DB/Docker needed) |

### npm scripts

Root `package.json` (run from the repository root):

| Command | Description |
|---|---|
| `npm run install:all` | `npm install` in `backend` and `frontend` |
| `npm run build` | Compile backend (`tsc`) and build frontend (`tsc && vite build`) |
| `npm test` | Backend + frontend unit tests |
| `npm run test:backend` / `npm run test:frontend` | One suite only |
| `npm run test:coverage` | Both suites with coverage report |
| `npm run docker:up` / `docker:down` / `docker:logs` | Compose shortcuts |
| `npm run dev:db` / `dev:backend` / `dev:frontend` | Start one part for local development |

`backend/package.json`: `dev` (tsx watch), `build` (tsc), `start` (node dist), `test`, `test:watch`, `test:coverage`, `typecheck`.
`frontend/package.json`: `dev`, `build`, `preview`, `test`, `test:watch`, `test:coverage`.

**Database schema / seed:** there is no separate migration tool. The schema and the 4 study rooms come from
`db/init.sql` (applied automatically by the Postgres container on first start). The 3 demo users are seeded by the
backend at startup (`backend/src/config/seed.ts`) when the `users` table is empty.
To re-apply the schema manually: `docker compose exec -T db psql -U dormlink -d dormlink < db/init.sql`
(PowerShell: `Get-Content db\init.sql | docker compose exec -T db psql -U dormlink -d dormlink`).

---

## Environment variables

### Root `.env` (read by `docker compose`; all have defaults in `docker-compose.yaml`)

| Variable | Default | Description |
|---|---|---|
| `POSTGRES_USER` | `dormlink` | Database user |
| `POSTGRES_PASSWORD` | `dormlink_secret_2026` | Database password – **change outside local use** |
| `POSTGRES_DB` | `dormlink` | Database name |
| `JWT_SECRET` | `dormlink_super_secret_jwt_key_2026_upb` | JWT signing secret – **change outside local use** |
| `CORS_ORIGIN` | `http://localhost:5173` | Origin allowed by the API's CORS policy |
| `VITE_API_URL` | `http://localhost:4000/api/v1` | API base URL baked into the frontend at **build** time |

### Backend (`backend/.env` for local dev; set by compose in Docker) – validated in `src/config/env.ts`

| Variable | Default | Required | Description |
|---|---|---|---|
| `NODE_ENV` | `development` | no | `development` \| `production` \| `test`. In `production` the cookie is `Secure` |
| `PORT` | `4000` | no | HTTP port |
| `DATABASE_URL` | – | **yes** | e.g. `postgresql://dormlink:dormlink_secret_2026@localhost:5432/dormlink` |
| `JWT_SECRET` | – | **yes** | at least 16 characters |
| `JWT_EXPIRES_IN` | `8h` | no | JWT lifetime (cookie max-age is fixed to 8 h) |
| `CORS_ORIGIN` | `http://localhost:5173` | no | Allowed browser origin (credentials enabled) |

### Frontend (`frontend/.env`, build-time)

| Variable | Default | Description |
|---|---|---|
| `VITE_API_URL` | `http://localhost:4000/api/v1` | Base URL of the backend API |

---

## Demo accounts

Created automatically on the first backend start. Password for all: **`DormLink2026!`**

| Role | Email | Name |
|---|---|---|
| STUDENT | `student@stud.upb.ro` | Andrei Ionescu (Regie, P16, room 304) |
| ADMIN | `admin@upb.ro` | Elena Dumitrescu |
| MAINTENANCE | `mentenanta@upb.ro` | Vasile Marin |

> Change or remove these accounts before any real deployment.

---

## API reference

Base URL: `http://localhost:4000/api/v1` · Content type: JSON · Auth: `Authorization: Bearer <token>` (or the `dormlink_token` cookie).
Errors look like `{ "error": "message" }`; validation errors (`400`) look like `{ "error": "Validation failed", "details": { "<field>": ["..."] } }`.
IDs are UUIDs; timestamps are ISO-8601.

Common error codes: `400` validation / business rule, `401` missing or invalid token, `403` role not allowed, `404` not found, `409` conflict, `500` unexpected.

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

```mermaid
stateDiagram-v2
    [*] --> OPEN
    OPEN --> IN_PROGRESS
    OPEN --> CLOSED
    IN_PROGRESS --> RESOLVED
    IN_PROGRESS --> OPEN
    RESOLVED --> CLOSED
    RESOLVED --> IN_PROGRESS
    CLOSED --> [*]
```

### Quick API test with PowerShell

```powershell
$base = 'http://localhost:4000/api/v1'
$login = Invoke-RestMethod "$base/auth/login" -Method Post -ContentType 'application/json' `
  -Body (@{ email = 'student@stud.upb.ro'; password = 'DormLink2026!' } | ConvertTo-Json)
$h = @{ Authorization = "Bearer $($login.token)" }
(Invoke-RestMethod "$base/rooms" -Headers $h).rooms | Format-Table name, capacity, opening_time, closing_time
```

or with curl (bash):

```bash
TOKEN=$(curl -s -X POST localhost:4000/api/v1/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"student@stud.upb.ro","password":"DormLink2026!"}' | node -pe 'JSON.parse(require("fs").readFileSync(0)).token')
curl -s localhost:4000/api/v1/rooms -H "Authorization: Bearer $TOKEN"
```

---

## Data model

```mermaid
erDiagram
    users ||--o{ reservations : makes
    study_rooms ||--o{ reservations : "is booked in"
    users ||--o{ tickets : creates
    tickets ||--o{ ticket_comments : has
    users ||--o{ ticket_comments : writes

    users {
        uuid id PK
        varchar email UK
        text password_hash
        varchar full_name
        varchar role "STUDENT|ADMIN|MAINTENANCE"
        varchar dormitory_complex "REGIE|LEU"
        varchar dormitory_building
        varchar room_number
        timestamptz created_at
    }
    study_rooms {
        uuid id PK
        varchar name
        varchar dormitory_complex
        varchar dormitory_building
        int floor
        int capacity
        time opening_time
        time closing_time
        bool is_active
    }
    reservations {
        uuid id PK
        uuid user_id FK
        uuid room_id FK
        timestamptz start_time
        timestamptz end_time "CHECK end > start"
        varchar status "CONFIRMED|CANCELLED"
    }
    tickets {
        uuid id PK
        uuid creator_id FK
        varchar title
        text description
        varchar category
        varchar custom_category
        varchar location
        varchar priority "LOW|MEDIUM|HIGH|URGENT"
        varchar status "OPEN|IN_PROGRESS|RESOLVED|CLOSED"
        timestamptz created_at
        timestamptz updated_at
    }
    ticket_comments {
        uuid id PK
        uuid ticket_id FK
        uuid author_id FK
        text body
        timestamptz created_at
    }
```

Seeded study rooms: *Sala de Lectură P16 – Parter* (24 seats, 08–23), *Sala de Studiu P20 – Etaj 1* (16, 08–22),
*Sala de Lectură Leu A – Etaj 2* (30, 08–23), *Sala Proiecte Leu C – Parter* (12, 09–22).
There is a partial index on confirmed reservations `(room_id, start_time, end_time)` to speed up overlap checks.

---

## Testing

Unit tests use **[Vitest](https://vitest.dev)**. They run **without PostgreSQL, Redis or Docker**:
the backend tests replace the DB pool with a mock (`backend/tests/setup.ts`) and call the real Express routers through
**supertest**; the frontend tests run in **jsdom** with **React Testing Library** and a mocked `fetch`.

```powershell
npm run install:all     # once
npm test                # all unit tests (backend + frontend)
npm run test:backend    # or test:frontend
npm run test:coverage   # coverage tables
# or: powershell -File scripts\test.ps1 [-Coverage]      ./scripts/test.sh [--coverage]

cd backend;  npm run test:watch    # re-run on change while developing
```

### What is covered

| Suite | File | Tests | Covers |
|---|---|---:|---|
| Backend | `tests/password-and-jwt.test.ts` | 11 | argon2id hashing (salted, verify ok/fail), JWT sign/verify (round-trip, wrong secret, expired, tampered, `alg: none`), environment validation (`JWT_SECRET` ≥ 16 chars, `DATABASE_URL` required, defaults) |
| Backend | `tests/auth-middleware.test.ts` | 13 | `authenticate` (no token, Bearer, cookie, precedence, garbage/expired token, non-Bearer scheme), `authorizeRoles` (401/403/allowed), `errorHandler` (zod → 400, `AppError`, generic 500 that hides details) |
| Backend | `tests/auth-routes.test.ts` | 23 | `POST /auth/register` (201, hash stored, email normalised, default role, 409 duplicate, 6 validation failures), `POST /auth/login` (success, wrong password, unknown user, 4 validation cases), `/auth/me`, `/auth/logout`, demo-user seeding |
| Backend | `tests/rooms-routes.test.ts` | 10 | `GET /rooms` access control (401 / 403 maintenance / student+admin), active-only filter, `GET /rooms/:id/schedule` (bad id, 404, confirmed + upcoming only, empty) |
| Backend | `tests/reservations-routes.test.ts` | 27 | Booking rules: role access, validation, end>start, future only, max 4 h (4 h OK), unknown/inactive room, opening hours, **overlap → 409 and no insert**, row lock, transaction BEGIN/COMMIT/ROLLBACK + connection release; list endpoints; cancel (404, not owner 403, already cancelled, already started, success) |
| Backend | `tests/tickets-routes.test.ts` | 33 | Create (defaults, `OTHER` needs `customCategory`, 5 validation cases), role-based listing and comment grouping, **all 16 status-transition pairs** (allowed/forbidden, `CLOSED` terminal, no-op), comments (staff only, trimmed, validation, 404) |
| Frontend | `tests/api-client.test.ts` | 5 | `apiFetch`: base URL, Bearer header, `ApiError` with status/message, non-JSON error fallback |
| Frontend | `tests/auth-context.test.tsx` | 6 | `AuthProvider`: anonymous start, session restore, invalid token dropped, `loginSuccess`/`logout`, `useAuth` guard |
| Frontend | `tests/app-auth-flow.test.tsx` | 9 | Login form, successful/failed login, demo buttons, registration payload, session restore, logout, role-based UI (student vs admin vs maintenance) |

**117 backend + 20 frontend = 137 tests.**

> Note: reservation overlap and opening-hours checks are evaluated by PostgreSQL (`OVERLAPS`, `AT TIME ZONE`).
> The unit tests simulate the database answer and verify the route's reaction and the SQL parameters; they do not execute that SQL.
> For a full check, run the stack (Docker) and exercise the API as described above.

---

## Roadmap / known limitations

Not present in the current code (compared with the original DormLink plan):

- **Redis** (caching / sessions) – not used; no container.
- **PWA features** – no web app manifest or service worker yet (the UI is a plain responsive SPA).
- Washing-machine status, presence tracking, announcements.
- Occupancy **calendar UI** – the API (`GET /rooms/:id/schedule`) exists, but the frontend does not call it yet.
- Frontend is served with `vite preview` (fine for demos; use a real web server such as nginx for production).

Security notes for production use: change `JWT_SECRET` and DB passwords, remove the demo accounts, serve over HTTPS,
and review the registration endpoint (it currently lets a caller choose any `role`).

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Invalid environment configuration` and the backend exits | `DATABASE_URL` or `JWT_SECRET` (≥ 16 chars) missing – create `backend/.env` from `backend/.env.example` |
| Backend cannot connect to the DB (local dev) | Run `docker compose up -d db` and wait until it is healthy (`docker compose ps`) |
| Port 5432 / 4000 / 5173 already in use | Stop the other program (e.g. a local PostgreSQL on 5432) or change the published port in `docker-compose.yaml` |
| Changed `db/init.sql` but nothing happened | The script only runs on an empty volume: `docker compose down -v` then `docker compose up --build -d` |
| Login works but the browser shows CORS errors | `CORS_ORIGIN` must exactly equal the URL of the frontend (e.g. `http://localhost:5173`) |
| Frontend calls the wrong API URL | `VITE_API_URL` is applied at build time – rebuild: `docker compose up --build -d frontend` |
| PowerShell: "running scripts is disabled" | `powershell -ExecutionPolicy Bypass -File scripts\setup.ps1` |
| `npm install` fails building `argon2` on Windows | Install Node.js LTS (prebuilt binaries are used); otherwise install "Desktop development with C++" build tools |
| Tests fail with `Cannot find module` | Run `npm run install:all` first |
