# Data Model

<!-- sdlc:auto:start entities -->
### patient

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | varchar | True | — | False |
| synth_identifier | varchar | False | — | False |
| sex | varchar | False | — | True |
| birth_date | date | False | — | True |
| is_hero_persona | boolean | False | — | False |

### source_resource

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| patient_id | varchar | False | patient.id | True |
| resource_type | varchar | False | — | False |
| source_system | varchar | False | — | False |
| encounter_ref | varchar | False | — | True |
| raw_json | jsonb | False | — | False |
| validation_status | varchar | False | — | False |
| is_unlinked | boolean | False | — | False |
| resource_date | date | False | — | True |

### event

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| patient_id | varchar | False | patient.id | False |
| concept_code | varchar | False | — | True |
| concept_display | varchar | False | — | True |
| source_code_system | varchar | False | — | False |
| source_code | varchar | False | — | False |
| event_date | date | False | — | False |
| provenance | varchar | False | — | False |
| specialty | varchar | False | — | True |
| body_system | varchar | False | — | True |
| is_merged | boolean | False | — | False |
| is_unmapped | boolean | False | — | False |

### event_source

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| event_id | uuid | False | event.id | False |
| source_resource_id | uuid | False | source_resource.id | False |
| citation_label | varchar | False | — | True |

### event_embedding

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| event_id | uuid | False | event.id | False |
| patient_id | varchar | False | patient.id | False |
| content | text | False | — | False |
| embedding | vector(384) | False | — | False |

### tier_result

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| patient_id | varchar | False | patient.id | False |
| as_of_date | date | False | — | False |
| tier | varchar | False | — | False |
| one_line_reason | varchar | False | — | False |
| criteria_met | jsonb | False | — | False |
| criteria_unmet | jsonb | False | — | False |
| suggested_workup | jsonb | False | — | True |
| earliest_flag_date | date | False | — | True |
| rules_version | varchar | False | — | False |
| data_version | varchar | False | — | False |
| created_at | timestamptz | False | — | False |

### narrative

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| patient_id | varchar | False | patient.id | False |
| tier_result_id | uuid | False | tier_result.id | True |
| content | text | False | — | False |
| citations | jsonb | False | — | False |
| rejected_sentences | jsonb | False | — | True |
| verified | boolean | False | — | False |
| llm_model | varchar | False | — | False |
| created_at | timestamptz | False | — | False |

### ingestion_report

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| run_id | varchar | False | — | False |
| dataset_version | varchar | False | — | False |
| resources_loaded | integer | False | — | False |
| validation_failures | jsonb | False | — | False |
| unlinked_claims | jsonb | False | — | False |
| unmapped_codes | jsonb | False | — | False |
| mapping_coverage | float | False | — | False |
| created_at | timestamptz | False | — | False |

### app_user

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | varchar | False | — | False |
| role | varchar | False | — | False |
| password_hash | varchar | False | — | False |
| is_active | boolean | False | — | False |

### session

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | app_user.id | False |
| token | varchar | False | — | False |
| created_at | timestamptz | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked | boolean | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| patient | source_resource | one-to-many |
| patient | event | one-to-many |
| event | event_source | one-to-many |
| source_resource | event_source | one-to-many |
| event | event_embedding | one-to-one |
| patient | tier_result | one-to-many |
| patient | narrative | one-to-many |
| tier_result | narrative | one-to-many |
| app_user | session | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  patient {
    varchar id PK
    varchar synth_identifier
    varchar sex
    date birth_date
    boolean is_hero_persona
  }
  source_resource {
    uuid id PK
    varchar patient_id FK
    varchar resource_type
    varchar source_system
    varchar encounter_ref
    jsonb raw_json
    varchar validation_status
    boolean is_unlinked
    date resource_date
  }
  event {
    uuid id PK
    varchar patient_id FK
    varchar concept_code
    varchar concept_display
    varchar source_code_system
    varchar source_code
    date event_date
    varchar provenance
    varchar specialty
    varchar body_system
    boolean is_merged
    boolean is_unmapped
  }
  event_source {
    uuid id PK
    uuid event_id FK
    uuid source_resource_id FK
    varchar citation_label
  }
  event_embedding {
    uuid id PK
    uuid event_id FK
    varchar patient_id FK
    text content
    vector_384_ embedding
  }
  tier_result {
    uuid id PK
    varchar patient_id FK
    date as_of_date
    varchar tier
    varchar one_line_reason
    jsonb criteria_met
    jsonb criteria_unmet
    jsonb suggested_workup
    date earliest_flag_date
    varchar rules_version
    varchar data_version
    timestamptz created_at
  }
  narrative {
    uuid id PK
    varchar patient_id FK
    uuid tier_result_id FK
    text content
    jsonb citations
    jsonb rejected_sentences
    boolean verified
    varchar llm_model
    timestamptz created_at
  }
  ingestion_report {
    uuid id PK
    varchar run_id
    varchar dataset_version
    integer resources_loaded
    jsonb validation_failures
    jsonb unlinked_claims
    jsonb unmapped_codes
    float mapping_coverage
    timestamptz created_at
  }
  app_user {
    uuid id PK
    varchar email
    varchar role
    varchar password_hash
    boolean is_active
  }
  session {
    uuid id PK
    uuid user_id FK
    varchar token
    timestamptz created_at
    timestamptz expires_at
    boolean revoked
  }
  patient ||--o{ source_resource : "one-to-many"
  patient ||--o{ event : "one-to-many"
  event ||--o{ event_source : "one-to-many"
  source_resource ||--o{ event_source : "one-to-many"
  event ||--|| event_embedding : "one-to-one"
  patient ||--o{ tier_result : "one-to-many"
  patient ||--o{ narrative : "one-to-many"
  tier_result ||--o{ narrative : "one-to-many"
  app_user ||--o{ session : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
