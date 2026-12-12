<div align="center">

<img src="docs/assets/banner.svg" alt="BOM-EAR — export-control classification intelligence" width="100%">

**A local-first evidence compiler for hardware engineering and export-compliance review.**

`PYTHON 3.10+` · `CLI` · `OFFLINE-CAPABLE` · `SOURCE SNAPSHOT 1.0.0`

[Overview](#overview) · [Architecture](#architecture) · [Quick start](#quick-start) · [Outputs](#generated-artifacts) · [Security](#security-and-data-handling) · [Technical reference](docs/ARCHITECTURE.md)

</div>

> [!NOTE]
> **Repository status:** Documentation, architecture and frontend are published. The v1.0.0 application source has been reviewed locally but is not yet published here. Commands below apply to that source snapshot, not the documentation-only checkout.

## Web workspace

The [Evidence Workspace](web/index.html) introduces a dependency-free responsive interface, dark/light themes, animated signal artwork, CSV intake, explicit context confirmation, component filtering, draft evidence downloads and separate Stripe checkout handling.

The HTML is published here; it requires the FastAPI backend from the reviewed source package. Opening it without that backend shows an inert static preview, not simulated classifications. See [web setup and limitations](web/README.md).

## Overview

BOM-EAR is a local-first Python command-line tool for hardware engineering and export-compliance workflows. It ingests a KiCad or Altium CSV bill of materials (BOM) and a board-level YAML export context, resolves component specifications, evaluates implemented US Export Administration Regulations (EAR) Commerce Control List (CCL) and EU dual-use Annex I rules, and produces structured evidence for human review.

It is designed for hardware engineers, contract-manufacturing teams and export-compliance specialists who need reproducible, explainable classification inputs before a product release or export review.

BOM-EAR is not an export authorization service, a legal opinion, or a replacement for qualified classification review.

## Core capabilities

| Capability | Implementation |
| --- | --- |
| BOM normalization | CSV column mapping, manufacturer part number (MPN) normalization and orderable part number (OPN) completeness checks |
| DNP handling | Excludes do-not-populate components from active evaluation while retaining an audit record |
| Component enrichment | Passive-component sieve, curated registry, local SQLite cache and optional DigiKey API v4 lookups |
| Parametric evaluation | Implemented rules for selected compute ICs, FPGAs, ADCs, thermal sensors, inertial sensors and batteries |
| Assembly-level evaluation | Applies implemented component-to-system escalation logic, board-level context and cryptography checks |
| Human review gates | Flags unresolved parameters and distributor/datasheet conflicts; halts when the context indicates USML/ITAR military intent |
| Evidence generation | JSON lockfile, contract-manufacturer declaration and encryption-reporting CSV |
| Repeatable offline operation | Uses the bundled registry and local cache without live DigiKey requests when `--offline` is specified |

## Architecture

<p align="center">
  <img src="docs/assets/architecture.svg" alt="Animated system architecture: jurisdiction gate, BOM normalization, component resolution, rules evaluation, evidence exporter and exit statuses" width="100%">
</p>

### Component intelligence — lookup precedence

<p align="center">
  <img src="docs/assets/resolution.svg" alt="Animated component resolution: passive sieve, curated registry, SQLite cache, optional DigiKey and unresolved fallback" width="100%">
</p>

The diagrams represent the implemented source flow, not live execution. Animation is progressive enhancement; labels and paths remain readable without motion. See the **[architecture reference](docs/ARCHITECTURE.md)** for the module-level data contracts, sequence diagram, lockfile validation and trust boundaries.

| Layer | Responsibility |
| --- | --- |
| Intake | Validate board context, normalize BOM, retain DNP audit, hash input |
| Intelligence | Resolve parts locally first; optionally enrich via DigiKey |
| Evaluation | Implemented part-level rules, assembly escalation and review flags |
| Evidence | Write JSON and CSV review materials with provenance metadata |
| Decision | Surface human review and jurisdiction halts; never authorize export |

## Quick start

**Requirements:** Python 3.10 or later, pip and a local source checkout. No hosted database or API credentials are required for the offline example.

```bash
# From the project source directory
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
bom-ear --help
```

On Windows PowerShell, activate the environment with `.\.venv\Scripts\Activate.ps1`.

### 1. Prepare the export context

The sample source includes `export-context.yaml`. Inspect and adapt it for your own product. To create a fresh sidecar at a separate path:

```bash
bom-ear init --output my-export-context.yaml
```

Avoid `--force` unless you intend to overwrite an existing file.

### 2. Run the offline example

```bash
bom-ear check example_drone_bom.csv \
  --context export-context.yaml \
  --offline \
  --output-dir ./artifacts
```

Inspect the terminal classification telemetry and all review flags. An exit code of zero is not permission to export.

### 3. Validate the generated lockfile

```bash
bom-ear validate-lock artifacts/bom-ear.lock.json \
  --bom example_drone_bom.csv
```

### CLI reference

| Command | Purpose |
| --- | --- |
| `bom-ear init` | Scaffold the board-level YAML context |
| `bom-ear check BOM.csv` | Evaluate a BOM and generate evidence artifacts |
| `bom-ear validate-lock LOCK.json` | Check supported lockfile fields, snapshot labels, optional BOM hash and unresolved sign-offs |

Run `bom-ear check --help` for custom registry, cache, context and output directory options.

## Generated artifacts

| File | Purpose |
| --- | --- |
| `bom-ear.lock.json` | Structured component and system determinations, BOM SHA-256, ruleset metadata, provenance, DNP audit entries and retention-review hint |
| `cm-declaration.csv` | Component- and assembly-level classification declaration for contract-manufacturer review |
| `bis-supp8-enc.csv` | Draft encryption self-classification reporting data when implemented conditions trigger a filing; otherwise a header-only CSV |

These outputs are review materials, not submitted filings or official certificates. Generated files can contain sensitive product and submitter information.

## Exit codes

| Code | Meaning |
| :---: | --- |
| `0` | Evaluation completed without a flagged human-signoff requirement, or supported lockfile checks passed |
| `1` | Human review required, invalid lockfile, or an existing context file prevented initialization |
| `2` | Truncated orderable part number detected during strict BOM validation; CLI usage errors may also return this code |
| `3` | Jurisdiction hard halt; seek specialist USML/ITAR or Commodity Jurisdiction review |

Early validation failures may prevent artifacts from being generated. Code `1` from the check command can occur after artifacts have been written.

## Optional DigiKey integration

BOM-EAR supports bring-your-own-key (BYOK) DigiKey API v4 enrichment. Credentials are supplied through environment variables, rather than committed to source.

For Bash, enter credentials without placing the secret in your command history:

```bash
read -r -p "DigiKey client ID: " DIGIKEY_CLIENT_ID
read -r -s -p "DigiKey client secret: " DIGIKEY_CLIENT_SECRET
printf '\n'
export DIGIKEY_CLIENT_ID DIGIKEY_CLIENT_SECRET

bom-ear check example_drone_bom.csv --context export-context.yaml

unset DIGIKEY_CLIENT_ID DIGIKEY_CLIENT_SECRET
```

The above prompt syntax is for Bash; Zsh users can enter Bash first or use their shell's equivalent secure input mechanism. Prefer an approved secret manager for CI and shared environments.

The cache is local SQLite, keyed by canonical MPN and ruleset SHA-256. Offline mode prevents live DigiKey requests but can still read existing cache entries and write local files.

## Security and data handling

- Keep proprietary BOMs, real export-context files, credentials, SQLite caches and generated compliance evidence in approved private storage.
- Review every file and the full Git history before publishing source to a public repository.
- Use `--offline` when component identifiers must not be sent to a distributor API.
- Treat distributor responses as evidence inputs, not authoritative legal determinations.
- Restrict artifact access and apply your organization's retention and change-control policy.

**Integrity boundary:** SHA-256 identifiers support evidence traceability. The current JSON lockfile is a normal writable file, not a signed or append-only record. Its validator checks selected fields, the optional BOM hash, snapshot labels and unresolved sign-offs; it does not authenticate the entire document or independently verify all recorded source hashes. Use additional signing, access controls and immutable storage where required.

Report vulnerabilities privately through the repository owner's approved security-reporting channel. Do not include sensitive BOMs or secrets in public issues.

## Source layout

```text
bom-ear/
├── bom_ear/
│   ├── cli.py              # Command-line orchestration
│   ├── models.py           # Pydantic data models
│   ├── parser.py           # CSV parsing and OPN validation
│   ├── byok_client.py      # Registry, cache and optional API
│   ├── rules_engine.py     # Parametric and assembly evaluation
│   └── exporter.py         # Evidence generation and validation
├── data/
│   └── active_silicon_registry.json
├── tests/
│   └── test_contagion.py
├── example_drone_bom.csv
├── export-context.yaml
├── pyproject.toml
└── README.md
```

## Development and testing

The reviewed snapshot declares Python 3.10+, Typer, Pydantic v2, PyYAML, HTTPX, Rich and pytest.

```bash
python -m pip install -e .
python -m pytest -q
```

Local verification of the supplied snapshot: **26 tests passed**. Coverage includes CSV normalization, DNP handling, truncated OPN detection, selected parametric rules, conflict handling, jurisdiction halts, assembly escalation and the offline CLI/lockfile workflow. This is a local result, not a GitHub Actions status or an independent regulatory validation.

## Scope and limitations

- The rules engine identifies its US CCL snapshot as `2026-11-19-FR-2026-23529` and EU Annex I snapshot as `2026-11-20-EU-2021-821`. These are identifiers declared by the source; their regulatory completeness and currency have not been independently verified.
- Coverage is limited to the implemented rules and available component specifications. Absence of a control flag does not establish that an item is uncontrolled.
- The tool does not establish export-license requirements, destination restrictions, sanctions screening, end-user/end-use eligibility or authorization to export.
- A military-intent gate is not a comprehensive jurisdiction determination.
- Retention dates in generated evidence are review hints, not definitive legal recordkeeping deadlines. Confirm the applicable retention trigger with qualified personnel.

Official reference points: [US EAR](https://www.bis.gov/regulations/ear) · [15 CFR Part 762](https://www.ecfr.gov/current/title-15/subtitle-B/chapter-VII/subchapter-C/part-762) · [EU Regulation 2021/821](https://eur-lex.europa.eu/eli/reg/2021/821/oj)

## License

Distributed under the [Apache License 2.0](LICENSE), consistent with the source snapshot's declared license. See [SECURITY.md](SECURITY.md) for vulnerability reporting and [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance.

---

<div align="center">

**BOM-EAR · Engineering evidence for informed export-control decisions**

Maintained by [SativusCrocus](https://github.com/SativusCrocus)

</div>
