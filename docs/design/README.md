# Regulatory Intelligence Platform Architecture

Architecture specification for a platform that gathers public regulatory web content and produces structured, auditable documents for downstream processing.

## Scope and requirements

| Area | Requirement |
|---|---|
| **Scale** | Thousands of regulator sources; tens of thousands of pages or documents checked daily; spikes during major regulatory announcements |
| **Freshness** | Important updates detected within hours; sub-minute latency not required |
| **Content formats** | HTML, PDF, text, RSS/Atom, downloadable attachments, inconsistent page structure |
| **Downstream needs** | Structured JSON plus references to source artifacts and rendered documents |
| **Accuracy** | High precision over speed; some outputs need human review before publication |
| **Legal and ethical limits** | Public content only; respect website terms, robots.txt, rate limits, and jurisdictional constraints |

## Documentation index

| Topic | Document |
|---|---|
| High-level architecture diagram | [Compliance.drawio](../Compliance.drawio), [01-architecture.md](01-architecture.md) (mermaid flow) |
| End-to-end data flow | [02-data-flow.md](02-data-flow.md) |
| Component responsibilities | [01-architecture.md](01-architecture.md) |
| Data model | [03-data-model.md](03-data-model.md) |
| AI processing design | [04-ai-design.md](04-ai-design.md) |
| Reliability and operations | [05-operations-and-roadmap.md](05-operations-and-roadmap.md) |
| Delivery roadmap and trade-offs | [05-operations-and-roadmap.md](05-operations-and-roadmap.md) |

## Platform summary

Six pipeline layers plus cross-cutting services:

1. **Control Plane:** Source Registry, Scheduler
2. **Ingestion Layer:** Discovery, Fetcher, Fetch Queue
3. **Storage Layer:** Raw Object Store, Metadata DB
4. **Processing Layer:** Parser/Normalizer, Dedupe/Versioning, Process Queue
5. **Intelligence Layer:** AI Enrichment Pipeline, Validation Gate, Review Queue
6. **Publishing Layer:** Human Review UI, Structured Output Store, API/Events

Cross-cutting: Observability, Security/Compliance, Ops Console.

A few things that matter:

- **Config-driven ingestion:** adding a regulator is config, not a code change
- **Immutable raw storage:** downstream fields trace back to the original artifact
- **Evidence grounding:** AI output cites source spans; ungrounded fields do not publish
- **Human review:** low-confidence or high-impact items go to an analyst before publish
- **Replay:** reprocess from stored artifacts without hitting source sites again

## Component specifications

Per-component notes: [../components/](../components/).
