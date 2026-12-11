# Architecture reference

[Back to project overview](../README.md)

> This document describes the locally reviewed v1.0.0 source snapshot. Application code is not yet published in this repository. Diagrams are explanatory, not live telemetry or regulatory certification.

## System pipeline

![Animated architecture](assets/architecture.svg)

| Stage | Source module | Input | Output / boundary |
| --- | --- | --- | --- |
| 00 — Context gate | `cli.py`, `models.py` | YAML | Typed context; military-intent flag halts with code 3 |
| 01 — Normalization | `parser.py` | BOM CSV | Active rows, DNP audit, BOM SHA-256; truncated OPN aborts with code 2 |
| 02 — Resolution | `byok_client.py` | Active rows | Component specs, provider, retrieval time and payload hash |
| 03 — Evaluation | `rules_engine.py` | Specs and context | Component results, assembly roll-up, review flags, filing hints |
| 04 — Export | `exporter.py` | Findings, context, hashes | JSON lockfile and two CSV files; terminal status 0 or 1 |

## Resolution cascade

![Animated resolution workflow](assets/resolution.svg)

The passive sieve is checked first, followed by the curated registry, the cache and optionally live DigiKey. A miss at the final stage creates an unresolved record. Cache keys combine canonical MPN and ruleset SHA-256. Offline mode prevents live requests, not local disk access.

## Execution sequence

```mermaid
sequenceDiagram
    actor H as Hardware engineer
    participant C as CLI
    participant P as Parser
    participant R as Resolver
    participant D as DigiKey
    participant E as Rules engine
    participant W as Exporter
    H->>C: check(BOM, context)
    C->>C: Validate context
    alt Military intent flagged
        C-->>H: Exit 3 / specialist review
    else Continue
        C->>P: Parse, normalize, hash
        alt Truncated OPN
            P-->>C: Validation error
            C-->>H: Exit 2 / abort
        else Valid BOM
            P-->>C: Active rows + DNP audit
            loop Each active component
                C->>R: Resolve MPN
                R->>R: Sieve, registry, cache
                opt Miss and online with credentials
                    R->>D: Product lookup
                    D-->>R: Response or miss
                end
                R-->>C: Spec + provenance or unresolved record
            end
            C->>E: Specs + export context
            E-->>C: Part and assembly findings
            C->>W: Generate evidence
            W-->>C: JSON + 2 CSV files
            alt Human sign-off needed
                C-->>H: Exit 1 / review
            else No review flag
                C-->>H: Exit 0 / not export authorization
            end
        end
    end
```

## Evaluation boundaries

The implementation evaluates selected component categories, compares computed and distributor classifications where implemented, accumulates board-level compute performance, applies assembly-level escalation logic and evaluates cryptography-related conditions. It is a rule implementation, not a complete legal classification service.

## Evidence verification

```mermaid
flowchart TD
    A[Existing JSON lockfile] --> B{Readable JSON?}
    B -->|No| F[Exit 1]
    B -->|Yes| C[Check schema and required fields]
    C --> D[Compare BOM SHA-256 if supplied]
    D --> E[Compare declared US and EU snapshot labels]
    E --> G[Check unresolved component sign-offs]
    G --> H{Errors collected?}
    H -->|Yes| F
    H -->|No| I[Exit 0: implemented checks passed]
```

The validator does not verify a digital signature or authenticate the entire lockfile. Keep source and outputs under approved access and retention controls.

## Trust boundaries

| Boundary | Handling |
| --- | --- |
| Local filesystem | BOM, YAML, registry, cache and generated artifacts may contain sensitive data. |
| Optional external API | Component identifiers and authentication data are sent when the live lookup is enabled. |
| Evidence output | SHA-256 metadata supports traceability, but files remain writable. |
| Human decision | Classification review, export authorization, regulatory currency and retention remain the responsibility of qualified personnel. |

## Visual assets

The original SVG assets are stored in `docs/assets/` and have no external images, scripts or font requests. Animated dashed paths use CSS, with a reduced-motion rule and fully readable static paths. Animation depends on the viewer's SVG support; it is not a runtime demonstration.
