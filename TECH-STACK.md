# WarEra EL-Suite — Technical Stack

**Status:** Approved baseline; individual integrations remain subject to proof-of-concept validation.  
**Development OS:** Windows 11  
**Default application locale:** `pt-PT`  
**Deployment target:** Cloudflare Workers  
**Repository:** GitHub

## 1. Approved stack

| Concern | Technology |
|---|---|
| Web framework | Astro |
| Rendering | Server-Side Rendering (SSR) |
| Language | TypeScript, strict mode |
| Styling | Tailwind CSS |
| Runtime and hosting | Cloudflare Workers |
| Astro adapter | `@astrojs/cloudflare` |
| Database | Cloudflare D1 |
| ORM | Drizzle ORM |
| Schema migrations | Drizzle Kit |
| Charts | Apache ECharts |
| Chart output | Static SVG rendered server-side |
| Application locales | `pt-PT`, `es`, `en` |
| Unit/integration tests | Vitest |
| Workers/D1 test runtime | Cloudflare Vitest integration |
| End-to-end tests | Playwright |
| Linting | ESLint |
| Formatting | Prettier |
| Version control | Git |
| Remote repository | GitHub |
| AI coding environment | OpenCode Desktop |
| AI model provider | Munito |

Use npm unless a concrete compatibility reason requires another package manager. Commit the lockfile.

## 2. Cloudflare-first and free-tier policy

Develop locally on the owner's Windows 11 computer, commit to GitHub, and deploy to Cloudflare.

Use Cloudflare free-plan services while their quotas and capabilities are sufficient. Do not activate paid services, paid plans, paid add-ons or unexpected billing without explicit owner approval.

Potential services:
- Workers: Astro SSR runtime.
- D1: relational database.
- Workers secrets: confidential runtime configuration.
- KV, R2, Turnstile and other services: only if a documented requirement justifies them and their current free-tier terms are checked.

Free-tier limits can change. Before deployment, verify current quotas, runtime compatibility, account requirements and regional availability. Design graceful handling for quota exhaustion.

## 3. Application rendering and UI

- Astro SSR is the default rendering model.
- Use server rendering for authenticated and personalized routes.
- Use client-side JavaScript only where interaction requires it.
- Tailwind CSS is the styling system.
- Build a shared responsive application shell: header, main content area and footer.
- Mini-applications must be modular and must reuse shared platform services.

## 4. Charts

Use Apache ECharts to generate static SVG on the server.

- No interactive charts in Phase 1.
- No browser Canvas rendering in the initial chart approach.
- Before adopting ECharts broadly, create a proof of concept that imports ECharts and renders SVG inside the actual Cloudflare Workers runtime.
- If the proof of concept fails, report the incompatibility and propose alternatives; do not silently replace ECharts.

## 5. Internationalization

Supported locales:
- `pt-PT` — default.
- `es`.
- `en`.

All user-facing strings must be translatable. Do not hardcode interface text in page or component logic. Use locale-aware formatting for dates, times and numbers. Define a fallback strategy for missing translations.

## 6. Database

Use Cloudflare D1 with Drizzle ORM and Drizzle Kit.

- Use a local D1 database for local development and tests.
- Use a separate Cloudflare D1 database for production.
- Never point local development or automated tests at production.
- Keep schema definitions and migrations in version control.
- Use migrations for schema changes; do not rely on manual production edits.
- Keep database access in a dedicated data-access layer.
- Better Auth owns its authentication tables in the same D1 database; Drizzle remains the ORM for application-owned tables.
- Keep both authentication-schema and application-schema migrations version-controlled and tested. Avoid ad hoc production schema changes.

## 7. Identity and authentication

### Guest access

- A visitor can enter a WarEra nickname.
- Store the nickname in browser `localStorage` for convenience.
- Guest mode is not authentication and does not prove ownership of the WarEra account.
- Guest access is limited to public, non-sensitive features.
- Never authorize voting, profile ownership, administration or private data access based only on a nickname or localStorage value.

### Email account

Use **Better Auth** as the authentication library for registered accounts. Persist Better Auth's user, account, session and verification records in the project's Cloudflare D1 database.

Preferred initial integration: Better Auth's native Cloudflare D1 database support, using the D1 binding on the server. Keep Drizzle ORM and Drizzle Kit for the application's other tables and migrations. Do not assume Better Auth's native D1 adapter and Drizzle migrations can manage each other's schema automatically. The Planner must define and test a safe, version-controlled migration workflow for both sets of tables before implementation.

A Drizzle adapter for Better Auth may be evaluated only if a concrete compatibility or migration need justifies it. Do not add a second database. Confirm the current Better Auth version, Astro SSR/Cloudflare Workers runtime compatibility, required Node compatibility settings, cookie/session behavior and migration workflow with a small proof of concept before locking implementation details.

The account sign-in experience remains email-based (Phase 2). Better Auth is the approved authentication provider/library. The exact Better Auth email flow (for example, email/password, magic link or OTP) and the transactional email delivery provider remain open decisions. A transactional email delivery provider is required for email verification and/or passwordless flows; compare free-tier terms, sender-domain requirements, privacy and reliability. Do not assume Cloudflare Workers sends transactional email by itself and do not treat Workers/email delivery as the authentication provider.

Use server-managed sessions and secure cookies. Prefer `HttpOnly`, `Secure` and appropriate `SameSite` settings. Protect state-changing requests against CSRF. All authorization decisions must be made server-side using the validated Better Auth session.

### Optional Discord OAuth linking (future)

Discord OAuth may be used only as an optional account-linking integration in the future. It is not required to register or use the platform.

Discord must not be used for validation or authorization. Discord bots are future scope and must not be built in Phase 1.

### WarEra account and API key

The profile may later store a WarEra nickname and a personal WarEra API key.

- **Observed evidence (2026-04-01, WarEra API v0.17.4-beta):** a working key example was observed in the format `wae_` + 64 hexadecimal characters (68 chars total). Treat this as evidence, not a final spec; confirm accepted format/variants with authoritative WarEra documentation before strict validation.
- Verify account ownership using a confirmed, authenticated WarEra API mechanism before treating the account as verified. A valid API key alone is not proof of account ownership.
- Ownership verification flow (Phase 2/3): after the user enters their WarEra API key, the platform asks the user to modify one of their WarEra company names by adding `EL-Suite`; the platform then verifies the change via the WarEra API using a confirmed server-side mechanism.
- Never trust a nickname supplied by the browser as proof of identity.
- Encrypt the API key before persistence in D1 (reversible authenticated encryption; not a hash). Decrypt only server-side immediately before calling WarEra, keep in memory only as needed.
- Keep encryption keys in Cloudflare Worker secrets.
- Never return the stored key to the browser; display only a configured/not-configured state or a masked indicator.
- Do not log API keys or expose them in errors.
- Validate actual WarEra API authentication, endpoints, limits and account-verification capabilities before implementation.

## 8. External integrations

WarEra API base URL: `https://api2.warera.io`.

**Observed evidence (2026-04-01):**
- OpenAPI spec: `https://api2.warera.io/openapi.json` (reported `v0.17.4-beta`); Swagger UI: `https://api2.warera.io/docs/`.
- The spec states: "WarEra tRPC API endpoints. Please notice that every call is in GET and not POST." Observed calls use `GET /trpc/<procedure>?input=<URL-encoded JSON>`.
- `search.searchAnything` accepts `{ "searchText": string }` and returns matching IDs (useful to resolve username -> `userId`).
- `user.getUserById` accepts `{ "userId": string }` (ObjectId-like ID, not username). Passing a username as `userId` fails.
- Company endpoints observed in spec: `company.getCompanies` (`userId`, pagination) and `company.getById` (`companyId`).
- The public OpenAPI spec does not expose `securitySchemes`/global auth. A protected endpoint (`transaction.getPaginatedTransactions`) returned `401 UNAUTHORIZED` without auth and `200` with the provided key in `x-api-key` header (evidence of header name); `Authorization: Bearer <key>` and raw `Authorization` returned `401` in the same test. Do not treat this as full auth documentation.

Treat this as observed evidence, not a complete contract. Verify actual procedures, input encoding, authentication, scopes, rate limits and response schemas from authoritative WarEra documentation before coding. Create an isolated WarEra client module. All authenticated requests must be made server-side. Validate/sanitize external API responses before use (treat as untrusted input).

Discord OAuth linking is a future integration only (optional). Discord must not be used for validation or authorization. Discord bots are future integrations and must remain out of Phase 1. Keep their boundaries modular.

## 9. Testing and quality

TDD is mandatory.

Expected tools:
- Vitest for unit and integration tests.
- Cloudflare's Vitest integration for Workers/D1 runtime testing.
- Playwright for end-to-end browser tests.
- TypeScript strict mode.
- ESLint.
- Prettier.

Tests must cover authorization boundaries and negative cases, not only happy paths. Do not claim a test passed unless it was actually run and its result inspected.

## 10. CI/CD

Use GitHub for source control. Add GitHub Actions for automated checks when the repository is initialized.

A deployment workflow must:
- run linting, type checking, tests and production build;
- use protected secrets;
- deploy only to the intended Cloudflare environment;
- require owner approval for production deployment until the owner explicitly authorizes automation.

Never commit `.env` files, API keys, OAuth secrets, encryption keys, session secrets or production credentials.

## 11. Constraints

Do not introduce React, Supabase, PostgreSQL, Bun, D3.js, Docker or a separate SQLite server unless the owner explicitly approves a documented change. The approved chart library is Apache ECharts, not D3.

Do not change the stack silently. Any incompatibility must be demonstrated with a reproducible proof of concept and presented to the owner with options and consequences.
