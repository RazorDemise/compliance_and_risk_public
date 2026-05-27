# Validation Gate

The Validation Gate checks AI output against schema, confidence thresholds, and business rules before anything ships downstream.

## Responsibilities

- Validate payloads against the published JSON schema
- Enforce confidence thresholds
- Apply jurisdiction/type/impact rules
- Send failures or low-confidence items to review or quarantine

## Rationale

- Blocks bad or shaky AI output from production consumers
- Rules-based gate; does not rely on the model to self-check
- Auditable pass/fail for every publish attempt
