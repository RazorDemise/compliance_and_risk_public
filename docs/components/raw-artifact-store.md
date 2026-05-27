# Raw Artifact Store

The Raw Artifact Store keeps fetched content as immutable blobs. Everything downstream reads from here, not from live URLs.

## Responsibilities

- Store HTML, PDFs, attachments, and snapshots
- Never overwrite artifacts in place
- Retain originals for replay and audit
- Link each artifact to source, fetch job, and crawl time

## Rationale

- Parser or AI logic can be rerun without re-fetching
- Disputes trace back to exact source bytes
- Content that disappears from the public web is still on hand internally

## Example processing flow

1. The Fetcher finishes a download and writes bytes to object storage.
2. The Metadata DB records URI, content hash, and lineage.
3. Parser workers read from the stored URI.
