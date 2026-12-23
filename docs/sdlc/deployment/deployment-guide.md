# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| web | Next.js frontend (React 19) | Node.js container on AWS (single small instance) and local Docker Compose | single instance (no uptime target for PoC) | dev |
| api | FastAPI 0.115 backend | Python container on AWS (single small instance) and local Docker Compose | single instance | dev |
| db | PostgreSQL 16 with pgvector | Amazon RDS for PostgreSQL 16 (pgvector extension) in demo; local Postgres container in Docker Compose | single instance | dev |
| object_store | Amazon S3 | AWS S3 bucket for deferred export/share artifacts | managed | dev |
| anthropic | Anthropic Claude API | external SaaS (synthetic data only) | managed | dev |
| smtp | SMTP server | external SMTP endpoint | managed | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_web["web<br/>Next.js frontend (React 19)"]
  n_api["api<br/>FastAPI 0.115 backend"]
  n_db["db<br/>PostgreSQL 16 with pgvector"]
  n_object_store["object_store<br/>Amazon S3"]
  n_anthropic["anthropic<br/>Anthropic Claude API"]
  n_smtp["smtp<br/>SMTP server"]
  n_web -->|"HTTPS (Authorization: Bearer token)"| n_api
  n_api -->|"TCP/SQL (TLS)"| n_db
  n_api -->|"HTTPS"| n_anthropic
  n_api -->|"HTTPS"| n_object_store
  n_api -->|"SMTP/TLS"| n_smtp
```
<!-- sdlc:auto:end topology -->
