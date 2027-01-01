# Project Roadmap

## Phase 0 — Repository and environment validation

- Inspect Windows/Node/npm/Git environment.
- Initialize Git repository and GitHub remote (owner-controlled).
- Add project documentation and OpenCode agent configuration.
- Scaffold Astro SSR with Cloudflare adapter.
- Configure Tailwind and TypeScript strict mode.
- Configure local D1, Drizzle and migrations.
- Configure Vitest and Cloudflare test runtime.
- Establish lint, typecheck, build scripts.

Exit criteria: clean local build and tests; no production deployment.

## Phase 1 — Platform shell and dashboard

- Shared responsive header.
- Shared footer.
- Dashboard landing page.
- Modular mini-app launcher.
- Placeholder cards for future applications.
- `pt-PT` default and `es`/`en` translations.
- Guest nickname entry and localStorage persistence.
- Clear guest/unverified status.

Exit criteria: guest can enter and use public dashboard; layout and locale tests pass.

## Phase 2 — Better Auth accounts

- Build a small proof of concept for Better Auth on Astro SSR + Cloudflare Workers + D1.
- Prefer Better Auth's native D1 database support; evaluate its Drizzle adapter only if a concrete need emerges.
- Define how Better Auth authentication-table migrations are generated, reviewed and coordinated with Drizzle application migrations.
- Select the email authentication flow (email/password, magic link or OTP) and transactional email provider after checking free-tier terms, sender-domain requirements and privacy.
- Implement registration/login, email verification as required by the chosen flow, secure sessions and logout.
- Add rate limits, trusted-origin and CSRF protections.
- Persist user/account/session/verification records in the same D1 database used by the application.

Exit criteria: end-to-end authentication works in a configured test environment; D1 persistence and migration workflow are reproducible; authorization and session tests pass.

## Phase 3 — Profile foundation

- Profile display and editing.
- Email verification status.
- WarEra nickname field with explicit unverified/verified state.
- Discord linking placeholder/status until OAuth integration is approved.
- WarEra API-key status placeholder until secure storage and ownership verification are implemented.

Exit criteria: user can edit permitted profile fields; no false claims of connected integrations.

## Phase 4 — External integrations (separate approval)

- Verify WarEra API documentation, authentication and account ownership verification.
- Implement WarEra client and server-side credential handling.
- Implement encrypted API-key storage and rotation.
- Implement optional Discord OAuth account linking.
- Verify Discord guild membership where required.
- Evaluate Discord bot architecture.

Exit criteria: integrations validated with tests and security review.

## Phase 5 — Future mini-applications

- Elections module and Borda voting rules.
- Community tools.
- Statistics and WarEra data visualizations.
- Discord bots.

Each module requires its own approved requirements, threat model, tests and plan.
