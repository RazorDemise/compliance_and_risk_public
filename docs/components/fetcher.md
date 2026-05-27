# Fetcher

The Fetcher downloads content Discovery flagged as new or changed. It respects rate limits and robots.txt and stores an unchanged copy of each artifact.

## Responsibilities

- Download HTML, PDFs, RSS items, and attachments
- Apply per-domain rate limits and robots.txt policy
- Retry transient failures with bounded backoff
- Persist raw content exactly as received

## Rationale

- Keeps an immutable original for audit, replay, and reprocessing
- Separates network/crawl work from parsing and AI
- Idempotent jobs avoid duplicate downloads

## Example processing flow

1. Discovery enqueues a fetch job for a new PDF URL.
2. The Fetcher rate-limits the request and checks robots policy.
3. The PDF goes to the Raw Object Store with hash and crawl metadata.
4. A process job is queued for the Parser/Normalizer.
