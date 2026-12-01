# neatsprint-contracts

Versioned API and event contracts for NeatSprint. **This repository is the source of truth**
for interfaces; service contracts are generated from code and CI fails on drift.

| Path | Contents |
| :--- | :--- |
| `openapi/common.yaml` | Shared schemas (problem details, envelope, pagination, security), parameters, responses |
| `openapi/iam.yaml` | Identity, sessions, users, roles, invitations, notifications, privacy, audit (generated) |
| `openapi/core.yaml` | Tenants, plans, applications, settings |
| `asyncapi/events.yaml` | Domain events published through the outbox |
| `.spectral.yaml` | Lint rules |

Service contracts (`task`, `team`, `worklog`, `monitoring`, `reports`, `chat`, `ai`) are added in
their milestone and follow `common.yaml` conventions.

## Generated contracts

`openapi/iam.yaml` is generated from the IAM service's FastAPI app; do not edit it by hand:

```bash
cd ../neatsprint-iam
uv sync
uv run python scripts/export_openapi.py ../../neatsprint-contracts/openapi/iam.yaml
```

The exporter keeps the public `/api/v1` surface, adds the bearer scheme and the RFC 7807 `default`
response, and drops `/internal/*`, `/healthz` and `/readyz` (documented in the platform
`docs/API_SPEC.md` section 4). Platform CI regenerates the file and fails if the committed copy
differs, so a service change that alters the interface must ship the regenerated contract.

Request bodies and parameters are typed from the service models. Success payloads reference the
generic `Envelope` schema; detailed payload examples live in the platform `docs/API_SPEC.md`.

## Commands

```bash
npm install
npm run lint          # OpenAPI lint (fails on warnings)
npm run bundle        # Redocly bundle of openapi/iam.yaml (inlines common.yaml refs)
```

Or without installing: `npx --yes @stoplight/spectral-cli lint "openapi/*.yaml"`.

## Rules

1. Additive changes only within `/api/v1`; breaking changes require a major version and an ADR.
2. Every operation has an `operationId`, a tag and a non-empty description.
3. Every error response uses `common.yaml#/components/schemas/ProblemDetail`.
4. Every tenant-scoped resource documents that foreign ids return `404`.
5. Update `docs/API_SPEC.md` in the platform repo in the same change.

## Versioning

SemVer. Consumers pin a tag (`v0.1.0`). The platform's `docs/DECISIONS.md` records interface
decisions.
