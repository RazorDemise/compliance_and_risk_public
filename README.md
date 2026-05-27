# Regulatory Intelligence Platform

Architecture documentation for a platform that ingests public regulatory content, processes it through the pipeline below, and publishes structured output tied back to source documents for risk and compliance teams.

## Platform capabilities

- Config-driven ingestion from regulatory websites (HTML, PDF, RSS, sitemaps)
- Immutable raw storage with full lineage and audit trail
- Parsing, deduplication, and document versioning
- Staged AI enrichment with evidence tied to source text
- Validation, human review, and controlled publication

## Documentation

| Document | Description |
|---|---|
| [Architecture overview](docs/design/README.md) | Scope, summary, documentation index |
| [Architecture and components](docs/design/01-architecture.md) | Six-layer design, queues, component responsibilities |
| [End-to-end data flow](docs/design/02-data-flow.md) | Processing sequence from discovery to publish |
| [Data model](docs/design/03-data-model.md) | Core entities, relationships, example payloads |
| [AI processing design](docs/design/04-ai-design.md) | Staged pipeline, evidence, validation, HITL |
| [Operations and roadmap](docs/design/05-operations-and-roadmap.md) | Reliability, runbooks, phased delivery |
| [Architecture diagram (draw.io)](docs/Compliance.drawio) | Editable layer diagram |
| [Component specifications](docs/components/README.md) | Per-component design notes |

## Repository layout

```
docs/
├── design/           Architecture specification
├── components/       Component-level specifications
└── Compliance.drawio Primary architecture diagram (draw.io)
```

Open `docs/Compliance.drawio` in [diagrams.net](https://app.diagrams.net) or the Draw.io extension in VS Code/Cursor. Export to PDF if you want GitHub's built-in preview when browsing the file.

## License

Proprietary. All rights reserved. See [LICENSE](LICENSE).
