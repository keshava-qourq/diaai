# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Load the fixed synthetic dataset v0.1 (FHIR R4 + CARIN claims), normalize coded items into one event table, and deduplicate record/claim overlaps while keeping both sources cited.

Assumptions: the synthetic dataset v0.1 (5,006 patients incl. 6 hero personas, FHIR R4 NDJSON + CSV) is a fixed input, consumed not regenerated; data-generation pipeline out of scope. All data is synthetic (IDs prefixed synth-); no real/PHI data handled. Data loads straight into DuckDB/Postgres with no HAPI FHIR server (simplified solo-MVP stack). Note: throughput/volume performance is not a tested acceptance criterion; load testing out of scope.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Present each synthetic patient's merged events on one filterable timeline with provenance tags, as a responsive web application.

Assumption: patient-reported ('You told us') events come from the loaded synthetic dataset; live patient symptom-intake capture is out of scope at this delivery scope. Note: patient-facing plain-language timeline, visit-prep sheet, and patient-side safety banner/banned-phrase wording are out of scope for this lightweight build.

**Related:** US-005, US-006

### EPIC-003 · approved · source: planning:EPIC-003

A transparent, unit-tested rules engine encoding ASAS referral criteria and SPARTAN points, plus an as-of replay to find the earliest flag date.

Assumption: this build is rules-only (no ML model), so the engine produces at most a Moderate tier and never High. Assumption: 'Insufficient history' tier/state, evidence-against + leading-alternative explanation, and missing-evidence prompts are out of scope at this delivery scope; engine outputs only Moderate and Low tiers.

**Related:** US-007, US-008

### EPIC-004 · approved · source: planning:EPIC-004

A basic list of loaded synthetic patients and a one-page case summary (tier, top evidence, criteria met/unmet, suggested workup) with one-click drill-down to source.

Assumption: a sortable/filterable worklist, feedback capture, referral packet export, clinician invite-to-case flow and auto re-scoring are out of scope at this delivery scope; an invited patient's case simply appears in a basic list. Assumption: clinical logic and wording are built to the PRD/cited guidelines and will need rheumatologist sign-off before any real-world use.

**Related:** US-009, US-010, US-011

### EPIC-005 · approved · source: planning:EPIC-005

Index each patient's evidence for retrieval, use Anthropic Claude to write the case narrative only from retrieved evidence, and run a citation verifier that rejects any uncited sentence.

Assumption: the LLM needs an API key configured via the ANTHROPIC_API_KEY environment variable (value <your-anthropic-api-key>) and receives synthetic data only. Assumption: LLM-based clinical-note/imaging extraction (D-5) is deferred, so notes-only signals come from patient-reported data in the dataset rather than from clinical notes. Note: the patient-facing visit-prep narrative and banned-phrase check are out of scope for this lightweight build.

**Related:** US-012, US-013, US-014
<!-- sdlc:auto:end narrative -->
