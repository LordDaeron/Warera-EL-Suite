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
- Planned "Sign in with WarEra" placeholder only (no real auth flow).

Exit criteria: guest can enter and use public dashboard; layout/locale/guest tests pass; no authentication or profile routes implemented.

## Phase 2 - WarEra API-key authentication and ownership verification

- Confirm the documented, authenticated WarEra API operation that ties an API key to its `userId` and verifies the enterprise-name challenge (Terms of Use §9.6 requires documented endpoints or prior written authorization).
- Implement the isolated server-side WarEra client (`GET /trpc/<procedure>?input=<URL-encoded JSON>`, header validation, timeouts, response validation, rate-limit handling).
- User enters their personal WarEra API key; server validates it and derives the authenticated WarEra `userId`.
- Read enterprises via `company.getCompanies` and select the first enterprise returned by the query; if none exist, authentication fails.
- Show the exact current name of that enterprise and ask the user to append `EL-Suite`.
- Verify the name change server-side through the confirmed authenticated mechanism; only then mark the account verified and establish a server-managed session bound to the WarEra `userId` in D1.
- Encrypt the API key with reversible authenticated encryption using a versioned key in Cloudflare Worker secrets; never return the plaintext key.
- Add CSRF protections, trusted-origin checks, rate limiting and sign-out/session revocation.
- Display verified status and key configuration state (never plaintext).

Exit criteria: end-to-end WarEra API-key authentication and ownership verification work in a configured test environment; encrypted persistence and Drizzle migrations are reproducible; authorization, CSRF and negative-case tests pass.

## Phase 3 - Profile and verified account status

- Profile display with verified/unverified state and WarEra API key status.
- Preferred WarEra nickname display with explicit unverified/verified state.
- Sign-out and session invalidation controls.

Exit criteria: user can view their status, manage their session and sign out; no false claims of connected integrations.

## Phase 4 - External integrations (separate approval)

- Verify WarEra API procedures, authentication, scopes and rate limits against authoritative documentation.
- Implement encrypted API-key rotation and revocation handling.

Exit criteria: integrations validated with tests and security review.

## Phase 5 - Future mini-applications

- Elections module and Borda voting rules.
- Newcommers sweep.
- MU Operational Readiness Commanding officer.

Each module requires its own approved requirements, threat model, tests and plan.
