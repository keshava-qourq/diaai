# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

EPIC-001 Synthetic data ingestion and normalization

Capacity: 30 points · Committed: 26

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Load synthetic FHIR R4 patient records | 8 | backend-agent | — |
| ↳ US-001-T1 | Task | Implement FHIR resource parsers for each supported resource type | — | backend-agent | — |
| ↳ US-001-T2 | Task | Add schema validation and failure flagging | — | backend-agent | — |
| ↳ US-001-T3 | Task | Persist validated resources as events linked to patient | — | backend-agent | — |
| US-002 | Story | Load synthetic CARIN claims linked to patient and encounter | 5 | backend-agent | US-001 |
| US-003 | Story | Normalize codes into one common event table | 8 | backend-agent | US-001, US-002 |
| ↳ US-003-T1 | Task | Build code-system mapping tables for ICD-10/SNOMED/LOINC/RxNorm/CPT | — | backend-agent | — |
| ↳ US-003-T2 | Task | Implement unmapped-code flagging and coverage reporting | — | backend-agent | — |
| ↳ US-003-T3 | Task | Write normalized events into the common event table | — | backend-agent | — |
| US-004 | Story | Deduplicate record and claim overlaps with both sources cited | 5 | backend-agent | US-003 |

## Sprint 2: Sprint 2

EPIC-002 Unified evidence timeline + EPIC-003 axSpA referral rules engine and flag-date replay

Capacity: 30 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-005 | Story | Unified filterable timeline with provenance tags | 5 | frontend-agent | US-004 |
| US-007 | Story | Apply ASAS referral and SPARTAN rules to tier a patient | 8 | backend-agent | US-004 |
| ↳ US-007-T1 | Task | Implement ASAS referral criteria evaluation | — | backend-agent | — |
| ↳ US-007-T2 | Task | Implement SPARTAN points calculation | — | backend-agent | — |
| ↳ US-007-T3 | Task | Build hero-persona unit test fixtures | — | qa-agent | — |
| US-008 | Story | As-of flag-date replay showing the earliest flag date | 5 | backend-agent | US-007 |

## Sprint 3: Sprint 3

EPIC-004 Clinician case list and one-page case summary

Capacity: 30 points · Committed: 14

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-010 | Story | One-page clinician case summary | 8 | frontend-agent | US-007, US-004 |
| ↳ US-010-T1 | Task | Build case-summary aggregation endpoint | — | backend-agent | — |
| ↳ US-010-T2 | Task | Implement one-page case summary frontend view | — | frontend-agent | — |
| ↳ US-010-T3 | Task | Wire tier-specific suggested workup content | — | backend-agent | — |
| US-009 | Story | Clinician case list of loaded synthetic patients | 3 | frontend-agent | US-007 |
| US-011 | Story | One-click drill-down from evidence to source record | 3 | frontend-agent | US-010, US-005 |

## Sprint 4: Sprint 4

EPIC-005 LLM-generated evidence-cited case narrative

Capacity: 30 points · Committed: 15

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-012 | Story | Index patient evidence for retrieval | 5 | backend-agent | US-004 |
| US-013 | Story | Generate a cited case narrative with Anthropic Claude | 5 | integration-agent | US-012 |
| US-014 | Story | Citation verifier rejects any uncited sentence | 5 | backend-agent | US-013 |

## Sprint 5: Sprint 5

Non-functional requirements and validation

Capacity: 30 points · Committed: 3

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-006 | Story | Responsive web interface across desktop and mobile browsers | 3 | frontend-agent | US-005, US-010 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
