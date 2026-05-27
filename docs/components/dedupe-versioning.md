# Deduplication / Versioning

Dedupe and versioning decide whether parsed content is new, unchanged, or an update, and keep revision history.

## Responsibilities

- Detect exact duplicates via content hash
- Spot near-duplicates and document revisions
- Chain versions when content changes
- Skip enrichment when nothing meaningful changed

## Rationale

- Avoids wasted AI calls and duplicate alerts
- Shows how a document evolved over time
- Re-enrichment only when it is worth it

## Example processing flow

1. ParsedDocument hash is compared to prior versions for the same URL.
2. Exact match: stop; no enrich job.
3. Material change: new DocumentVersion with link to the previous one.
4. Enrich job queued for the new version.
