# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Load synthetic FHIR R4 patient records | US-001, US-001-T1, US-001-T2, US-001-T3 | 1 | GET /ingestion/report, POST /ingestion/run, db, event, ingestion, ingestion_report, patient, source_resource | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-002 | EPIC-001 | Load synthetic CARIN claims linked to patient and encounter | US-002 | 1 | GET /ingestion/report, POST /ingestion/run, event, ingestion, ingestion_report, source_resource | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-003 | EPIC-001 | Normalize codes into one common event table | US-003, US-003-T1, US-003-T2, US-003-T3 | 1 | GET /ingestion/report, POST /ingestion/run, db, event, event_source, ingestion, ingestion_report, source_resource | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-004 | EPIC-001 | Deduplicate record and claim overlaps with both sources cited | US-004 | 1 | db, event, event_source, ingestion | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-005 | EPIC-002 | Unified filterable timeline with provenance tags | US-005 | 2 | GET /patients/{id}/timeline, api, event, event_source, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-006 | EPIC-002 | Responsive web interface across desktop and mobile browsers | US-006 | 5 | web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-007 | EPIC-003 | Apply ASAS referral and SPARTAN rules to tier a patient | US-007, US-007-T1, US-007-T2, US-007-T3 | 2 | db, event, rules, tier_result | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-008 | EPIC-003 | As-of flag-date replay showing the earliest flag date | US-008 | 2 | POST /patients/{id}/rules/replay, event, rules, tier_result | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-009 | EPIC-004 | Clinician case list of loaded synthetic patients | US-009 | 3 | GET /patients, api, patient, tier_result, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-010 | EPIC-004 | One-page clinician case summary | US-010, US-010-T1, US-010-T2, US-010-T3 | 3 | GET /patients/{id}/case-summary, api, event, event_source, rules, tier_result, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-011 | EPIC-004 | One-click drill-down from evidence to source record | US-011 | 3 | GET /events/{id}/sources, api, event_source, source_resource, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-012 | EPIC-005 | Index patient evidence for retrieval | US-012 | 4 | db, event, event_embedding, retrieval | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-013 | EPIC-005 | Generate a cited case narrative with Anthropic Claude | US-013 | 4 | POST /patients/{id}/narrative:generate, event, event_embedding, narrative | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-014 | EPIC-005 | Citation verifier rejects any uncited sentence | US-014 | 4 | event, narrative | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
<!-- sdlc:auto:end matrix -->
