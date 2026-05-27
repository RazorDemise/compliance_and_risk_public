# Source Registry

The source registry is the control plane for ingestion: the master list of every regulatory source the platform monitors, including crawl policy, priority, parser rules, and health status.

## Data model

- Regulator name
- Jurisdiction
- Source type (HTML, PDF, RSS, sitemap, API, archive)
- Crawl frequency and freshness target
- Rate limits and robots policy
- Parser strategy and source-specific handling rules
- Ownership, operational status, and last successful crawl

## Rationale

- Keeps ingestion config-driven instead of hardcoded per regulator
- New sources can be added without pipeline code changes
- Centralizes retry, backfill, and monitoring configuration
- Single place to see which sources are healthy, stale, or blocked

## Example configuration

| Field | Value |
|---|---|
| Source | FCA |
| Jurisdiction | UK |
| Type | RSS + HTML + PDF |
| Crawl frequency | Hourly |
| Priority | High |
| Parser | Generic regulator parser + PDF fallback |
| Status | Healthy / stale / blocked |
