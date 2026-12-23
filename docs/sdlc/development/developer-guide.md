# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `6f75cdc` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
diaAI is a Quorq-generated AI SDLC proof-of-concept (PRD: Diagnostic Odyssey Copilot — axSpA) made of two independently runnable apps in one repo. `frontend/` is an approved Vite + React 19 SPA whose screens currently run on seeded sample data rather than live API calls, built with TanStack Table, React Hook Form, Zod and an openapi-fetch client generated from the backend's OpenAPI schema. `backend/` is a FastAPI 0.115 service backed by SQLAlchemy 2 and Alembic migrations (SQLite by default, PostgreSQL 16 in deployment); since no architecture had been approved when it was generated, it ships only a health check and a JWT-based auth stub (login/me), with every other endpoint a typed 'not implemented' placeholder so the service, its OpenAPI document and its tests all pass before real handlers are written.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js and npm (for the Vite/React 19 frontend)
- Python 3.12 (matches backend/Dockerfile)
- pip (to install backend/requirements.txt)
- Docker and Docker Compose (optional, to run the PostgreSQL 16 database via docker-compose.yml)
- PostgreSQL 16 (required for backend pytest runs; SQLite is used by default for local dev only)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository
2. cd frontend && npm install
3. cd backend && pip install -r requirements.txt
4. (optional) from the repo root, run `docker-compose up -d` to start a local PostgreSQL 16 instance for the backend
5. Copy .env.example to .env and fill in any values it defines (e.g. DATABASE_URL, ALLOWED_ORIGINS) if you need non-default configuration
6. Start the backend with uvicorn (it runs Alembic migrations and seeds initial users on startup)
7. Start the frontend dev server
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| frontend dev | `npm run dev` | Starts the Vite dev server for the React SPA (run from frontend/) |
| frontend build | `npm run build` | Bundles the frontend for production (does not typecheck) |
| frontend preview | `npm run preview` | Serves the built frontend bundle locally |
| backend dev | `uvicorn app.main:app --reload` | Runs the FastAPI backend with auto-reload (run from backend/); applies Alembic migrations and seeds users on startup |
| db up | `docker-compose up -d` | Starts the PostgreSQL 16 container defined in docker-compose.yml (run from repo root) |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `.devcontainer` | VS Code devcontainer configuration |
| `.quorq` | Quorq platform metadata (e.g. handoff.json) for the generating SDLC platform |
| `backend` | FastAPI service: app code, Alembic migrations, scripts, and tests |
| `backend/app` | Application code: entrypoint (main.py), database setup, models, schemas, auth, routers, and seeding |
| `backend/alembic` | Alembic migration environment and versioned migration scripts |
| `backend/scripts` | Utility scripts: exporting the OpenAPI schema and a smoke test |
| `backend/tests` | Pytest unit and integration tests plus shared fixtures/helpers |
| `frontend` | Vite + React 19 single-page application (approved screens, API client, styling) |
| `frontend/src` | Application source: blocks (UI components/pages), API client/schema, lib utilities, entrypoint |
| `frontend/e2e` | Playwright end-to-end test specs and support fixtures |
| `docker-compose.yml` | Local PostgreSQL 16 service definition for backend development/testing |
| `README.md` | Repository-level overview and run instructions |
| `TESTING.md` | Testing conventions, including the PostgreSQL requirement for backend tests |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend: one router per approved architecture component that owns endpoints, one route per endpoint from the API spec; unimplemented routes return a typed StubResponse rather than raising
- Backend request/response models are Pydantic ApiModel subclasses (app/api_model.py) that serialize to camelCase JSON
- Backend schema changes go through Alembic migrations in alembic/versions/, never SQLAlchemy create_all
- Database access is a session-per-request via the get_db dependency in app/database.py
- Backend configuration (DATABASE_URL, ALLOWED_ORIGINS) is read from environment variables with safe local defaults (SQLite, localhost CORS origins)
- Frontend API calls go through the generated client in src/api/client.ts (from npm run gen:api), not raw fetch
- Frontend session token is stored in localStorage and sent as a bearer token ahead of the shared project bearer
- Backend linting/formatting uses ruff (ruff.toml); frontend uses ESLint + Prettier with configs in the repo
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| frontend unit tests | `npm run test` | Runs Vitest component tests located beside the components they cover |
| frontend e2e tests | `npm run test:e2e` | Runs Playwright acceptance tests in frontend/e2e; builds/serves the app locally unless E2E_BASE_URL is set |
| frontend e2e browser install | `npm run test:e2e:install` | Installs the Chromium browser Playwright needs before running e2e tests |
| frontend lint | `npm run lint` | Runs ESLint over the frontend app |
| backend tests | `pytest` | Runs backend unit and integration tests; requires a PostgreSQL database per TESTING.md |
| backend lint | `ruff check .` | Lints the backend Python code |
| backend format check | `ruff format .` | Formats/checks backend Python code style |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| `pytest` fails or cannot connect to a database | Backend tests require PostgreSQL, not the default SQLite; start a database (e.g. `docker-compose up -d`) and point DATABASE_URL at it, per TESTING.md |
| Frontend calls to the backend are blocked by the browser (CORS) | Set ALLOWED_ORIGINS on the backend to the frontend's origin (comma-separated); defaults only allow http(s)://localhost:5173 and 127.0.0.1:5173 |
| Backend fails to start with an error about alembic.ini being missing | Ensure alembic.ini and the alembic/ directory are present beside backend/app (the Dockerfile copies both into the image) |
| `npm run test:e2e` fails because no browser is installed | Run `npm run test:e2e:install` first to fetch Chromium for Playwright |
| `npm run build` succeeds but `tsc` fails elsewhere | Run `npm run typecheck` (`tsc --noEmit`) separately; the build step does not typecheck |
<!-- sdlc:auto:end troubleshooting -->
