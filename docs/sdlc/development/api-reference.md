# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:87` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- GET /events/{id}/sources
- GET /ingestion/report
- GET /patients
- GET /patients/{id}/case-summary
- GET /patients/{id}/timeline
- POST /auth/logout
- POST /ingestion/run
- POST /patients/{id}/narrative:generate
- POST /patients/{id}/rules/replay

**Code only:**

- GET /auth/me
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `6f75cdc`
<!-- sdlc:auto:end source -->
