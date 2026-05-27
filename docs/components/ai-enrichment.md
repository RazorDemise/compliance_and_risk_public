# AI Enrichment

The AI Enrichment Pipeline pulls structured fields out of parsed documents in stages, with evidence required before anything publishes.

## Responsibilities

- Classify document type and domain
- Summarize what changed
- Extract obligations, entities, dates, and similar fields
- Attach evidence spans to extracted fields

## Rationale

- Turns unstructured regulatory text into something downstream systems can use
- Evidence ties each field to source text before publish
- Staged steps are easier to debug and retry than one giant prompt

Full pipeline detail: [../design/04-ai-design.md](../design/04-ai-design.md).
