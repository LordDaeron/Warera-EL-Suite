# WarEra Elections — Project Documentation

This package contains the initial project specification and OpenCode agent team.

## Authentication decision

Registered accounts use Better Auth, with authentication records stored in the same Cloudflare D1 database as the application. Drizzle remains the ORM for application-owned data. The preferred first integration is Better Auth native D1 support; validate runtime compatibility and coordinate migrations in a proof of concept. The email flow and delivery provider remain open decisions.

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

1. Extract this folder into your local `WarEra-Elections` project directory.
2. Open that project directory in OpenCode Desktop.
3. Check that OpenCode detects the project configuration and agents.
4. Start with the Planner agent and ask it to inspect the repository and prepare the first implementation plan.
5. Do not begin feature implementation until the owner approves the plan.

The documents describe the approved baseline. They do not claim that external integrations have already been tested or configured.
