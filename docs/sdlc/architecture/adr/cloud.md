<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-23

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Google Cloud
- Azure
- Fly.io

## Decision Outcome

Chosen option: AWS, because Approved stack. Hosts the two containers (web and API), managed PostgreSQL 16 via RDS, and S3 for export/share artifacts, as one small demo deployment alongside local Docker Compose. Safe default with no scale, uptime or compliance pressure for a synthetic-data PoC.

## Consequences

More configuration surface than a single-click PaaS, but it is the reviewer-approvable default and comfortably covers container, RDS and S3 needs.
<!-- sdlc:auto:end adr -->