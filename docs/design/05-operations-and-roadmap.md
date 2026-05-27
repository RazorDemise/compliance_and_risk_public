# Operations Plan and Roadmap

Reliability and operations, trade-offs, and phased roadmap.

See also: [01-architecture.md](01-architecture.md) for Ops Console role, [02-data-flow.md](02-data-flow.md) for failure/retry flows.

## Reliability design

### Core patterns

| Pattern | Application |
|---|---|
| Idempotent jobs | Idempotency keys at every queue boundary |
| At-least-once delivery | Queues with deduplicating consumers |
| Exponential backoff | Fetch and AI retries (3 attempts default) |
| Dead-letter queues | Per-queue DLQ after max retries |
| Circuit breakers | Per-domain fetch breaker; per-model AI breaker |
| Outbox pattern | Publish events reliably after DB commit |
| Immutable artifacts | Raw storage never overwritten; replay from URI |

### Failure ownership

| Component | Retries | DLQ | Alert |
|---|---|---|---|
| Discovery | Next schedule | N/A | Source stale > 2x crawl interval |
| Fetcher | 3x backoff | Yes | DLQ depth > threshold |
| Parser | 1x (alt strategy) | Yes | Quarantine rate spike |
| Dedupe | 3x | Yes | DB connectivity |
| AI Enrichment | 2x | Yes | Model outage, cost anomaly |
| Validation | No auto-retry | Quarantine | Schema fail rate spike |
| Publish | Event retry | Outbox hold | Downstream delivery fail |

## Replay and reprocessing

Ops Console exposes replay actions without re-fetching source websites:

| Replay type | From | Re-enqueues to | Use case |
|---|---|---|---|
| Re-parse | RawArtifact | Process Queue | Parser upgrade |
| Re-enrich | ParsedDocument | Enrich Queue | Prompt/model change |
| Re-validate | EnrichmentRun | Validation Gate | Threshold tuning |
| Re-fetch | FetchJob | Fetch Queue | Transient fetch failure recovery |
| Full replay | RawArtifact | Process → Enrich → Validate | End-to-end after bug fix |

Replay creates new ProcessingEvent records with `correlation_id` linking to the original run. Published documents are versioned; replay does not overwrite downstream consumers without a new `version_id`.

## Backfill

- Source Registry flag: `backfill_requested=true`
- Scheduler enqueues low-priority Discovery run with extended URL depth
- Backfill jobs use separate queue priority tier to avoid starving live discovery
- Progress tracked in Metadata DB; ops dashboard shows % complete

## Monitoring and alerting

### Dashboards

| Dashboard | Key metrics |
|---|---|
| Source health | Per-source last success, error rate, staleness |
| Ingestion | Fetch Queue depth, fetch latency p95, robots blocks |
| Processing | Parse success rate, quarantine count, dedupe skip rate |
| AI | Enrich Queue depth, tokens/doc, cost/day, confidence distribution |
| Quality | Validation pass rate, auto-publish %, human review backlog |
| Publishing | Publish latency, event delivery success |

### Alerts

| Alert | Condition | Severity |
|---|---|---|
| Stale high-priority source | No success in 2x crawl interval | High |
| DLQ growth | DLQ depth > 100 or growing >10/min | High |
| Fetch circuit open | Domain breaker open > 30 min | Medium |
| Confidence drop | 7-day avg aggregate confidence ↓ 10% | Medium |
| Review backlog | High-priority items unreviewed > 4 hours | High |
| AI cost anomaly | Daily cost > 2x 7-day average | Medium |
| Publish failure | Outbox undelivered > 15 min | High |

### Observability stack

- **Logs:** Structured JSON with `correlation_id`, `source_id`, `stage`
- **Metrics:** Prometheus-style counters/histograms per stage
- **Traces:** OpenTelemetry across queue → worker → DB → object store
- **Data quality:** Scheduled checks on schema conformance and evidence coverage

## Runbooks

### Source blocked by robots.txt

1. Check FetchJob error in Metadata DB
2. Verify robots.txt change on regulator site
3. If legitimate block: mark source `blocked`; notify owner
4. If misconfiguration: update Source Registry `robots_policy` with approval audit trail

### PDF parse failure

1. Inspect RawArtifact in object store
2. Retry with alternate `parser_strategy` from Source Registry
3. If still failing: quarantine; manual text extraction or vendor parser
4. Do not enqueue to AI with empty text

### Model outage

1. AI circuit breaker opens; Enrich Queue depth grows
2. Pause consumers (queue-and-hold); alert ops
3. On recovery: resume consumers; no duplicate publishes (idempotency keys)
4. SLA: processing delayed, not lost

### Validation quarantine spike

1. Check recent prompt_version deployment
2. Compare schema fail rate by field
3. Roll back prompt version if regression confirmed
4. Replay affected ParsedDocuments through Enrich Queue

## Deployment

- **Workers:** Stateless; deploy rolling updates per queue consumer group
- **Prompt versions:** Config deploy separate from code; instant rollback via version pointer
- **Database migrations:** Backward-compatible; expand-contract pattern
- **Feature flags:** Auto-publish thresholds per jurisdiction; gradual rollout

## Roadmap

### Phase 1: Ingestion and audit trail

**Build:**

- Source Registry + Scheduler
- Discovery (RSS + sitemap)
- Fetcher with rate limiting and robots.txt
- Raw Object Store + Metadata DB
- Parser (HTML + PDF basic)
- AI: classify + summarize only
- Manual publish via Ops Console

**Defer:** Near-duplicate detection, auto-publish, event bus, full extraction

**Why:** Validates end-to-end fetch → parse → store → audit before investing in AI trust controls.

---

### Phase 2: Evidence-backed structured output

**Build:**

- Dedupe and versioning
- Full AI pipeline (extract + evidence grounding)
- Validation Gate with schema and confidence
- Human Review UI
- API publish + DocumentPublished events
- DLQs, replay API, source health dashboards

**Defer:** Auto-publish for high-confidence, multi-model routing, fine-tuning

**Why:** Downstream consumers need evidence-backed JSON and human review before trusting obligations.

---

### Phase 3: Automated publication and scale

**Build:**

- Auto-publish for high-confidence + high-evidence items
- Reviewer feedback loop → prompt tuning pipeline
- Advanced observability (AI quality regression gates)
- Backfill automation
- Near-duplicate detection

**Defer:** Sub-minute real-time latency, multi-tenant jurisdictional isolation

**Why:** Reduce manual review load once metrics prove precision; optimize cost with caching and batching.

## Trade-offs

### Batch vs streaming

| Choice | Rationale |
|---|---|
| **Batch (chosen)** | Hourly discovery fits freshness SLA (hours); simpler retries and idempotency |
| Streaming | Deferred; marginal gain for this SLA does not justify the complexity |

### Precision vs throughput

| Choice | Rationale |
|---|---|
| **Precision (chosen)** | Compliance domain: false obligation worse than delayed notice |
| Higher throughput | Acceptable via parallel workers and skip-on-duplicate, not lower quality bar |

### Build vs buy crawl infrastructure

| Choice | Rationale |
|---|---|
| **Build core, buy parsers optionally** | Discovery/fetch are domain-specific (robots, jurisdiction policies); PDF parsing may use specialized library |
| Full managed crawl SaaS | Less control over audit trail and polite-fetch behavior |

### Auto-publish vs always review

| Choice | Rationale |
|---|---|
| **Human review first (Phase 2)** | Establish publication quality baseline; grow golden set from analyst corrections |
| **Auto-publish (Phase 3)** | Enable when golden-set metrics meet threshold per jurisdiction |

### Single model vs multi-model routing

| Choice | Rationale |
|---|---|
| **Single primary model (Phase 2)** | Simpler evaluation and audit trail |
| **Multi-model routing (Phase 3)** | Route classification to smaller models and extraction to larger models for cost optimization |

## Delivery sequencing summary

```mermaid
gantt
  title Delivery phases
  dateFormat YYYY-MM
  section Phase 1
    Ingestion pipeline           :2026-06, 2M
    Basic AI classify/summarize  :2026-07, 1M
  section Phase 2
    Dedupe and full extraction   :2026-08, 2M
    Validation and review UI     :2026-09, 2M
    API publish                  :2026-10, 1M
  section Phase 3
    Auto-publish and feedback    :2026-11, 2M
    Advanced observability       :2026-12, 1M
```

Timeline is illustrative; adjust dates for team size and scope.
