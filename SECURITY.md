# Security policy

BOM-EAR is a local-first export-control evidence tool, not an export authorization system.

## Reporting a vulnerability

Use GitHub's private vulnerability reporting feature if enabled, or contact the repository owner privately to arrange a secure disclosure channel. Do not open a public issue with exploit details, proprietary BOMs, customer information, API credentials, private signing keys or generated compliance evidence. Provide a minimal synthetic reproduction, affected version or commit, impact and suggested mitigation.

## Supported versions

The reviewed source snapshot is v1.0.0. No ongoing patch-support SLA or independently audited release is promised. Review the latest published revision before deployment.

## Operational controls

- Keep secrets, private keys, generated artifacts and caches outside version control.
- Use offline mode when disclosure to an external distributor is prohibited.
- Run builds and tests with synthetic fixtures; do not upload customer compliance evidence to CI.
- Review dependency and ruleset updates before approval. A green CI run is not legal validation.
- Retain and independently verify evidence signatures using a trusted public key. Do not treat a writable lockfile or an untrusted public key as proof of authenticity.
