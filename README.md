# WarEra EL-Suite - Project Documentation

This package contains the initial project specification and OpenCode agent team.

## Phase scope

- **Phase 1 (current scope):** guest-only access. Dashboard, shared header/footer, guest WarEra nickname stored locally, and i18n foundation. No authentication.
- **Phase 2:** authentication using only the personal WarEra API key (warera.io). The server validates the key, derives the authenticated WarEra `userId`, and stores the encrypted key and the server-managed session in the same Cloudflare D1 database as the application. Drizzle remains the ORM for application-owned data.

## WarEra authentication and verification flow (Phase 2)

1. User enters their personal WarEra API key provided by the game (warera.io).
2. The server reads the user's enterprises via `company.getCompanies` and selects the first enterprise returned by the query. If there are no enterprises, authentication fails.
3. The platform shows that enterprise's exact current name and asks the user to append `EL-Suite` to it.
4. The server verifies the change through a documented, authenticated WarEra API mechanism that ties the key owner to the enterprise; a valid key or a public lookup alone is not proof of ownership.

The exact authenticated operation for step 4 is an open decision pending confirmation against authoritative WarEra documentation or written permission, as required by WarEra Terms of Use §9.6. The flow is documented conditionally; do not implement undocumented endpoints before that decision is resolved.

## Included files

- `AGENTS.md` — permanent instructions for OpenCode.
- `TECH-STACK.md` — approved technology decisions.
- `PROJECT-REQUIREMENTS.md` — scope and requirements for Phase 1.
- `ARCHITECTURE.md` — proposed application structure and boundaries.
- `SECURITY.md` — security and privacy requirements.
- `DEVELOPMENT-WORKFLOW.md` — TDD, Git and release workflow.
- `ROADMAP.md` — staged implementation plan.
- `DECISIONS.md` — decisions made and items still requiring validation.
- `opencode.json` — OpenCode project configuration and agent models.
- `.opencode/agents/` — Planner, Coder, Auditor and specialist subagents.

## How to use

1. Extract this folder into your local `WarEra-EL-Suitee` project directory.
2. Open that project directory in OpenCode Desktop.
3. Check that OpenCode detects the project configuration and agents.
4. Start with the Planner agent and ask it to inspect the repository and prepare the first implementation plan.
5. Do not begin feature implementation until the owner approves the plan.

The documents describe the approved baseline. They do not claim that external integrations have already been tested or configured.
