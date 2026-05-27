# Data Model

Core entities of captured content, relationships, and audit fields.

Every AI-generated field must be traceable to source content, model/prompt version, processing time, and confidence or review status.

## Entity relationship diagram

```mermaid
erDiagram
  Source ||--o{ FetchJob : schedules
  FetchJob ||--|| RawArtifact : produces
  RawArtifact ||--|| ParsedDocument : parsed_into
  ParsedDocument ||--o{ DocumentVersion : versioned_as
  DocumentVersion ||--o{ EnrichmentRun : enriched_by
  EnrichmentRun ||--o{ EvidenceSpan : grounds
  EnrichmentRun ||--o| ReviewDecision : may_require
  DocumentVersion ||--o| RegulatoryIntelligenceDocument : publishes_as
  RegulatoryIntelligenceDocument ||--o{ ProcessingEvent : audit_trail
  Source ||--o{ ProcessingEvent : emits
```

## Entity definitions

### Source

Master record for a monitored regulator or feed.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `regulator_name` | string | e.g. FCA, SEC, BaFin |
| `jurisdiction` | string | e.g. UK, US, DE |
| `source_types` | string[] | html, pdf, rss, sitemap, api |
| `crawl_policy` | JSON | frequency, URL patterns, seed URIs |
| `priority` | enum | high, medium, low |
| `parser_strategy` | string | Parser profile or ruleset ID |
| `rate_limit_rpm` | int | Requests per minute per domain |
| `robots_policy` | enum | obey, ignore_with_approval |
| `owner` | string | Team or analyst owner |
| `status` | enum | healthy, stale, blocked |
| `last_successful_crawl_at` | timestamp | For staleness alerts |

---

### FetchJob

Unit of work to download a single URL.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `source_id` | UUID | FK → Source |
| `url` | string | Target URL |
| `idempotency_key` | string | `source_id:url:etag_or_hash` |
| `status` | enum | pending, in_progress, succeeded, failed, dlq |
| `attempts` | int | Retry count |
| `discovered_at` | timestamp | When Discovery enqueued |
| `completed_at` | timestamp | When fetch finished |

---

### RawArtifact

Immutable original fetched content.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `fetch_job_id` | UUID | FK → FetchJob |
| `source_id` | UUID | FK → Source |
| `storage_uri` | string | Object store path |
| `content_type` | string | MIME type |
| `content_hash` | string | SHA-256 of raw bytes |
| `content_length` | int | Bytes |
| `fetched_at` | timestamp | Fetch completion time |
| `http_headers` | JSON | ETag, Last-Modified, etc. |
| `immutable` | bool | Always true; no in-place updates |

---

### ParsedDocument

Extracted text and metadata from a RawArtifact.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `artifact_id` | UUID | FK → RawArtifact |
| `extracted_text_uri` | string | Object store path to normalized text |
| `title` | string | Extracted or inferred title |
| `language` | string | ISO 639-1 |
| `published_date` | date | Source-published date if found |
| `source_url` | string | Canonical URL |
| `parser_version` | string | Parser ruleset used |
| `parsed_at` | timestamp | Parse completion time |
| `text_offsets` | JSON | Section/paragraph boundaries for evidence |

---

### DocumentVersion

Logical document identity with version lineage.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `document_id` | UUID | Stable ID across versions (same URL/topic) |
| `parsed_document_id` | UUID | FK → ParsedDocument |
| `version_number` | int | Monotonic per document_id |
| `prior_version_id` | UUID | FK → DocumentVersion (nullable) |
| `change_type` | enum | new, updated, duplicate |
| `content_hash` | string | Hash of normalized text |
| `created_at` | timestamp | Version creation time |

---

### EnrichmentRun

One AI processing execution against a DocumentVersion.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `version_id` | UUID | FK → DocumentVersion |
| `model_id` | string | Model identifier (not vendor-specific) |
| `prompt_version` | string | Versioned prompt template set |
| `pipeline_stages` | JSON | Stages executed: classify, summarize, extract, ground |
| `status` | enum | pending, succeeded, failed |
| `confidence_aggregate` | float | 0.0–1.0 overall score |
| `field_confidences` | JSON | Per-field confidence map |
| `output_payload` | JSON | Structured extraction result (pre-validation) |
| `created_at` | timestamp | Run start |
| `completed_at` | timestamp | Run end |

---

### EvidenceSpan

Grounding link from an AI field to source text.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `enrichment_run_id` | UUID | FK → EnrichmentRun |
| `field_name` | string | e.g. `obligations[0].text` |
| `quote_text` | string | Verbatim excerpt |
| `start_offset` | int | Char offset in ParsedDocument text |
| `end_offset` | int | Char offset end |
| `artifact_uri` | string | Link to RawArtifact for audit |
| `confidence` | float | Span match confidence |

---

### ReviewDecision

Human analyst action on an enrichment result.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `enrichment_run_id` | UUID | FK → EnrichmentRun |
| `reviewer_id` | string | Analyst identity |
| `action` | enum | approve, edit, reject |
| `corrections` | JSON | Field-level edits (if action=edit) |
| `notes` | string | Reviewer comments |
| `reviewed_at` | timestamp | Decision time |

---

### RegulatoryIntelligenceDocument

Published structured output for downstream consumption.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `version_id` | UUID | FK → DocumentVersion |
| `enrichment_run_id` | UUID | FK → EnrichmentRun (final approved) |
| `review_decision_id` | UUID | FK → ReviewDecision (nullable if auto-published) |
| `json_payload` | JSON | Full downstream payload (see example below) |
| `review_status` | enum | auto_approved, human_approved, rejected |
| `published_at` | timestamp | Publication time |
| `published_by` | string | system or reviewer_id |

---

### ProcessingEvent

Append-only audit log for any entity transition.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `entity_type` | string | Source, FetchJob, RawArtifact, etc. |
| `entity_id` | UUID | FK to entity |
| `stage` | string | discovery, fetch, parse, dedupe, enrich, validate, publish |
| `outcome` | enum | started, succeeded, failed, skipped |
| `details` | JSON | Error message, skip reason, etc. |
| `correlation_id` | string | Trace across pipeline |
| `timestamp` | timestamp | Event time |

## Example downstream JSON payload

```json
{
  "document_id": "doc-8f3a2b1c",
  "version_id": "ver-001",
  "version_number": 1,
  "classification": {
    "type": "enforcement_notice",
    "confidence": 0.94
  },
  "summary": {
    "text": "FCA fines firm X for AML control failures effective immediately.",
    "confidence": 0.91
  },
  "obligations": [
    {
      "text": "Firm X must appoint a skilled person within 30 days.",
      "effective_date": "2026-05-27",
      "confidence": 0.88
    }
  ],
  "effective_dates": [
    { "date": "2026-05-27", "label": "notice_date", "confidence": 0.96 }
  ],
  "impacted_entities": [
    { "name": "Firm X Ltd", "type": "regulated_firm", "confidence": 0.97 }
  ],
  "evidence": [
    {
      "field": "obligations[0].text",
      "quote": "The firm must appoint a skilled person within 30 days of this notice.",
      "start_offset": 1240,
      "end_offset": 1310,
      "artifact_uri": "s3://raw/fca/2026/05/notice-abc.pdf"
    }
  ],
  "provenance": {
    "source_id": "fca-uk",
    "source_url": "https://www.fca.org.uk/.../notice-abc.pdf",
    "jurisdiction": "UK",
    "artifact_uri": "s3://raw/fca/2026/05/notice-abc.pdf",
    "content_hash": "sha256:abc123...",
    "fetched_at": "2026-05-27T10:15:00Z",
    "model_id": "extract-v2",
    "prompt_version": "2026.05.1",
    "enrichment_run_id": "enr-7d4e",
    "review_status": "auto_approved",
    "published_at": "2026-05-27T10:45:00Z"
  }
}
```

## Lineage query example

To answer "why was this obligation published?":

1. Start at `RegulatoryIntelligenceDocument.json_payload.obligations[0]`
2. Follow `evidence[0]` → `artifact_uri` + offsets in ParsedDocument
3. Follow `provenance.enrichment_run_id` → EnrichmentRun (model, prompt, confidences)
4. Follow `provenance.artifact_uri` → RawArtifact (immutable original PDF)
5. Read `ProcessingEvent` chain by `correlation_id` for full pipeline history
