# Permanent Project Instructions

## Project purpose

WarEra Elections is a modular web platform for a WarEra game community. The first release is a platform shell and dashboard, not the election application. Future mini-applications (including elections) will use shared platform services.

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

Only implement Phase 1 in `PROJECT-REQUIREMENTS.md`. Do not implement the election mini-application, Discord bots, or unapproved integrations yet.

## Authentication implementation constraints

- Use Better Auth for registered-account authentication and store its records in the project's Cloudflare D1 database.
- Prefer Better Auth's native D1 support unless the Planner documents a tested reason to use its Drizzle adapter. Drizzle remains the ORM for application-owned tables.
- Before implementation, plan and test a version-controlled migration workflow for Better Auth tables and Drizzle application tables. Do not create duplicate auth tables or a second database.
- Keep the email flow and transactional email provider as open decisions until explicitly approved.
- WarEra account ownership verification is separate from Better Auth login and must use a verified WarEra API challenge.
