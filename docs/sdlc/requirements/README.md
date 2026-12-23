# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-STACK · approved · source: requirements:technology_stack

Product owner approved an exact technology stack: FastAPI, AWS, PostgreSQL 16, React 19. No substitutions permitted.

Backend: FastAPI 0.115 -- handles FHIR/claims ingest, code normalization, dedup, ASAS/SPARTAN rules, as-of flag-date replay, and citation verifier in one language, keeping the as-of data-access function next to the API; typed models pair with LLM structured outputs. Cloud: AWS -- PRD only needs one small cloud demo deployment alongside local Docker Compose (no scale/uptime/compliance need); hosts the container, RDS Postgres, and export/share-link storage. Database: PostgreSQL 16 -- all records/claims/intake flatten into one event table read by timeline, rules and summaries; relational fits, and design-for-later notes (FHIR Consent, audit log, tenant isolation) assume SQL; Postgres + pgvector serves both the event table and LLM retrieval in one engine (DuckDB considered but rejected as not a concurrent app database). Frontend: React 19 (via Next.js/TypeScript) -- single responsive web app serving both a plain-language patient view and a dense clinician case summary from shared, role-themed components; carries ecosystem for timeline/visualisation widget.

### REQ-SERVICES · approved · source: requirements:services

Product owner approved five runtime services for the stack, each with a stated reason tied to PRD scope.

AI provider: Anthropic (Claude), SaaS, env ANTHROPIC_API_KEY -- writes clinician case summary and patient visit-prep text with structured outputs, paired with citation verifier, synthetic data only. Vector store: pgvector in PostgreSQL, known -- retrieval for the summary writer lives in Postgres so event store and retrieval index are one database. Embeddings: local server-side model, known -- retrieval is over each patient's own small event set, so no third-party key or per-call cost, and no data leaves the box. Email: SMTP server, SaaS, env SMTP_HOST/SMTP_PORT/SMTP_USER/SMTP_PASSWORD -- sends clinician-invite and expiring share-link emails, adequate for internal PoC. File storage: Amazon S3, SaaS, env AWS_ACCESS_KEY_ID/AWS_SECRET_ACCESS_KEY/AWS_REGION/S3_BUCKET -- durable home for referral-packet export (PDF/FHIR) and QR/share artifacts behind access-logged expiring links. Required API keys/env vars: ANTHROPIC_API_KEY, AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, S3_BUCKET, SMTP_HOST, SMTP_PASSWORD, SMTP_PORT, SMTP_USER.

### REQ-SCOPE · approved · source: requirements:scope

Delivery scope is lightweight; capabilities list defines what is built now, with an explicit, extensive out-of-scope list for this build.

In scope: synthetic FHIR R4 ingestion; synthetic CARIN claims ingestion linked to patient/encounter; code normalization (ICD-10/SNOMED/LOINC/RxNorm/CPT) into one event table; record/claim dedup with dual-source citation; unified timeline with Record/Claim/You-told-us provenance tags; ASAS+SPARTAN rules engine producing Moderate/Low tiers; one-page clinician case summary with criteria met/unmet and workup; LLM-written evidence-cited narrative with uncited-sentence rejection; as-of flag-date replay showing earliest flag date; one-click evidence-to-source drill-down; clinician case list of loaded synthetic patients; Claude-generated cited summaries; on-server pgvector retrieval indexing; fixed synthetic dataset v0.1 used as-is; responsive web interface, no native mobile app. Out of scope for this build: native mobile apps; live SMART-on-FHIR/payer Patient Access connectors (S-5); patient document/photo upload with extraction (D-7); wearables signals; LLM clinical-note extraction (D-5); the ML risk model (E-3) and dependents; all real/PHI data, treatment recommendations, ordering, scheduling, billing; patient symptom intake as QuestionnaireResponse; 'Insufficient history' state; evidence-against/leading-alternative explanation; missing-evidence prompts as gaps/suggested tests; patient plain-language timeline (grade-8); patient visit-prep sheet; patient-side banner/banned-phrase check; referral packet export (PDF/FHIR); expiring access-logged share link/QR; clinician invite-to-case workflow; role-based demo accounts; demo-mode persona replay; reproducible evaluation dashboard; per-journey evaluation report; subgroup performance monitoring; rules/data version stamping.

### REQ-FEAT-LOADING · approved · source: requirements:functional:Loading synthetic data

Covers loading and normalizing the fixed synthetic dataset into a single event table, with dedup across records and claims.

Load synthetic patient records: parse fixed synthetic FHIR R4 resources (patients, encounters, conditions, observations, medication requests, procedures, diagnostic reports, document references) into the event store linked to the correct synthetic patient; a resource failing validation is flagged and reported, never silently dropped; source files consumed exactly as supplied. Load synthetic insurance claims: load synthetic CARIN Blue Button claims, link each to the right patient and encounter by identifier and date; an unmatched claim is flagged as unlinked and reported. Normalise codes into one event table: map ICD-10/SNOMED/LOINC/RxNorm/CPT items to a common concept in a single event table while retaining each item's original code system; an unmapped item is kept and flagged, with overall mapping coverage reported. Merge duplicate record and claim events: a visit appearing in both EHR record and claim shows once as a merged event citing both sources; both original source references stay visible and openable.

### REQ-FEAT-TIMELINE · approved · source: requirements:functional:Patient timeline

A unified, filterable timeline shows each patient's merged events with provenance tagging.

Unified provenance timeline: show a synthetic patient's merged events on one timeline, each tagged Record, Insurance claim, or You told us; filterable by source, specialty and body system so only matching events display.

### REQ-FEAT-RULES · approved · source: requirements:functional:Referral rules engine

A transparent rules engine tiers patients using ASAS/SPARTAN criteria and can replay history as of a past date.

ASAS and SPARTAN tiering: transparent rules engine evaluates ASAS referral criteria and SPARTAN points, assigns Moderate or Low tier (never High), and records which criteria are met/unmet for inspection. Earliest flag-date replay: run the engine as of any chosen past date using only events dated before that date, reporting the earliest date the patient would have reached Moderate tier.

### REQ-FEAT-CASEVIEW · approved · source: requirements:functional:Clinician case view

Clinicians get a case list and a one-page summary per patient with drill-down to source evidence.

Patient case list: basic list of loaded synthetic patients, each with current tier and a one-line reason; selecting a patient opens their case summary. One-page case summary: shows risk tier, top evidence items (date and source), criteria met/unmet, and suggested workup; a Moderate case lists relevant tests and referral. One-click drill-down to source: open any evidence item or timeline event to its underlying source record in one click, with provenance shown.

### REQ-FEAT-NARRATIVE · approved · source: requirements:functional:Case narrative

A retrieval-grounded LLM writes a per-patient case narrative, and an automated verifier rejects any uncited sentence.

Index patient evidence for retrieval: embed each patient's normalised events into a per-patient retrieval index so only that patient's own events are returned as context for a summary request. Cited case narrative: use the hosted Claude model to write the case narrative from retrieved evidence, with every sentence citing one or more source events that exist in that patient's record. Citation verifier: automated check rejects any generated sentence not tied to a real source event; the narrative is approved only when every sentence cites a valid existing event.

### NFR-001 · approved · source: requirements:NFR-001

Privacy: the system must process synthetic data only, including data sent to the hosted Claude model.

All identifiers are prefixed synth-; no real or PHI data is ever entered; any data sent to the hosted Claude model is synthetic only.

### NFR-002 · approved · source: requirements:NFR-002

Maintainability: data loading must never silently drop records, claims or unmapped codes.

A record failing validation, a claim that cannot be linked, and a code with no mapping are each flagged and reported; overall code-mapping coverage is reported.

### NFR-003 · approved · source: requirements:NFR-003

Maintainability: ingestion must consume the fixed synthetic dataset v0.1 unchanged.

Source files are consumed exactly as supplied; ingestion never regenerates or modifies them.

### NFR-004 · approved · source: requirements:NFR-004

Maintainability: the rules engine must be transparent and unit-tested against published criteria outcomes.

Tests reproduce the published ASAS and SPARTAN criteria outcomes for each hero persona fixture.

### NFR-005 · approved · source: requirements:NFR-005

Compatibility: single responsive web app must work across desktop and mobile-width browsers.

Renders and reflows to fit narrow viewports without broken elements or horizontal scrolling; no native mobile app is provided.

### NFR-006 · approved · source: requirements:NFR-006

Scalability: accepted risk -- no load or volume testing is performed for this PoC.

Throughput and data-volume performance are not a tested acceptance criterion; load testing is explicitly out of scope.

### NFR-007 · approved · source: requirements:NFR-007

Availability: accepted risk -- no uptime target is set for the demo deployment.

As an internal PoC on synthetic data, a single small cloud deployment for demos alongside local Docker Compose is sufficient; no uptime/availability target is defined.

### NFR-008 · approved · source: requirements:NFR-008

Compliance: accepted risk -- clinical logic and wording are not yet clinically validated by a rheumatologist.

Rules and wording are built to cited guidelines but have not been reviewed by a rheumatologist; expert sign-off is required before any real-world use. Note for human confirmation: this is a healthcare clinical-decision-support context; formal regulatory/clinical validation (e.g., device/CDS classification review) has not occurred and is a stated prerequisite for real-world use -- treat as compliance traceability to confirm, not legal advice.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-23

**Capabilities in scope:** Synthetic FHIR R4 record ingestion, Synthetic CARIN claims ingestion linked to patient and encounter, Code normalization (ICD-10/SNOMED/LOINC/RxNorm/CPT) into one event table, Record-and-claim deduplication showing one event with both sources cited, Unified patient timeline with Record / Claim / You-told-us provenance tags, ASAS referral + SPARTAN points rules engine producing Moderate and Low tiers, One-page clinician case summary with criteria met/unmet and workup, LLM-written evidence-cited case narrative with uncited-sentence rejection, As-of flag-date replay showing the earliest flag date, One-click drill-down from evidence to source record, Clinician case list of loaded synthetic patients, Anthropic Claude generates the cited case summaries, On-server AI model indexes evidence for retrieval (pgvector), The existing synthetic dataset v0.1 is used as-is, never regenerated, Responsive web interface, with no native mobile app

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The whole engine — FHIR/claims ingest, code normalization, dedup, the ASAS/SPARTAN rules, the as-of flag-date replay, and the citation verifier — is data and Python work, and the PRD names FastAPI directly. Keeping the API in the same language as the rules and evaluation code means the single as-of data-access function the PRD insists on (to prevent the model seeing data past the cutoff) lives next to the API that uses it, with no language boundary to cross. Its typed request/response models also pair cleanly with the LLM's structured outputs. |
| cloud | AWS | The PRD asks only for 'one small cloud deployment for demos' on top of local Docker Compose — there is no scale, uptime or compliance requirement here (synthetic data, internal PoC). AWS comfortably hosts the container, managed PostgreSQL (RDS), and the export/share-link storage, and is the safe default your reviewer can approve without a second thought. Nothing in the product pushes toward a specialist platform. |
| database | PostgreSQL | Your PRD flattens every record, claim and intake answer into one 'event' table that the timeline, rules and summaries all read from — relational is exactly right, and the design-for-later notes (FHIR Consent, audit log, tenant isolation) assume SQL. The PRD floats DuckDB for the fast load, but that is an in-process analytics engine, not a concurrent app database for a live two-sided web app. Postgres serves the event table and the LLM retrieval (via pgvector) in one engine, so you run one store. |
| frontend | React | Your product is one responsive web app that has to serve two very different faces — a plain-language patient story and a dense, one-page clinician case summary — from a single codebase. React (via Next.js/TypeScript, as the PRD's feasibility section settles on) is the standard for exactly this: shared components for the unified timeline, the evidence cards, and the demo replay, built once and themed per role. It also carries the ecosystem for the timeline/visualisation widget the PRD calls for, and lets a solo builder with AI tooling move fast. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Synthetic data ingestion and normalization

Load the fixed synthetic dataset v0.1 (FHIR R4 records and CARIN claims), normalize coded items into one event table, and deduplicate events that appear in both records and claims so both sources stay cited. Assumption: the existing synthetic dataset v0.1 (5,006 patients incl. 6 hero personas, FHIR R4 NDJSON + CSV) is a fixed input, consumed not regenerated; the data-generation pipeline is out of scope. Assumption: all data is synthetic (IDs prefixed synth-); no real/PHI data is handled. Assumption: data is loaded straight into DuckDB/Postgres with no HAPI FHIR server (simplified solo-MVP stack). Note: throughput/volume performance is not a tested acceptance criterion; load testing is out of scope.

### US-001: Load synthetic FHIR R4 patient records

**Priority:** critical

> As a system operator running the proof of concept, I want to load the fixed synthetic dataset v0.1 FHIR R4 resources (Patient, Encounter, Condition, Observation, MedicationRequest, Procedure, DiagnosticReport, DocumentReference) into the event store, so that each synthetic patient's records are available to the timeline and rules engine.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | the synthetic dataset v0.1 FHIR R4 NDJSON files | ingestion runs | each supported resource type is parsed and stored as events linked to the correct synthetic patient |
| AC-002 | a resource that fails FHIR R4 schema validation | ingestion runs | the resource is flagged and reported rather than silently dropped |
| AC-003 | the dataset is the fixed v0.1 input | ingestion runs | no data-generation step occurs and the source files are consumed unchanged |

### US-002: Load synthetic CARIN claims linked to patient and encounter

**Priority:** critical

> As a system operator running the proof of concept, I want to load synthetic claims as CARIN Blue Button ExplanationOfBenefit resources and link each to the right patient and encounter, so that insurance claim events sit alongside records on the same timeline.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | synthetic ExplanationOfBenefit claim resources | ingestion runs | each claim links to the correct patient and encounter by ID and date |
| AC-005 | a claim that cannot be matched to a patient or encounter | ingestion runs | the claim is flagged as unlinked and reported |

### US-003: Normalize codes into one common event table

**Priority:** critical

> As a system operator running the proof of concept, I want to map coded items from ICD-10, SNOMED, LOINC, RxNorm and CPT into a single common-concept event table, so that the timeline, rules engine and summary all read from one source of truth.

| ID | Given | When | Then |
|---|---|---|---|
| AC-006 | coded items across ICD-10, SNOMED, LOINC, RxNorm and CPT | normalization runs | each item is mapped to a common concept in a single event table with its source code system retained |
| AC-007 | a coded item that has no mapping | normalization runs | the item is retained and flagged as unmapped, and overall mapping coverage is reported |

### US-004: Deduplicate record and claim overlaps with both sources cited

**Priority:** high

> As a clinician reviewing a synthetic patient, I want events that appear in both an EHR record and a claim to show once while still citing both sources, so that the timeline is not cluttered with duplicates but provenance is never lost.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | the same visit appearing in both an EHR record and an insurance claim | deduplication runs | the timeline shows one merged event that cites both sources |
| AC-009 | a merged event | I inspect it | both original source references remain visible and openable |

## EPIC-002: Unified evidence timeline

Present each synthetic patient's merged events on one filterable timeline with provenance tags, delivered as a responsive web application. Assumption: patient-reported ('You told us') events come from the loaded synthetic dataset; live patient symptom-intake capture is out of scope at this delivery scope. Note: the patient-facing plain-language timeline, visit-prep sheet and patient-side safety banner/banned-phrase wording are out of scope for this lightweight build.

### US-005: Unified filterable timeline with provenance tags

**Priority:** critical

> As a clinician or demo viewer, I want to see a synthetic patient's merged events on one timeline tagged Record, Insurance claim or You told us, filterable by source, specialty and body system, so that I can see the whole health story and spot what is connected and what is missing.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | a patient with events from records, claims and patient-reported data | I open the timeline | each event shows a provenance tag of Record, Insurance claim or You told us |
| AC-011 | the timeline | I filter by source, specialty or body system | only events matching the filter are shown |

### US-006: Responsive web interface across desktop and mobile browsers

**Priority:** medium

> As a clinician or demo viewer, I want the application to render and work as a responsive web app on desktop and mobile-width browsers, so that no native mobile app is needed to use it.

| ID | Given | When | Then |
|---|---|---|---|
| AC-012 | I open the application in a desktop-width browser | the timeline and case views render | the layout is usable without broken elements or horizontal scrolling |
| AC-013 | I open the application in a mobile-width browser | the timeline and case views render | the layout reflows to fit the narrow viewport and remains usable |

## EPIC-003: axSpA referral rules engine and flag-date replay

A transparent, unit-tested rules engine encoding ASAS referral criteria and SPARTAN points, plus an as-of replay that finds the earliest date a patient would have been flagged. Assumption: this build is rules-only (no ML model), so the engine produces at most a Moderate tier and never High. Assumption: the 'Insufficient history' tier/state, evidence-against + leading-alternative explanation, and missing-evidence prompts are out of scope at this delivery scope; the engine in this build outputs only Moderate and Low tiers.

### US-007: Apply ASAS referral and SPARTAN rules to tier a patient

**Priority:** critical

> As a clinician reviewing a synthetic patient, I want a transparent rules engine that evaluates ASAS referral criteria and SPARTAN points and assigns a Moderate or Low tier with criteria met and unmet recorded, so that I get a trustworthy, explainable referral signal I can inspect.

| ID | Given | When | Then |
|---|---|---|---|
| AC-014 | a patient who meets ASAS/SPARTAN referral criteria | the engine runs | the tier is Moderate (never High) and the criteria met and unmet are recorded |
| AC-015 | a patient who does not meet the criteria and has sufficient reachable history | the engine runs | the tier is Low |
| AC-016 | the hero personas as fixtures | the engine's unit tests run | the published ASAS/SPARTAN criteria outcomes are reproduced for each persona |

### US-008: As-of flag-date replay showing the earliest flag date

**Priority:** high

> As a demo viewer or clinician, I want to run the rules engine as of any past date and see the earliest date the patient would have been flagged, so that I can see how much earlier the odyssey could have been shortened.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | a patient and a chosen as-of date | the engine runs for that date | only events dated before the as-of date are used |
| AC-018 | the replay run across the patient's history | it completes | it reports the earliest date on which the patient would have reached the Moderate tier |

## EPIC-004: Clinician case list and one-page case summary

A basic list of loaded synthetic patients and a one-page case summary with tier, top evidence, criteria met/unmet and suggested workup, with one-click drill-down from any evidence item to its source record. Assumption: a sortable/filterable worklist, feedback capture, referral packet export, clinician invite-to-case flow and auto re-scoring are out of scope at this delivery scope; for this build an invited patient's case simply appears in a basic list. Assumption: clinical logic and wording are built to the PRD/cited guidelines and will need rheumatologist sign-off before any real-world use.

### US-009: Clinician case list of loaded synthetic patients

**Priority:** high

> As a clinician, I want a basic list of the loaded synthetic patients showing each patient's current tier and a one-line reason, so that I can pick a patient and open their case.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | synthetic patients are loaded and tiered | I open the case list | each patient appears with their current tier (Moderate or Low) and a one-line reason |
| AC-020 | the case list | I select a patient | that patient's case summary opens |

### US-010: One-page clinician case summary

**Priority:** critical

> As a clinician, I want a one-page summary showing the risk tier, top evidence items, ASAS/SPARTAN criteria met and unmet, and a suggested workup, so that I can decide to test or refer within a short visit.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | a patient's case | I open the summary | it shows the risk tier (Moderate or Low), the top evidence items each with date and source, the criteria met and unmet, and a suggested workup |
| AC-022 | a case tiered Moderate | I view the summary | the suggested workup lists the relevant tests and referral for the tier |

### US-011: One-click drill-down from evidence to source record

**Priority:** high

> As a clinician, I want to open any evidence item in the summary or any event on the timeline to its underlying source record in one click, so that I can verify any item quickly.

| ID | Given | When | Then |
|---|---|---|---|
| AC-023 | an evidence item in the case summary | I click it | its underlying source record opens with its provenance shown |
| AC-024 | an event on the timeline | I click it | its underlying source record opens |

## EPIC-005: LLM-generated evidence-cited case narrative

Index each patient's evidence for retrieval, use a hosted frontier LLM (Anthropic Claude) with structured outputs to write the case narrative only from retrieved evidence, and run a citation verifier that rejects any uncited sentence. Assumption: the LLM needs an API key configured via the ANTHROPIC_API_KEY environment variable (value <your-anthropic-api-key>) and receives synthetic data only. Assumption: LLM-based clinical-note/imaging extraction (D-5) is deferred, so notes-only signals come from patient-reported data in the dataset rather than from clinical notes. Note: the patient-facing visit-prep narrative and banned-phrase check are out of scope for this lightweight build.

### US-012: Index patient evidence for retrieval

**Priority:** high

> As a system operator running the proof of concept, I want to index each patient's normalized events into a vector store (pgvector) keyed to that patient, so that the LLM retrieves only that patient's evidence when writing a summary.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | a patient's normalized events | indexing runs | each event is embedded and stored for retrieval keyed to that patient |
| AC-026 | a summary request for a patient | the retrieval step runs | only events belonging to that patient are returned as context |

### US-013: Generate a cited case narrative with Anthropic Claude

**Priority:** high

> As a clinician, I want the LLM to write the case narrative from retrieved synthetic evidence, with every sentence citing its source events, so that the summary reads clearly while staying traceable to the record.

| ID | Given | When | Then |
|---|---|---|---|
| AC-027 | retrieved evidence for a patient | the narrative is generated | every sentence cites one or more source event IDs that exist in that patient's record |
| AC-028 | the LLM integration | it runs | it uses the configured ANTHROPIC_API_KEY (value <your-anthropic-api-key>) and is sent synthetic data only |

### US-014: Citation verifier rejects any uncited sentence

**Priority:** critical

> As a clinician, I want an automated verifier that rejects any generated sentence not tied to a real source event, so that the summary can never present invented evidence.

| ID | Given | When | Then |
|---|---|---|---|
| AC-029 | a generated narrative containing a sentence with no valid citation to an existing event | the verifier runs | that sentence is rejected and not shown |
| AC-030 | a generated narrative in which every sentence cites a valid existing event | the verifier runs | the narrative is approved for display |
<!-- sdlc:auto:end epics -->
