# Project Roadmap

## Phase 0 - Repository and environment validation

- Inspect Windows/Node/npm/Git environment.
- Initialize Git repository and GitHub remote (owner-controlled).
- Add project documentation and OpenCode agent configuration.
- Scaffold Astro SSR with Cloudflare adapter.
- Configure Tailwind and TypeScript strict mode.
- Configure local D1, Drizzle and migrations (application schema foundation).
- Configure Vitest and Cloudflare test runtime.
- Establish lint, typecheck, build scripts.

Exit criteria: clean local build and tests; no production deployment.

## Phase 1 - Platform shell and dashboard (guest-only, no authentication)

- Shared responsive header.
- Shared footer.
- Dashboard landing page.
- Modular mini-app launcher.
- Placeholder cards for future applications.
- `pt-PT` default and `es`/`en` translations.
- Guest nickname entry and localStorage persistence.
- Clear guest/unverified status.
- Planned "Sign in / Register" placeholder only (no real auth flow).

Exit criteria: guest can enter and use public dashboard; layout/locale/guest tests pass; no authentication or profile routes implemented.

## Phase 2 - Better Auth email authentication

- Build a small proof of concept for Better Auth on Astro SSR + Cloudflare Workers + D1.
- Prefer Better Auth's native D1 database support; evaluate its Drizzle adapter only if a concrete need emerges.
- Define how Better Auth authentication-table migrations are generated, reviewed and coordinated with Drizzle application migrations.
- Keep Better Auth as the approved authentication provider/library. Select the Better Auth email flow (email/password, magic link or OTP) and a transactional email delivery provider after checking free-tier terms, sender-domain requirements and privacy.
- Implement registration/login with email via Better Auth, email verification as required by the chosen flow, secure sessions and logout.
- Add rate limits, trusted-origin and CSRF protections.
- Persist user/account/session/verification records in the same D1 database used by the application.

Exit criteria: end-to-end email authentication works in a configured test environment; D1 persistence and migration workflow are reproducible; authorization and session tests pass.

## Phase 3 - Profile and WarEra account verification

- Profile display and editing.
- Email verification status.
- WarEra nickname field with explicit unverified/verified state.
- User enters WarEra API key provided by the game (warera.io) in profile.
- Verify WarEra account ownership: user modifies the name of one of their WarEra companies by adding `EL-Suite`, and the platform verifies the change through the WarEra API.
- WarEra API-key status display (never show plaintext key).
- Optional Discord OAuth linking placeholder/status (future integration; OAuth only, no Discord validation/authorization).

Exit criteria: user can register/login via email, edit permitted profile fields, store key securely (when approved/implemented), and complete WarEra ownership verification flow; no false claims of connected integrations.

## Phase 4 - External integrations (separate approval)

- Verify WarEra API documentation, authentication and account ownership verification.
- Implement WarEra client and server-side credential handling.
- Implement encrypted API-key storage and rotation.
- Implement optional Discord OAuth account linking (no Discord validation or authorization; no Discord bots in this phase).
- Evaluate Discord bot architecture separately.

Exit criteria: integrations validated with tests and security review.

## Phase 5 - Future mini-applications

- Elections module and Borda voting rules.
- Newcommers sweep.
- MU Operational Readiness Commanding officer.
- Discord bots.

Each module requires its own approved requirements, threat model, tests and plan.
