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

Only implement Phase 1 in `PROJECT-REQUIREMENTS.md`. Phase 1 is guest-only (no authentication): dashboard, shared header/footer, guest WarEra nickname stored locally, and i18n foundation. Do not implement Better Auth, email authentication, profiles, the election mini-application, Discord integrations, or unapproved integrations in Phase 1.

## Authentication implementation constraints (Phase 2)

- Phase 2 implements Better Auth for email-based registered-account authentication and stores its records in the project's Cloudflare D1 database.
- Prefer Better Auth's native D1 support unless the Planner documents a tested reason to use its Drizzle adapter. Drizzle remains the ORM for application-owned tables.
- Before implementation, plan and test a version-controlled migration workflow for Better Auth tables and Drizzle application tables. Do not create duplicate auth tables or a second database.
- Better Auth is the approved authentication provider/library for Phase 2. Keep the specific Better Auth email flow (email/password, magic link, or OTP) and the transactional email delivery provider as open decisions until explicitly approved. Do not replace Better Auth with another auth provider without owner approval.
- Authentication flow (Phase 2): user registers/signs in with email via Better Auth; then in profile the user enters the WarEra API key provided by the game (warera.io); finally the platform verifies WarEra account ownership by asking the user to modify one of their WarEra company names by adding the exact verification token `EL-Suite` and confirming the change through the WarEra API using a confirmed server-side, authenticated mechanism. (Product name is `WarEra EL-Suite`; the company-name verification token remains `EL-Suite`.)
- Discord may be used only as optional OAuth linking in a future integration; Discord must not be used for validation or authorization.
