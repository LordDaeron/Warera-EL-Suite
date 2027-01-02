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
- Drizzle schema is the source of truth for all application-owned tables, including session and challenge state in Phase 2.
- Keep all migrations version-controlled and tested. Avoid ad hoc production schema changes.

## 7. Identity and authentication

### Guest access

- A visitor can enter a WarEra nickname.
- Store the nickname in browser `localStorage` for convenience.
- Guest mode is not authentication and does not prove ownership of the WarEra account.
- Guest access is limited to public, non-sensitive features.
- Never authorize voting, profile ownership, administration or private data access based only on a nickname or localStorage value.

### WarEra API-key account (Phase 2)

The personal WarEra API key provided by the game (warera.io) is the sole authentication credential. All authentication decisions are made server-side.

- The server validates the key against the WarEra API, derives the authenticated WarEra `userId`, and binds a server-managed session to that `userId` in D1. Use secure cookies with `HttpOnly`, `Secure` and appropriate `SameSite` attributes; protect state-changing requests against CSRF and apply rate limiting.
- Authentication and ownership verification flow: the user enters the key; the server reads the user's enterprises via `company.getCompanies` and selects the first enterprise returned by the query; if there are no enterprises, authentication fails. The platform displays that enterprise's exact current name and asks the user to append the phrase `EL-Suite` to it. The server then verifies the change through a confirmed, authenticated WarEra API mechanism that ties the key owner to the enterprise. A valid key or a public lookup alone is not ownership proof.
- **Conditional boundary:** the exact authenticated operation that ties the key to the `userId` and confirms the enterprise-name change remains an open decision, because the public OpenAPI does not document it and WarEra Terms of Use §9.6 permits only documented endpoints without prior written authorization. Do not implement or assume undocumented endpoints before confirmation.

### WarEra account and API key

The profile may later store a WarEra nickname and a personal WarEra API key.

- **Observed evidence (2026-04-01, WarEra API v0.17.4-beta):** a working key example was observed in the format `wae_` + 64 hexadecimal characters (68 chars total). Treat this as evidence, not a final spec; confirm accepted format/variants with authoritative WarEra documentation before strict validation.
- **Official article (2026-08-17, `https://warera.io/en/articles/api-and-token-3d6872`):** the API token is a private credential that identifies and authorizes requests on behalf of the account, and can be revoked or regenerated.
- Verify account ownership using a confirmed, authenticated WarEra API mechanism before treating the account as verified. A valid API key alone is not proof of account ownership.
- Ownership verification flow (Phase 2): after the user enters their WarEra API key, the platform reads the enterprises, selects the first enterprise returned by the query (authentication fails if there are none), shows its exact current name, and asks the user to append `EL-Suite` to that name; the platform then verifies the change via the WarEra API using a confirmed server-side, authenticated mechanism.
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
- Company endpoints observed in spec: `company.getCompanies` (`userId`, pagination) and `company.getById` (`companyId`). Confirmed 2027-01-02: `company.getCompanies` returns `result.data.items` as an ordered list of company IDs (`[]` when the user owns none), and `company.getById` returns `name` and `user`. Both are public and respond 200 even with an invalid `x-api-key`, so they are not ownership proof by themselves.
- The public OpenAPI spec does not expose `securitySchemes`/global auth. A protected endpoint (`transaction.getPaginatedTransactions`) returned `401 UNAUTHORIZED` without auth and `200` with the provided key in `x-api-key` header (evidence of header name); `Authorization: Bearer <key>` and raw `Authorization` returned `401` in the same test. Do not treat this as full auth documentation.

Treat this as observed evidence, not a complete contract. Verify actual procedures, input encoding, authentication, scopes, rate limits and response schemas from authoritative WarEra documentation before coding. Create an isolated WarEra client module. All authenticated requests must be made server-side. Validate/sanitize external API responses before use (treat as untrusted input).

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

Never commit `.env` files, API keys, encryption keys, session secrets or production credentials.

## 11. Constraints

Do not introduce React, Supabase, PostgreSQL, Bun, D3.js, Docker or a separate SQLite server unless the owner explicitly approves a documented change. The approved chart library is Apache ECharts, not D3.

Do not change the stack silently. Any incompatibility must be demonstrated with a reproducible proof of concept and presented to the owner with options and consequences.
