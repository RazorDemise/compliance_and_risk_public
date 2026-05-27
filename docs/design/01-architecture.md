# Architecture and Component Responsibilities

Architecture diagram and component responsibilities.

Layer diagram: [Compliance.drawio](../Compliance.drawio). Flow detail: mermaid below and [02-data-flow.md](02-data-flow.md).

## Grouped architecture

The platform splits into six pipeline layers and three cross-cutting services. Async queues keep crawl spikes and slow AI jobs from blocking the rest of the pipeline.

```mermaid
flowchart LR
  subgraph control [ControlPlane]
    SourceRegistry[Source Registry]
    Scheduler[Scheduler]
  end

  subgraph ingest [IngestionLayer]
    Discovery[Discovery]
    Fetcher[Fetcher]
    FetchQueue[(Fetch Queue)]
  end

  subgraph storage [StorageLayer]
    RawStore[(Raw Object Store)]
    MetaDB[(Metadata DB)]
  end

  subgraph process [ProcessingLayer]
    Parser[Parser Normalizer]
    Dedupe[Dedupe Versioning]
    ProcessQueue[(Process Queue)]
  end

  subgraph intel [IntelligenceLayer]
    AI[AI Enrichment Pipeline]
    Validate[Validation Gate]
    ReviewQueue[(Review Queue)]
  end

  subgraph publish [PublishingLayer]
    Review[Human Review UI]
    Output[(Structured Output Store)]
    API[API and Events]
    Downstream[Downstream Systems]
  end

  SourceRegistry --> Scheduler --> Discovery
  Discovery --> FetchQueue --> Fetcher --> RawStore
  Fetcher --> MetaDB
  RawStore --> ProcessQueue --> Parser --> Dedupe --> AI --> Validate
  Validate -->|pass| Output --> API --> Downstream
  Validate -->|fail or low confidence| ReviewQueue --> Review --> Validate
```

### Layer summary

| Layer | Components | Purpose |
|---|---|---|
| Control Plane | Source Registry, Scheduler | Config-driven ingestion; no hardcoded crawls |
| Ingestion Layer | Discovery, Fetcher, Fetch Queue | Find and politely fetch new or changed content |
| Storage Layer | Raw Object Store, Metadata DB | Immutable originals plus queryable lineage |
| Processing Layer | Parser, Dedupe/Versioning, Process Queue | Clean text, skip waste, track document versions |
| Intelligence Layer | AI pipeline, Validation Gate, Review Queue | Extract meaning with guardrails |
| Publishing Layer | Review UI, Output Store, API/Events | Trusted handoff to downstream systems |
| Cross-cutting | Observability, Security/Compliance, Ops Console | Spans all layers |

### Async queues

| Queue | Producer | Consumer | Purpose |
|---|---|---|---|
| Fetch Queue | Discovery | Fetcher | Decouple discovery from download; per-domain rate limiting |
| Process Queue | Fetcher | Parser worker | Decouple fetch from parse; handle PDF backlogs |
| Enrich Queue | Dedupe | AI worker | Skip duplicates before LLM calls; batch low-priority |
| Review Queue | Validation Gate | Human Review UI | Hold items pending analyst action |
| DLQ (per queue) | Any worker | Ops Console | Dead-letter failed jobs after max retries |

### Storage split

| Store | Type | Holds |
|---|---|---|
| Raw Object Store | Object storage (S3-compatible) | Immutable HTML, PDFs, attachments, snapshots |
| Metadata DB | Relational DB | Sources, jobs, versions, enrichment runs, audit events |
| Structured Output Store | Document DB or object + index | Published JSON payloads with provenance |

## Communication patterns

| From | To | Mechanism |
|---|---|---|
| Scheduler | Discovery | Cron / workflow trigger (reads Source Registry) |
| Discovery | Fetcher | Fetch Queue (`fetch.jobs`) |
| Fetcher | Storage | Object store PUT + Metadata DB insert |
| Fetcher | Parser | Process Queue (`process.jobs`) |
| Parser | Dedupe | In-process or continuation on Process Queue |
| Dedupe | AI | Enrich Queue (`enrich.jobs`); skip if duplicate |
| AI | Validation | EnrichmentRun record in Metadata DB |
| Validation | Review / Output | Review Queue or publish path |
| Human Review | Validation | Updated enrichment payload → re-validate |
| All workers | Observability | Structured logs, metrics, distributed traces |
| Ops Console | Any stage | Replay API re-enqueues from RawArtifact or ParsedDocument |

## Component responsibilities

Each component follows: **Responsibility → Inputs/Outputs → Communication → Failure ownership**. Detailed specifications: [../components/](../components/).

---

### Source Registry

**Responsibility:** Master catalog of every regulatory source: crawl policy, priority, parser rules, and health status.

**Inputs / outputs:** Ops/admin config in → source records out to Scheduler and Discovery.

**Communicates via:** Metadata DB (`sources` table); read by Scheduler, Discovery, Fetcher, Ops dashboards.

**Failure ownership:** Config validation errors block at write time; stale source status updated by Discovery/Fetcher health checks.

[Component specification →](../components/source-registry.md)

---

### Scheduler

**Responsibility:** Triggers discovery runs per source based on crawl frequency, priority, and backfill flags.

**Inputs / outputs:** Source Registry records in → discovery trigger events out.

**Communicates via:** Workflow engine or cron; emits triggers to Discovery workers.

**Failure ownership:** Missed schedules detected by staleness alerts; retries on next interval.

---

### Discovery

**Responsibility:** Continuously scans configured sources and identifies new or changed content so only relevant items are fetched.

**Inputs / outputs:** Source config + last-seen state in → FetchJob messages out.

**Communicates via:** Fetch Queue; reads/writes crawl state in Metadata DB.

**Failure ownership:** Discovery worker retries; persistent source failures mark source `stale` or `blocked`.

[Component specification →](../components/discovery.md)

---

### Fetcher

**Responsibility:** Politely downloads raw regulatory content with rate limits, robots.txt compliance, and safe retries.

**Inputs / outputs:** FetchJob in → RawArtifact in object store + CrawlEvent in Metadata DB out.

**Communicates via:** Fetch Queue (consume), Raw Object Store (write), Process Queue (produce).

**Failure ownership:** Exponential backoff retries; circuit breaker per domain; DLQ after max attempts.

[Component specification →](../components/fetcher.md)

---

### Raw Object Store

**Responsibility:** Immutable store of original fetched content for audit, replay, and reprocessing.

**Inputs / outputs:** Raw bytes in → storage URI + content hash out.

**Communicates via:** Object storage API; referenced by Metadata DB and all downstream stages.

**Failure ownership:** Storage layer SLA; write failures retry; versioning prevents overwrite.

[Component specification →](../components/raw-artifact-store.md)

---

### Metadata DB

**Responsibility:** Queryable records for sources, jobs, document versions, enrichment runs, review decisions, and audit trail.

**Inputs / outputs:** Worker writes at each stage; Ops Console and API read for inspection and replay.

**Communicates via:** SQL/ORM from all workers; indexed for source health and document lineage queries.

**Failure ownership:** DB replication and backup; transactional writes for job state transitions.

---

### Parser / Normalizer

**Responsibility:** Converts raw files into clean text and metadata with layout offsets for evidence grounding.

**Inputs / outputs:** RawArtifact reference in → ParsedDocument out.

**Communicates via:** Process Queue (consume); Metadata DB + text blob in object store (write).

**Failure ownership:** Parse failures quarantined; Ops can replay with alternate parser strategy from Source Registry.

[Component specification →](../components/parser-normalizer.md)

---

### Dedupe / Versioning

**Responsibility:** Detects exact duplicates, near-duplicates, and document changes; maintains version lineage.

**Inputs / outputs:** ParsedDocument in → DocumentVersion out (or skip signal).

**Communicates via:** Metadata DB (`document_versions`); Enrich Queue only for non-duplicate versions.

**Failure ownership:** Hash collisions rare; near-dup false positives route to human review rather than auto-skip.

[Component specification →](../components/dedupe-versioning.md)

---

### AI Enrichment Pipeline

**Responsibility:** Staged LLM extraction: classify, summarize, extract obligations/dates/entities, attach evidence spans.

**Inputs / outputs:** DocumentVersion + parsed text in → EnrichmentRun + EvidenceSpans out.

**Communicates via:** Enrich Queue (consume); Metadata DB (write); see [04-ai-design.md](04-ai-design.md).

**Failure ownership:** Model timeouts retry; model outage queues jobs (no data loss); cost caps per source priority.

[Component specification →](../components/ai-enrichment.md)

---

### Validation Gate

**Responsibility:** Schema check, confidence thresholds, and business rules before any output reaches downstream.

**Inputs / outputs:** EnrichmentRun in → pass (publish path) or fail (review/quarantine) out.

**Communicates via:** Metadata DB status update; Review Queue or Structured Output Store.

**Failure ownership:** Schema failures quarantined with ops alert; never silently passes bad data.

[Component specification →](../components/validation-gate.md)

---

### Human Review UI

**Responsibility:** Analyst review for low-confidence or high-impact outputs; captures approve/edit/reject decisions.

**Inputs / outputs:** Review Queue items in → ReviewDecision out → re-validation.

**Communicates via:** Review Queue (consume); Metadata DB (`review_decisions`); feedback to AI evaluation set.

**Failure ownership:** Review backlog monitored; SLA alerts for high-priority jurisdictions.

[Component specification →](../components/human-review.md)

---

### Structured Output Store / API / Events

**Responsibility:** Publishes validated, traceable JSON payloads and events for downstream consumers.

**Inputs / outputs:** Validated RegulatoryIntelligenceDocument in → API responses and webhook events out.

**Communicates via:** REST/GraphQL API; event bus (`DocumentPublished`); Structured Output Store.

**Failure ownership:** Publish is idempotent; downstream delivery retries with at-least-once semantics.

[Component specification →](../components/structured-output.md)

---

### Cross-cutting: Observability

**Responsibility:** Logs, metrics, traces, data quality checks, AI quality measurements, source-level health.

**Spans:** All workers emit structured logs with correlation IDs; dashboards for queue depth, fetch errors, AI cost, validation pass rate.

---

### Cross-cutting: Security / Compliance

**Responsibility:** Secrets management, least-privilege access, retention policies, robots.txt audit, jurisdictional access controls.

**Spans:** IAM per worker; encrypted object storage; audit log retention; no PII in public-source pipeline.

---

### Cross-cutting: Ops Console

**Responsibility:** Monitoring dashboards, replay, quarantine inspection, manual reprocessing, backfill triggers.

**Communicates via:** Replay API → re-enqueue to Process or Enrich Queue from stored artifacts.

See [05-operations-and-roadmap.md](05-operations-and-roadmap.md).
