# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Load the fixed synthetic dataset v0.1 (FHIR R4 + CARIN claims), normalize coded items into one event table, and deduplicate overlapping record/claim events while preserving both-source citation.

Goal: ingest and normalize synthetic data so the timeline and rules engine read from one source of truth. Assumptions stated: dataset v0.1 (5,006 patients incl. 6 hero personas, FHIR R4 NDJSON + CSV) is a fixed input consumed, not regenerated; data-generation pipeline is out of scope; all data is synthetic (IDs prefixed synth-), no real/PHI data; loaded directly into DuckDB/Postgres with no HAPI FHIR server (simplified solo-MVP stack). Note: throughput/volume performance is explicitly not a tested acceptance criterion; load testing is out of scope.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Present each synthetic patient's merged events on one filterable timeline with provenance tags, delivered as a responsive web application.

Goal: a single filterable timeline view with provenance tagging, usable on desktop and mobile browsers. Assumption: patient-reported ('You told us') events come only from the loaded synthetic dataset; live patient symptom-intake capture is out of scope at this delivery scope. Note: the patient-facing plain-language timeline, visit-prep sheet, and patient-side safety banner/banned-phrase wording are out of scope for this lightweight build.

**Related:** US-005, US-006

### EPIC-003 · approved · source: planning:EPIC-003

A transparent, unit-tested rules engine encoding ASAS referral criteria and SPARTAN points, plus an as-of replay that finds the earliest date a patient would have been flagged.

Goal: deliver explainable, rules-only referral tiering and historical flag-date replay. Assumption: this build is rules-only (no ML model), so the engine produces at most a Moderate tier and never High. Assumption: the 'Insufficient history' tier/state, evidence-against + leading-alternative explanation, and missing-evidence prompts are out of scope at this delivery scope; engine outputs only Moderate and Low tiers.

**Related:** US-007, US-008

### EPIC-004 · approved · source: planning:EPIC-004

A basic list of loaded synthetic patients and a one-page case summary with tier, top evidence, criteria met/unmet, and suggested workup, with one-click drill-down from any evidence item to its source record.

Goal: give clinicians a case list and a one-page, decision-ready case summary with source traceability. Assumption: a sortable/filterable worklist, feedback capture, referral packet export, clinician invite-to-case flow, and auto re-scoring are out of scope at this delivery scope; an invited patient's case simply appears in a basic list. Assumption: clinical logic and wording are built to the PRD/cited guidelines and will need rheumatologist sign-off before any real-world use.

**Related:** US-009, US-010, US-011

### EPIC-005 · approved · source: planning:EPIC-005

Index each patient's evidence for retrieval, use a hosted frontier LLM (Anthropic Claude) with structured outputs to write the case narrative only from retrieved evidence, and run a citation verifier that rejects any uncited sentence.

Goal: produce an evidence-grounded case narrative with automated citation enforcement. Assumption: the LLM needs an API key configured via the ANTHROPIC_API_KEY environment variable (value <your-anthropic-api-key>) and receives synthetic data only. Assumption: LLM-based clinical-note/imaging extraction (D-5) is deferred, so notes-only signals come from patient-reported data rather than clinical notes. Note: the patient-facing visit-prep narrative and banned-phrase check are out of scope for this lightweight build.

**Related:** US-012, US-013, US-014

### SPRINT-1 · approved · source: plan:SPRINT-1

Sprint 1 targets EPIC-001 (synthetic data ingestion and normalization) with a capacity of 30 points.

Plan v1, approved. Goal: EPIC-001 Synthetic data ingestion and normalization. Capacity: 30. Item/task breakdown is attached word for word in the plan document.

**Related:** EPIC-001

### SPRINT-2 · approved · source: plan:SPRINT-2

Sprint 2 combines EPIC-002 (unified evidence timeline) and EPIC-003 (axSpA referral rules engine and flag-date replay) with a capacity of 30 points.

Plan v1, approved. Goal: EPIC-002 Unified evidence timeline + EPIC-003 axSpA referral rules engine and flag-date replay. Capacity: 30. Item/task breakdown is attached word for word in the plan document.

**Related:** EPIC-002, EPIC-003

### SPRINT-3 · approved · source: plan:SPRINT-3

Sprint 3 targets EPIC-004 (clinician case list and one-page case summary) with a capacity of 30 points.

Plan v1, approved. Goal: EPIC-004 Clinician case list and one-page case summary. Capacity: 30. Item/task breakdown is attached word for word in the plan document.

**Related:** EPIC-004

### SPRINT-4 · approved · source: plan:SPRINT-4

Sprint 4 targets EPIC-005 (LLM-generated evidence-cited case narrative) with a capacity of 30 points.

Plan v1, approved. Goal: EPIC-005 LLM-generated evidence-cited case narrative. Capacity: 30. Item/task breakdown is attached word for word in the plan document.

**Related:** EPIC-005

### SPRINT-5 · approved · source: plan:SPRINT-5

Sprint 5 is reserved for non-functional requirements and validation, with a capacity of 30 points; no epic is named as its goal.

Plan v1, approved. Goal: Non-functional requirements and validation. Capacity: 30. No specific epic or item is listed against this sprint in the provided plan input.
<!-- sdlc:auto:end narrative -->
