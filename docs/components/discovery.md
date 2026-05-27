# Discovery

Discovery scans configured regulatory sources and finds new or changed content so the platform only fetches what actually moved.

## Responsibilities

- Run scheduled checks against each configured source
- Detect new pages, updated PDFs, and document changes
- Emit fetch jobs for new or modified content
- Avoid pointless recrawls using timestamps, hashes, and change signals

## Rationale

- Cuts fetch volume and downstream processing
- Hits freshness targets without hammering source sites
- Keeps change detection separate from download and parsing

## Example processing flow

1. A regulator publishes a new PDF (RSS or sitemap).
2. Discovery compares it to last-seen state and spots the new URL.
3. A fetch job lands on the queue for the Fetcher.
4. The Fetcher stores the raw copy and hands off to parsing.
