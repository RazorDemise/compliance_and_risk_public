# End-to-End Data Flow

How a new or changed regulatory document moves from discovery to published structured output.

See also: [01-architecture.md](01-architecture.md) for component roles, [03-data-model.md](03-data-model.md) for entity definitions.

## Scenario: FCA publishes a new PDF via RSS

The UK Financial Conduct Authority (FCA) adds a new enforcement notice PDF to its RSS feed. The platform detects it, processes it, and publishes a structured regulatory intelligence document.

### Processing sequence

| Step | Input | Action | Output | Storage / Queue |
|---|---|---|---|---|
| 1 | Source `FCA-UK` in Source Registry | Scheduler triggers hourly Discovery run | Discovery job for FCA sources | Workflow trigger |
| 2 | RSS feed entries + last-seen etag | Discovery compares entries; new PDF URL found | `FetchJob` with idempotency key `fca-uk:{url}:{rss_guid}` | **Fetch Queue** |
| 3 | FetchJob message | Fetcher rate-limits, checks robots.txt, downloads PDF | `RawArtifact` (immutable blob) + `CrawlEvent` | **Raw Object Store** + **Metadata DB** |
| 4 | RawArtifact URI | Process worker runs Parser on PDF | `ParsedDocument` with extracted text + char offsets | Object store (text) + **Metadata DB** |
| 5 | ParsedDocument content hash | Dedupe checks prior versions; content is new | `DocumentVersion` v1, `change_type=new` | **Metadata DB** |
| 6 | DocumentVersion + parsed text | AI pipeline: classify → summarize → extract → ground evidence | `EnrichmentRun` + `EvidenceSpan` records per field | **Metadata DB** |
| 7 | EnrichmentRun payload | Validation Gate: JSON schema + confidence + rules | Pass (high confidence) or route to review | Status update |
| 8 | *(if low confidence)* | Analyst approves/edits in Review UI | `ReviewDecision` | **Review Queue** → re-validate |
| 9 | Validated enrichment | Write `RegulatoryIntelligenceDocument`; emit event | Published JSON + `DocumentPublished` event | **Structured Output Store** + event bus |
| 10 | API / webhook | Downstream Risk/Compliance systems consume payload | Alerts, workflows, dashboards | Downstream systems |

### Idempotency and delivery semantics

Each queue boundary uses **at-least-once delivery** with **idempotent consumers**:

| Boundary | Idempotency key | Duplicate handling |
|---|---|---|
| Fetch Queue | `source_id + url + content_hash_or_etag` | Skip fetch if RawArtifact with same hash exists |
| Process Queue | `artifact_id + parser_version` | Upsert ParsedDocument; no duplicate versions |
| Enrich Queue | `version_id + prompt_version` | Skip if EnrichmentRun already succeeded for key |
| Publish | `version_id + enrichment_run_id` | Upsert published document; events deduplicated by ID |

Workers record `ProcessingEvent` at each transition for full audit trail (see [03-data-model.md](03-data-model.md)).

## Sequence diagram

```mermaid
sequenceDiagram
  participant Sched as Scheduler
  participant Disc as Discovery
  participant FQ as FetchQueue
  participant Fetch as Fetcher
  participant Raw as RawObjectStore
  participant Meta as MetadataDB
  participant PQ as ProcessQueue
  participant Parse as Parser
  participant Dedupe as DedupeVersioning
  participant EQ as EnrichQueue
  participant AI as AIEnrichment
  participant Val as ValidationGate
  participant RQ as ReviewQueue
  participant Rev as HumanReview
  participant Out as StructuredOutput
  participant DS as Downstream

  Sched->>Disc: Trigger discovery (FCA-UK)
  Disc->>Meta: Read last-seen RSS state
  Disc->>FQ: Enqueue FetchJob
  FQ->>Fetch: Dequeue
  Fetch->>Fetch: Rate limit, robots.txt
  Fetch->>Raw: Store PDF blob
  Fetch->>Meta: Insert RawArtifact, CrawlEvent
  Fetch->>PQ: Enqueue ProcessJob
  PQ->>Parse: Dequeue
  Parse->>Raw: Read artifact
  Parse->>Meta: Insert ParsedDocument
  Parse->>Dedupe: Check hash / lineage
  Dedupe->>Meta: Insert DocumentVersion v1
  Dedupe->>EQ: Enqueue EnrichJob
  EQ->>AI: Dequeue
  AI->>Meta: Insert EnrichmentRun, EvidenceSpans
  AI->>Val: Submit for validation
  alt High confidence, schema pass
    Val->>Out: Publish RegulatoryIntelligenceDocument
    Out->>DS: DocumentPublished event
  else Low confidence or high-impact
    Val->>RQ: Enqueue for review
    RQ->>Rev: Present to analyst
    Rev->>Meta: Store ReviewDecision
    Rev->>Val: Re-submit corrected payload
    Val->>Out: Publish after approval
    Out->>DS: DocumentPublished event
  end
```

## Failure and retry branch

Example: fetch timeout when downloading the PDF.

```mermaid
sequenceDiagram
  participant FQ as FetchQueue
  participant Fetch as Fetcher
  participant Meta as MetadataDB
  participant DLQ as DeadLetterQueue
  participant Ops as OpsConsole

  FQ->>Fetch: Dequeue FetchJob
  Fetch->>Fetch: HTTP timeout (attempt 1)
  Fetch->>Meta: Increment attempt count
  Fetch->>FQ: Re-enqueue with backoff (attempt 2)
  FQ->>Fetch: Dequeue (attempt 2)
  Fetch->>Fetch: HTTP timeout (attempt 3, max)
  Fetch->>DLQ: Move to DLQ
  Fetch->>Meta: ProcessingEvent outcome=failed
  DLQ->>Ops: Alert: fetch failure for FCA-UK URL
  Ops->>Ops: Inspect headers, robots, circuit breaker
  alt Transient outage
    Ops->>FQ: Manual replay FetchJob
  else Source blocked
    Ops->>Meta: Mark source status=blocked
  end
```

### Failure handling summary

| Stage | Typical failure | Retry | Escalation |
|---|---|---|---|
| Discovery | RSS parse error | Retry next schedule | Mark source stale |
| Fetch | Timeout, 429, 5xx | Exponential backoff (3x) | DLQ + ops alert |
| Parse | Corrupt PDF | No retry (same input) | Quarantine + manual parser fallback |
| Dedupe | DB unavailable | Retry with backoff | DLQ |
| AI | Model timeout / 503 | Retry 2x | Queue-and-hold; no publish |
| Validation | Schema fail | No auto-retry | Quarantine or review |
| Publish | Downstream unavailable | Retry event delivery | Hold in Outbox pattern |

## Updated document flow (change detection)

When the same FCA page is updated (not new):

1. Discovery detects change via RSS `updated` timestamp or content hash shift.
2. Fetcher stores new RawArtifact (immutable; prior artifact retained).
3. Dedupe creates `DocumentVersion` v2 with `prior_version_id` → v1, `change_type=updated`.
4. AI Summarize stage compares v2 vs v1 extracted text for change summary.
5. Downstream receives new published document linked to version lineage.

Exact duplicates (same content hash as a prior version) skip the Enrich Queue. Saves cost and cuts noise.
