# AI Processing Design

Prompting and model strategy, retrieval and evidence, evaluation, confidence, hallucination controls, and human-in-the-loop flow.

See also: [02-data-flow.md](02-data-flow.md) for pipeline placement, [03-data-model.md](03-data-model.md) for EnrichmentRun and EvidenceSpan entities.

## Design principles

1. **Staged pipeline, not one monolithic prompt.** Smaller tasks are easier to evaluate, debug, and retry.
2. **Evidence required for publish.** Every extracted field must cite a source span or go to review.
3. **Version everything.** Model ID, prompt version, and input hash on every EnrichmentRun.
4. **Precision over recall.** Missing an obligation is better than inventing one; uncertain extractions go to humans.
5. **Cost-aware.** Skip AI on exact duplicates; cache by `content_hash + prompt_version`.

## Staged pipeline

```mermaid
flowchart TD
  Input[ParsedDocument text] --> Classify[Stage 1: Classify]
  Classify --> Summarize[Stage 2: Summarize]
  Summarize --> Extract[Stage 3: Extract]
  Extract --> Ground[Stage 4: Ground evidence]
  Ground --> Output[EnrichmentRun payload]
  Output --> Validate[Validation Gate]

  PriorVersion[Prior DocumentVersion] -.-> Summarize
```

| Stage | Input | Output | Notes |
|---|---|---|---|
| **1. Classify** | Full parsed text | Document type, jurisdiction tags, confidence | Routes thresholds and prompt variants |
| **2. Summarize** | Text + prior version text (if updated) | Change summary vs net-new summary | Skipped for `change_type=duplicate` |
| **3. Extract** | Text + classification | Obligations[], effective_dates[], impacted_entities[] | Structured JSON mode; schema-constrained |
| **4. Ground** | Extracted fields + text with offsets | EvidenceSpan per field | Model returns char offsets; validated against source |

Each stage is a separate prompt template with its own `prompt_version` tag. Stages can fail independently (e.g. retry Extract without re-running Classify).

## Model selection (evaluation criteria)

No vendor lock-in. Selection based on:

| Criterion | Weight | Measurement |
|---|---|---|
| Extraction accuracy (obligations, dates) | High | Golden set precision/recall per jurisdiction |
| Evidence grounding quality | High | % fields with valid span match |
| Multilingual support | Medium | Non-English regulator sources |
| Cost per document | Medium | $/doc at expected volume |
| Latency (p95) | Low | Hours-level freshness acceptable |
| Structured output reliability | High | JSON schema conformance rate |

Run periodic bake-offs on a held-out golden set when evaluating new models. Production uses a single primary model with fallback queue-and-hold on outage.

## Prompting strategy

- **Versioned templates** stored in config repo (not embedded in code); referenced by `prompt_version` on EnrichmentRun.
- **Schema-constrained extraction:** JSON schema in the prompt; validate output in code, not on model say-so.
- **Few-shot examples** per document type (enforcement, regulation, guidance) from approved golden documents.
- **Change-aware summarization:** when `prior_version_id` exists, prompt includes diff context: "Summarize what changed from version N-1."
- **No chain-of-thought in published output:** reasoning stays internal; only structured fields and evidence publish.

## Retrieval and evidence strategy

Not full RAG over a corpus. Grounding is against the current document:

1. Parser produces normalized text with **character offsets** preserved.
2. Extract stage returns field values; Ground stage maps each value to `{start_offset, end_offset, quote_text}`.
3. Post-processing validates: quoted substring at offsets must fuzzy-match extracted value (Levenshtein threshold).
4. Fields without valid spans → `confidence=0` for that field → triggers review routing.

For long documents (> context window): chunk by section headings, run Extract per chunk, merge with dedup. Each field still maps to chunk offsets (global offset mapping).

## Confidence scoring

| Level | Source | Usage |
|---|---|---|
| Per-field | Model logprob or self-reported + span validation boost/penalty | Field-level review triggers |
| Aggregate | Weighted mean of required fields | Auto-publish threshold |
| Stage-level | Classify confidence gates which Extract prompt variant runs | Dynamic routing |

**Thresholds (example, tunable per jurisdiction):**

| Document type | Auto-publish aggregate | Human review |
|---|---|---|
| Enforcement notice | ≥ 0.85 | < 0.85 or high-priority source |
| New regulation | ≥ 0.90 | Always for first 90 days in jurisdiction |
| News / analysis | ≥ 0.80 | Random 5% QA sample |

High-priority sources (from Source Registry) always route to human review regardless of confidence during initial rollout.

## Hallucination controls

| Control | Mechanism |
|---|---|
| Schema validation | Reject malformed JSON before confidence check |
| Evidence required | Block publish if any required field lacks EvidenceSpan |
| Span validation | Offsets must point to text that supports the claim |
| Prior version check | New obligations must appear in diff or full text search |
| Cross-field consistency | Effective dates must parse; entity names must appear in source |
| No empty publish | Zero obligations on enforcement type → quarantine |
| Contradiction flag | Summary contradicts extracted obligation → review |

## Human-in-the-loop routing

```mermaid
flowchart TD
  Val[Validation Gate] --> Check{Decision}
  Check -->|confidence OK + evidence complete + schema pass| Auto[Auto-publish]
  Check -->|medium confidence OR high-impact source| Review[Human Review Queue]
  Check -->|schema fail OR missing evidence| Quarantine[Quarantine + ops alert]
  Review --> Analyst[Analyst approve/edit/reject]
  Analyst --> ReVal[Re-validate]
  ReVal -->|approved| Auto
  ReVal -->|rejected| Quarantine
```

### Routing decision table

| Condition | Route |
|---|---|
| confidence ≥ threshold AND all required evidence present AND schema pass | Auto-publish |
| confidence medium OR high-priority source OR random QA sample | Human review |
| schema fail OR missing evidence OR contradiction detected | Quarantine + ops alert |
| reviewer rejects | Quarantine; no downstream publish |

Reviewer corrections stored as `ReviewDecision.corrections` and fed into evaluation set (see below).

## Evaluation and feedback loop

**Golden set:** Curated documents per jurisdiction with human-labeled obligations, dates, and entities. Run on:

- Every prompt version change (regression gate)
- Monthly model bake-off
- After significant reviewer correction volume

**Metrics tracked:**

- Precision/recall on obligations and effective dates
- Evidence span validity rate
- Schema pass rate
- Human override rate by source and document type
- Time-to-publish (auto vs reviewed)

**Feedback loop:**

1. Reviewer edits → labeled `(input, bad_output, corrected_output)` tuples
2. Monthly review of correction patterns → prompt template updates
3. Backlog of tuples suitable for fine-tuning (Phase 3; prompt tuning first)

## Cost control

| Technique | Savings |
|---|---|
| Skip Enrich Queue for exact duplicates | Avoid all LLM calls on unchanged content |
| Cache EnrichmentRun by `content_hash + prompt_version` | Replay without re-inference |
| Batch low-priority sources | Off-peak scheduling for `priority=low` |
| Smaller model for Classify | Route expensive Extract only when needed |
| Token budget caps per source | Alert on anomaly; circuit break runaway pages |

## Failure modes

| Failure | Behavior |
|---|---|
| Model timeout | Retry 2x; then queue-and-hold (no publish, no data loss) |
| Model 503 / outage | Pause Enrich Queue consumer; alert ops |
| Invalid JSON from model | Retry Extract stage once with stricter prompt; then quarantine |
| Context length exceeded | Section-chunk fallback |
| Evidence validation fail | Route to review, not auto-publish |

## Summary

Four-stage pipeline: classify, summarize, extract, ground. Prompts are versioned; evidence spans are required. Uncertain or high-impact items go to human review. Golden sets per jurisdiction gate auto-publish; ungrounded fields stay out of production.
