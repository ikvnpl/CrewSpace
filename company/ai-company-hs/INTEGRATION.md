# AI Company HS — CrewSpace integration

This repository is the user's fork of CrewSpace (MIT). The upstream application remains intact on `main`.

## Working branch
All company-specific integration work is isolated on `ai-company-hs/integration`. Do not push company changes directly to `main` until reviewed.

## Product decisions
- Human owner: final approval authority.
- Noura: AI CEO and coordinator; she is not the human owner.
- Team: 24 Arabic-speaking AI employees defined in `company/ai-company-hs/company-definition.json`.
- Arabic-first UI with RTL support is a required product outcome.
- Existing CrewSpace capabilities are the base: agent sessions, memory, tasks, org chart, approvals, audit trail, budgets and 3D office.
- Preserve upstream MIT attribution and LICENSE.

## Integration approach
1. Keep the upstream CrewSpace runtime and data model as the primary foundation.
2. Map the company definition into CrewSpace's native company and agent records; do not create a parallel duplicate agent database.
3. Translate each employee's Arabic instructions into the native instruction-bundle mechanism and preserve reporting lines.
4. Configure one real agent adapter/provider only after the owner supplies the required provider credentials through deployment secrets. Never commit secrets.
5. Audit authentication, permissions, approvals, budgets and audit events before enabling autonomous routines.
6. Add Arabic RTL localization and the requested mobile/first-person 3D controls as separate, reviewable changes.
7. Run install, typecheck, build and focused runtime tests in a Node 20+ / pnpm 9.15.4 environment before claiming readiness.

## Infrastructure note
CrewSpace currently uses its own Node server and embedded PostgreSQL workflow. Cloudflare D1/R2 are not drop-in replacements. Any Cloudflare deployment requires a deliberate storage/runtime adapter or a separate architecture decision; do not silently replace the working database layer.

## Current status
- Fork confirmed and MIT license confirmed.
- Integration branch created.
- Company definition added as a source-of-truth configuration.
- No AI provider credentials configured.
- No build or runtime test has yet been run in this environment.
