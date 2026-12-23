<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-23

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- DuckDB
- MySQL
- MongoDB

## Decision Outcome

Chosen option: PostgreSQL 16, because Approved stack. One relational engine serves the flattened event table that the timeline, rules and summaries read, plus the LLM retrieval index via the pgvector extension, so there is a single store. DuckDB is an in-process analytics engine, not a concurrent app database for a live two-sided web app.

## Consequences

A full RDBMS is more to run locally than an embedded file, but Docker Compose and RDS make it trivial, and running one store beats a separate search/vector service.
<!-- sdlc:auto:end adr -->