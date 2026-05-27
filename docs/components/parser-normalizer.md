# Parser / Normalizer

The Parser/Normalizer turns raw artifacts into clean text and metadata for dedupe, AI, and evidence spans.

## Responsibilities

- Extract text from HTML and PDF
- Capture title, dates, language, source URL
- Normalize formatting for consistent downstream use
- Preserve character offsets for evidence spans

## Rationale

- Source layouts vary wildly
- AI and validation need consistent, addressable text
- Parsing can be upgraded or replayed without touching fetch

## Example processing flow

1. A worker loads a RawArtifact from object storage.
2. The parser pulls text and offsets from PDF or HTML.
3. A ParsedDocument record lands in the Metadata DB.
