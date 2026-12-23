<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-23

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask
- Express (Node)

## Decision Outcome

Chosen option: FastAPI 0.115, because Approved stack. Keeps the API in the same language as the ingestion, ASAS/SPARTAN rules, as-of data-access function and citation verifier, so the single cutoff-enforcing data function lives next to the API with no language boundary. Typed Pydantic models pair cleanly with Claude structured outputs.

## Consequences

Async-first framework with less built-in admin scaffolding than Django, but that scaffolding is unneeded for a synthetic-data PoC.
<!-- sdlc:auto:end adr -->