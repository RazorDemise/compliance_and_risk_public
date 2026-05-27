# Structured Output Store / API / Events

This layer publishes approved regulatory intelligence to risk, compliance, and workflow systems over API and events.

## Responsibilities

- Store published RegulatoryIntelligenceDocument records
- Serve versioned JSON via REST or GraphQL
- Emit DocumentPublished events for webhooks and buses
- Include provenance, evidence, enrichment metadata, and review status

## Rationale

- Defines the handoff from the intelligence pipeline to business systems
- Every published field should trace to source artifacts and enrichment runs
- Idempotent publish for downstream subscribers

Example payload: [../design/03-data-model.md](../design/03-data-model.md).
