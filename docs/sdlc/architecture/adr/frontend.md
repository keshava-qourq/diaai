<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-23

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue 3
- SvelteKit
- Angular

## Decision Outcome

Chosen option: React 19, because Approved stack. Used via Next.js with TypeScript to serve the clinician case list, one-page case summary and unified timeline from one responsive codebase, with shared components for evidence cards and drill-down. Reads the API base URL from NEXT_PUBLIC_API_BASE_URL and stores the opaque session token for Authorization: Bearer calls.

## Consequences

React 19 plus Next.js is heavier than a minimal SPA for a solo PoC, but its mature timeline/visualisation ecosystem and component reuse across the two role-themed faces outweigh that here.
<!-- sdlc:auto:end adr -->