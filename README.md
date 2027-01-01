# WarEra EL-Suite - Project Documentation

This package contains the initial project specification and OpenCode agent team.

## Phase scope

- **Phase 1 (current scope):** guest-only access. Dashboard, shared header/footer, guest WarEra nickname stored locally, and i18n foundation. No authentication.
- **Phase 2:** Better Auth email authentication (registration/login with email). Better Auth is the approved authentication provider/library. Auth records stored in the same Cloudflare D1 database as the application. Drizzle remains the ORM for application-owned data. Preferred first integration is Better Auth native D1 support; validate runtime compatibility and coordinate migrations in a proof of concept. The specific Better Auth email flow and the transactional email delivery provider remain open decisions.

## WarEra verification flow (Phase 2/3)

1. User registers/signs in with email using Better Auth.
2. User enters the WarEra API key provided by the game (warera.io) in their profile.
3. User proves account ownership by modifying one of their WarEra company names to include `EL-Suite`.
4. The platform verifies the change through the WarEra API.

Discord may be used only as optional OAuth linking in a future integration. Discord must not be used for validation or authorization.

## Included files

- `AGENTS.md` — permanent instructions for OpenCode.
- `TECH-STACK.md` — approved technology decisions.
- `PROJECT-REQUIREMENTS.md` — scope and requirements for Phase 1.
- `ARCHITECTURE.md` — proposed application structure and boundaries.
- `SECURITY.md` — security and privacy requirements.
- `DEVELOPMENT-WORKFLOW.md` — TDD, Git and release workflow.
- `ROADMAP.md` — staged implementation plan.
- `DECISIONS.md` — decisions made and items still requiring validation.
- `opencode.json` — OpenCode project configuration.
- `.opencode/agents/` — Planner, Coder, Auditor and specialist subagents.

## How to use

1. Extract this folder into your local `WarEra-EL-Suitee` project directory.
2. Open that project directory in OpenCode Desktop.
3. Check that OpenCode detects the project configuration and agents.
4. Start with the Planner agent and ask it to inspect the repository and prepare the first implementation plan.
5. Do not begin feature implementation until the owner approves the plan.

The documents describe the approved baseline. They do not claim that external integrations have already been tested or configured.
