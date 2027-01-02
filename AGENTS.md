# Permanent Project Instructions

## Project purpose

WarEra EL-Suite is a modular web platform for a WarEra game community. The first release is a platform shell and dashboard, not the election application. Future mini-applications (including elections) will use shared platform services.

## Authority of documents

Before doing project work, read:

1. `TECH-STACK.md`
2. `PROJECT-REQUIREMENTS.md`
3. `ARCHITECTURE.md`
4. `SECURITY.md`
5. `DEVELOPMENT-WORKFLOW.md`
6. `DECISIONS.md`

Approved decisions must not be changed silently. If documents conflict, stop and ask the project owner. `DECISIONS.md` records unresolved items.

## Language

- Explain plans, risks, instructions and results to the project owner in Spanish.
- Default application locale is European Portuguese (`pt-PT`).
- Supported application locales are `pt-PT`, `es`, and `en`.
- Use English for source-code identifiers, comments where useful, and technical documentation.

## Development rules

- Follow Test Driven Development (TDD): write a failing test, run it, implement the minimum, run it successfully, then refactor.
- Use TypeScript strict mode.
- Prefer small, reviewable changes.
- Avoid unnecessary dependencies.
- Keep business logic independent of UI components.
- Validate all untrusted input at server boundaries.
- Keep secrets out of source control, browser storage, logs and client responses.
- Do not use production data for local tests.
- Use local Cloudflare D1 for development and tests.
- Create and commit database migrations with schema changes.
- Never deploy, push, delete data, change account settings, incur costs or perform destructive actions without explicit owner approval.

## Agent workflow

The project uses three principal agents:
- `planner`: requirements analysis and implementation planning; read-only.
- `coder`: implementation and tests.
- `auditor`: independent review; read-only.

The Coder may delegate bounded tasks to specialist subagents. The Auditor must not approve its own changes or modify the code being reviewed.

For every non-trivial feature:
1. Planner prepares a plan with scope, files, risks, tests and acceptance criteria.
2. Owner approves the plan.
3. Coder implements using TDD.
4. Auditor reviews the diff, tests, security and document compliance.
5. Coder addresses findings.
6. Owner approves merge/deployment.

## Initial scope

Only implement Phase 1 in `PROJECT-REQUIREMENTS.md`. Phase 1 is guest-only (no authentication): dashboard, shared header/footer, guest WarEra nickname stored locally, and i18n foundation. Do not implement authentication, profiles, the election mini-application, or unapproved integrations in Phase 1.

## Authentication constraints (Phase 2 — WarEra API key only)

- Phase 2 uses the personal WarEra API key provided by the game (warera.io) as the sole authentication credential. All authentication and WarEra API calls must be performed server-side.
- The server validates the key against the WarEra API, derives the authenticated WarEra `userId` from the validated response, and binds a server-managed session to that `userId` in the project's Cloudflare D1 database. Drizzle remains the ORM for all application-owned tables; no separate authentication database is introduced.
- Encrypt the API key before D1 persistence using reversible authenticated encryption (AEAD) with a versioned encryption key held in Cloudflare Worker secrets. Never return the key to the browser, never store it in localStorage, and never log it.
- Authentication and ownership verification flow (Phase 2): the user enters their WarEra API key; the server reads the user's enterprises via `company.getCompanies` and selects the first enterprise returned by the query; if no enterprises exist, authentication fails; the platform shows that enterprise's exact current name and asks the user to append the verification phrase `EL-Suite` to the enterprise name; the platform verifies the change through the WarEra API using a confirmed server-side, authenticated mechanism that ties the key owner to the enterprise. A valid key or a public lookup alone is not proof of ownership. (Product name is `WarEra EL-Suite`; the enterprise-name verification phrase remains `EL-Suite`.)
- The exact authenticated operation that ties the API key to the account and confirms the enterprise-name change is an open decision pending confirmation against authoritative WarEra documentation or written permission, as required by the WarEra Terms of Use §9.6. Do not implement or assume undocumented endpoints before that decision is resolved.
- Protect state-changing requests against CSRF, apply rate limiting, and enforce server-side authorization from the validated session; never authorize from localStorage, a nickname, or a client-supplied user ID.
