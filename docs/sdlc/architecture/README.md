# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-OVERVIEW · approved · source: architecture:summary

diaAI is a solo-built PoC that ingests a fixed synthetic axSpA dataset, normalizes and dedupes it into one event table, tiers patients via a transparent rules engine, and produces a cited, retrieval-grounded Claude narrative on a provenance-tagged timeline.

Version 1, status approved. Loads fixed synthetic axSpA dataset (FHIR R4 + CARIN claims), normalizes coded items into one event table, dedups record/claim overlaps while citing both sources, and presents each synthetic patient on a unified filterable provenance timeline. A unit-tested ASAS/SPARTAN rules engine tiers patients Moderate or Low (never High) and supports as-of replay to find the earliest flag date. A Claude narrative writer, grounded in per-patient pgvector retrieval over locally computed embeddings and guarded by a citation verifier that rejects any uncited sentence, produces a one-page clinician case summary with one-click drill-down to source records. Built on the approved stack: React 19 (Next.js) frontend, FastAPI 0.115 backend, PostgreSQL 16 (pgvector) on AWS, S3/SMTP services; runs on local Docker Compose plus one small cloud deployment for demos, synthetic data only.

### ARCH-COMP-WEB · approved · source: architecture:components:web

Single React 19 (Next.js, TypeScript) codebase serves the clinician case list, one-page case summary, and unified filterable timeline with provenance tags and drill-down.

Component: Responsive Web App. Reflows for desktop and mobile-width browsers. Stores the opaque session token and sends it as Authorization: Bearer on every API call.

### ARCH-COMP-API · approved · source: architecture:components:api

FastAPI 0.115 backend provides the HTTP API, authentication, and orchestration across ingestion, rules evaluation, retrieval, and narrative generation.

Component: FastAPI Backend. Uses server-side sessions with opaque bearer tokens. Hosts the single as-of data-access function so the model never sees events past the cutoff.

### ARCH-COMP-INGESTION · approved · source: architecture:components:ingestion

Python module within FastAPI parses, validates, links, normalizes, and dedupes the fixed synthetic dataset v0.1 into one event table.

Component: Ingestion and Normalization. Parses FHIR R4 NDJSON and CARIN ExplanationOfBenefit, validates resources, links claims to patient and encounter, normalizes ICD-10/SNOMED/LOINC/RxNorm/CPT into one event table while keeping source codes, dedupes record/claim overlaps into merged events citing both sources, and reports validation failures, unlinked claims, unmapped codes and mapping coverage without silently dropping anything.

### ARCH-COMP-RULES · approved · source: architecture:components:rules

Transparent, unit-tested ASAS/SPARTAN rules engine assigns Moderate or Low tier and supports as-of replay to find the earliest Moderate flag date.

Component: ASAS/SPARTAN Rules Engine. Encodes ASAS referral criteria and SPARTAN points. Assigns Moderate or Low tier (never High), records criteria met/unmet and a one-line reason, stamps rules and data versions on each flag, and runs an as-of replay over history using only events dated before the cutoff.

### ARCH-COMP-RETRIEVAL · approved · source: architecture:components:retrieval

Local sentence-transformers module computes per-event embeddings and stores them in pgvector, returning only a given patient's own events as narrative retrieval context.

Component: Evidence Retrieval (Python module, sentence-transformers, in FastAPI). Computes embeddings for each patient's normalized events with a local on-server model and stores them in pgvector keyed to the patient.

### ARCH-COMP-NARRATIVE · approved · source: architecture:components:narrative

Anthropic Claude generates a structured, sentence-cited case narrative from retrieved evidence; a citation verifier rejects any uncited sentence before approval.

Component: Narrative Writer and Citation Verifier (Anthropic SDK module in FastAPI). Sends retrieved synthetic evidence to Claude with structured outputs requiring every sentence to cite source event IDs; citation verifier rejects any sentence not tied to a real existing event and approves only fully-cited narratives.

### ARCH-COMP-DB · approved · source: architecture:components:db

PostgreSQL 16 with pgvector is the single relational store serving the event table, source resources, tier/flag results, narratives, ingestion reports, and the retrieval index.

Component: PostgreSQL Event Store. One engine serves the timeline, rules, summaries, and LLM retrieval -- no separate analytics or vector store.

### ARCH-CP-INGESTION · approved · source: architecture:critical_paths:synthetic_ingestion

Operator-triggered load of fixed dataset v0.1: parse/validate FHIR R4 and CARIN claims, link claims, normalize codes into one event table, dedup overlaps into merged events citing both sources, and emit a report that never silently drops data.

Critical path: Synthetic ingestion, normalization and dedup.

**Related:** ARCH-COMP-INGESTION, ARCH-COMP-DB

### ARCH-CP-RULES-REPLAY · approved · source: architecture:critical_paths:rules_tiering_replay

Evaluate ASAS/SPARTAN for a patient as of a chosen date using only prior events, assign Moderate or Low with criteria met/unmet and version stamps, and replay across history to find the earliest Moderate date.

Critical path: Rules tiering and as-of flag-date replay.

**Related:** ARCH-COMP-RULES

### ARCH-CP-CASE-SUMMARY · approved · source: architecture:critical_paths:case_summary_narrative

Open a one-page case summary: retrieve only the patient's own events via pgvector, have Claude write a sentence-cited narrative from that evidence, and reject any uncited sentence before display.

Critical path: Case summary with retrieved, cited narrative.

**Related:** ARCH-COMP-RETRIEVAL, ARCH-COMP-NARRATIVE

### ARCH-CP-TIMELINE · approved · source: architecture:critical_paths:timeline_drilldown

Render the merged, provenance-tagged timeline filterable by source, specialty and body system, and open any event or evidence item to its underlying source records in one click.

Critical path: Timeline view and drill-down to source.

**Related:** ARCH-COMP-WEB, ARCH-COMP-DB

### ARCH-DATA-MODEL · approved · source: architecture:entities

Data model covers patients, source resources, the normalized event table with citations, embeddings, tier results, narratives, ingestion reports, and auth/session tables.

Entities: patient (id, synth_identifier, sex, birth_date, is_hero_persona); source_resource (id, patient_id, resource_type, source_system, encounter_ref, raw_json, validation_status, is_unlinked, resource_date); event (id, patient_id, concept_code, concept_display, source_code_system, source_code, event_date, provenance, specialty, body_system, is_merged, is_unmapped); event_source (id, event_id, source_resource_id, citation_label); event_embedding (id, event_id, patient_id, content, embedding); tier_result (id, patient_id, as_of_date, tier, one_line_reason, criteria_met, criteria_unmet, suggested_workup, earliest_flag_date, rules_version, data_version, created_at); narrative (id, patient_id, tier_result_id, content, citations, rejected_sentences, verified, llm_model, created_at); ingestion_report (id, run_id, dataset_version, resources_loaded, validation_failures, unlinked_claims, unmapped_codes, mapping_coverage, created_at); app_user (id, email, role, password_hash, is_active); session (id, user_id, token, created_at, expires_at, revoked).

**Related:** ARCH-COMP-DB

### ARCH-API-SURFACE · approved · source: architecture:endpoints

API surface covers auth, ingestion trigger/report, patient listing with tier, timeline, drill-down, case summary, rules replay, and narrative generation.

POST /auth/login -- authenticate demo account, start server-side session, return opaque bearer token. POST /auth/logout -- revoke current session token. POST /ingestion/run -- trigger load of fixed synthetic dataset v0.1 (parse, validate, link, normalize, dedup). GET /ingestion/report -- return latest ingestion report (validation failures, unlinked claims, unmapped codes, mapping coverage). GET /patients -- list loaded synthetic patients with current tier and one-line reason. GET /patients/{id}/timeline -- merged events with provenance tags, filterable by source/specialty/body system. GET /events/{id}/sources -- drill-down to underlying source records, both sources shown for merged events. GET /patients/{id}/case-summary -- risk tier, top evidence items (date, source), criteria met/unmet, suggested workup, verified cited narrative. POST /patients/{id}/rules/replay -- run rules engine as of a chosen date using only prior events, report tier plus earliest Moderate flag date. POST /patients/{id}/narrative:generate -- retrieve patient's own evidence via pgvector, generate cited narrative with Claude, verify citations, persist only approved narrative.

**Related:** ARCH-COMP-API

### ARCH-DEPLOY-TOPOLOGY · approved · source: architecture:deployment_nodes

Deployment spans a small AWS footprint (web and API containers, RDS PostgreSQL with pgvector, S3) alongside local Docker Compose, plus external Anthropic Claude and SMTP services.

Nodes: web (Next.js/React 19, Node.js container on AWS single small instance and local Docker Compose); api (FastAPI 0.115, Python container on AWS single small instance and local Docker Compose); db (PostgreSQL 16 with pgvector -- Amazon RDS in demo, local Postgres container in Docker Compose); object_store (Amazon S3 bucket for deferred export/share artifacts); anthropic (Anthropic Claude API, external SaaS, synthetic data only); smtp (external SMTP endpoint).

**Related:** ARCH-COMP-WEB, ARCH-COMP-API, ARCH-COMP-DB

### ARCH-TECH-FRONTEND · approved · source: architecture:technology_decisions:frontend

React 19 via Next.js with TypeScript chosen as the approved frontend stack over Vue 3, SvelteKit, and Angular.

Serves the clinician case list, one-page case summary and unified timeline from one responsive codebase, with shared components for evidence cards and drill-down. Reads the API base URL from NEXT_PUBLIC_API_BASE_URL and stores the opaque session token for Authorization: Bearer calls. Alternatives considered: Vue 3, SvelteKit, Angular.

**Related:** ARCH-COMP-WEB

### ARCH-TECH-BACKEND · approved · source: architecture:technology_decisions:backend

FastAPI 0.115 (Python) chosen as the approved backend stack over Django REST Framework, Flask, and Express (Node).

Keeps the API in the same language as ingestion, ASAS/SPARTAN rules, the as-of data-access function, and the citation verifier, so the single cutoff-enforcing data function lives next to the API with no language boundary. Typed Pydantic models pair cleanly with Claude structured outputs. Alternatives considered: Django REST Framework, Flask, Express (Node).

**Related:** ARCH-COMP-API

### ARCH-TECH-DATABASE · approved · source: architecture:technology_decisions:database

PostgreSQL 16 chosen as the approved database over DuckDB, MySQL, and MongoDB.

One relational engine serves the flattened event table read by the timeline, rules and summaries, plus the LLM retrieval index via the pgvector extension -- a single store. DuckDB is noted as an in-process analytics engine, not a concurrent app database for a live two-sided web app. Alternatives considered: DuckDB, MySQL, MongoDB.

**Related:** ARCH-COMP-DB

### ARCH-TECH-CLOUD · approved · source: architecture:technology_decisions:cloud

AWS chosen as the approved cloud over Google Cloud, Azure, and Fly.io.

Hosts the two containers (web and API), managed PostgreSQL 16 via RDS, and S3 for export/share artifacts, as one small demo deployment alongside local Docker Compose. Rationale given: safe default with no scale, uptime or compliance pressure for a synthetic-data PoC. Alternatives considered: Google Cloud, Azure, Fly.io.

**Related:** ARCH-DEPLOY-TOPOLOGY
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web | Responsive Web App | React 19 (Next.js, TypeScript) | Single React 19 codebase serving the clinician case list, one-page case summary, and unified filterable timeline with provenance tags and one-click drill-down. Reflows for desktop and mobile-width browsers. Stores the opaque session token and sends it as Authorization: Bearer on every API call. | api |
| api | FastAPI Backend | FastAPI 0.115 (Python) | HTTP API, authentication (server-side sessions with opaque bearer tokens), and orchestration of ingestion, rules evaluation, retrieval, and narrative generation. Hosts the single as-of data-access function so the model never sees events past the cutoff. | ingestion, rules, retrieval, narrative, db |
| ingestion | Ingestion and Normalization | Python module in FastAPI 0.115 | Parses the fixed synthetic dataset v0.1 (FHIR R4 NDJSON and CARIN ExplanationOfBenefit), validates resources, links claims to patient and encounter, normalizes ICD-10/SNOMED/LOINC/RxNorm/CPT into one event table keeping source codes, deduplicates record/claim overlaps into merged events citing both sources, and reports validation failures, unlinked claims, unmapped codes and mapping coverage without silently dropping anything. | db |
| rules | ASAS/SPARTAN Rules Engine | Python module in FastAPI 0.115 | Transparent, unit-tested rules encoding ASAS referral criteria and SPARTAN points. Assigns Moderate or Low tier (never High), records criteria met and unmet and a one-line reason, stamps rules and data versions on each flag, and runs an as-of replay over history to report the earliest Moderate flag date using only events dated before the cutoff. | db |
| retrieval | Evidence Retrieval | Python module (sentence-transformers) in FastAPI 0.115 | Computes embeddings for each patient's normalized events with a local on-server model and stores them in pgvector keyed to the patient, then returns only that patient's own events as retrieval context for the narrative writer. | db |
| narrative | Narrative Writer and Citation Verifier | Python module (Anthropic SDK) in FastAPI 0.115 | Sends retrieved synthetic evidence to Anthropic Claude with structured outputs to write the case narrative, requiring every sentence to cite source event IDs, then runs a citation verifier that rejects any sentence not tied to a real existing event and approves only fully-cited narratives. | retrieval, db |
| db | PostgreSQL Event Store | PostgreSQL 16 with pgvector | Single relational store for the common event table, source resources, tier/flag results, narratives and ingestion reports, and the pgvector retrieval index -- one engine serving the timeline, rules, summaries and LLM retrieval. | — |

```mermaid
graph TD
  c_web["Responsive Web App"]
  c_api["FastAPI Backend"]
  c_ingestion["Ingestion and Normalization"]
  c_rules["ASAS/SPARTAN Rules Engine"]
  c_retrieval["Evidence Retrieval"]
  c_narrative["Narrative Writer and Citation Verifier"]
  c_db["PostgreSQL Event Store"]
  c_web --> c_api
  c_api --> c_ingestion
  c_api --> c_rules
  c_api --> c_retrieval
  c_api --> c_narrative
  c_api --> c_db
  c_ingestion --> c_db
  c_rules --> c_db
  c_retrieval --> c_db
  c_narrative --> c_retrieval
  c_narrative --> c_db
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Synthetic ingestion, normalization and dedup

Operator-triggered load of the fixed dataset v0.1: parse and validate FHIR R4 and CARIN claims, link claims, normalize codes into one event table, dedup record/claim overlaps into merged events citing both sources, and emit a report that never silently drops data.

- **Components:** api, ingestion, db
- **Modules:** ingest.fhir_loader, ingest.claims_loader, ingest.normalizer, ingest.deduplicator, ingest.report
- **Key functions:** load_fhir_ndjson(path: str) -> IngestResult, load_carin_claims(path: str) -> IngestResult, normalize_code(system: str, code: str) -> Concept \| None, deduplicate_events(patient_id: str) -> list[MergedEvent], build_ingestion_report(run_id: str) -> IngestionReport

```mermaid
sequenceDiagram
  participant OP as Operator
  participant API as FastAPI
  participant ING as Ingestion
  participant DB as PostgreSQL
  OP->>API: POST /ingestion/run
  API->>ING: load dataset v0.1
  ING->>ING: parse and validate FHIR and CARIN
  ING->>DB: store source_resource and events
  ING->>ING: normalize codes, flag unmapped, dedup
  ING->>DB: write merged events and report
  API-->>OP: ingestion report with coverage and flags
```

### Rules tiering and as-of flag-date replay

Evaluate ASAS/SPARTAN for a patient as of a chosen date using only prior events, assign Moderate or Low with criteria met/unmet and version stamps, and replay across history to find the earliest Moderate date.

- **Components:** api, rules, db
- **Modules:** rules.asas, rules.spartan, rules.replay, data.as_of_access
- **Key functions:** events_as_of(patient_id: str, as_of: date) -> list[Event], evaluate_asas_spartan(events: list[Event]) -> TierResult, earliest_flag_date(patient_id: str) -> date \| None, persist_tier_result(result: TierResult) -> str

```mermaid
sequenceDiagram
  participant C as Clinician
  participant API as FastAPI
  participant RE as RulesEngine
  participant DB as PostgreSQL
  C->>API: POST /patients/{id}/rules/replay as_of
  API->>DB: fetch events before as_of
  API->>RE: evaluate ASAS and SPARTAN
  RE->>RE: compute tier, criteria met and unmet
  RE->>RE: scan history for earliest Moderate date
  RE-->>API: tier, criteria, earliest date, versions
  API->>DB: persist tier_result
  API-->>C: tier result with one-line reason
```

### Case summary with retrieved, cited narrative

Open a one-page case summary: retrieve only the patient's own events via pgvector, have Claude write a sentence-cited narrative from that evidence, and reject any uncited sentence before display.

- **Components:** api, retrieval, narrative, db
- **Modules:** retrieval.embed, retrieval.search, narrative.writer, narrative.verifier
- **Key functions:** embed_event(text: str) -> list[float], retrieve_patient_evidence(patient_id: str, k: int) -> list[Event], write_cited_narrative(evidence: list[Event]) -> list[Sentence], verify_citations(sentences: list[Sentence], patient_id: str) -> list[Sentence]

```mermaid
sequenceDiagram
  participant C as Clinician
  participant API as FastAPI
  participant RET as Retrieval
  participant LLM as Anthropic
  participant VER as Verifier
  participant DB as PostgreSQL
  C->>API: GET /patients/{id}/case-summary
  API->>RET: retrieve patient evidence via pgvector
  RET->>DB: nearest events for this patient only
  RET-->>API: evidence events
  API->>LLM: write narrative from synthetic evidence
  LLM-->>API: cited sentences
  API->>VER: validate each citation
  VER->>DB: confirm event IDs exist for patient
  VER-->>API: approved sentences only
  API-->>C: summary with tier, evidence and narrative
```

### Timeline view and drill-down to source

Render the merged, provenance-tagged timeline filterable by source, specialty and body system, and open any event or evidence item to its underlying source records in one click.

- **Components:** web, api, db
- **Modules:** web.timeline, web.evidence_card, api.timeline, api.sources
- **Key functions:** get_timeline(patient_id: str, source: str, specialty: str, body_system: str) -> list[TimelineEvent], get_event_sources(event_id: str) -> list[SourceResource]

```mermaid
sequenceDiagram
  participant C as Clinician
  participant WEB as WebApp
  participant API as FastAPI
  participant DB as PostgreSQL
  C->>WEB: open patient timeline with filters
  WEB->>API: GET /patients/{id}/timeline
  API->>DB: fetch merged events with provenance
  API-->>WEB: tagged, filtered timeline
  C->>WEB: click an event or evidence item
  WEB->>API: GET /events/{id}/sources
  API->>DB: fetch source_resources for event
  API-->>WEB: source records with provenance
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| web | Next.js frontend (React 19) | Node.js container on AWS (single small instance) and local Docker Compose | single instance (no uptime target for PoC) | dev |
| api | FastAPI 0.115 backend | Python container on AWS (single small instance) and local Docker Compose | single instance | dev |
| db | PostgreSQL 16 with pgvector | Amazon RDS for PostgreSQL 16 (pgvector extension) in demo; local Postgres container in Docker Compose | single instance | dev |
| object_store | Amazon S3 | AWS S3 bucket for deferred export/share artifacts | managed | dev |
| anthropic | Anthropic Claude API | external SaaS (synthetic data only) | managed | dev |
| smtp | SMTP server | external SMTP endpoint | managed | dev |

| Source | Target | Protocol |
|---|---|---|
| web | api | HTTPS (Authorization: Bearer token) |
| api | db | TCP/SQL (TLS) |
| api | anthropic | HTTPS |
| api | object_store | HTTPS |
| api | smtp | SMTP/TLS |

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
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
