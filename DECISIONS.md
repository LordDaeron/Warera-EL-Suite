# Architecture Decisions and Open Questions

## Approved decisions

| ID | Decision |
|---|---|
| ADR-001 | Astro with SSR |
| ADR-002 | Tailwind CSS |
| ADR-003 | TypeScript strict mode |
| ADR-004 | Apache ECharts with static server-rendered SVG |
| ADR-005 | Locales: `pt-PT` default, `es`, `en` |
| ADR-006 | Cloudflare D1 database |
| ADR-007 | Drizzle ORM and Drizzle Kit |
| ADR-008 | TDD methodology |
| ADR-009 | Local development on Windows 11; GitHub source control; Cloudflare deployment |
| ADR-010 | Use Cloudflare free-tier services while sufficient; no paid services without owner approval |
| ADR-011 | Guest entry using WarEra nickname stored in localStorage; guest is unverified |
| ADR-014 | Initial product is a modular dashboard/platform shell; elections are a future mini-app |
| ADR-015 | OpenCode team: Planner, Coder, Auditor, plus bounded specialist subagents |
| ADR-018 | Phase 2 authentication uses only the personal WarEra API key (warera.io): the server derives the authenticated WarEra `userId`, binds a server-managed session to it in D1, reads enterprises via `company.getCompanies`, selects the first enterprise returned by the query (authentication fails if there are none), asks the user to append `EL-Suite` to that enterprise's name, and verifies the change server-side. Drizzle manages all application tables; the key is stored encrypted with a versioned Worker secret. Phase 1 has no authentication. |

## Open questions - must be resolved before relevant implementation

1. **WarEra identity verification (authenticated ownership proof):** Which documented WarEra API operation, authenticated with the user's own API key, ties the key to the account's `userId` and confirms the `EL-Suite` phrase appended to the first enterprise's name?
   - *Observed evidence (checked 2027-01-02):* `GET /trpc/<procedure>?input=<URL-encoded JSON>`; `company.getCompanies` returns `result.data.items` as an ordered list of company IDs (empty list when the user has none); `company.getById` returns `name` and `user`; protected procedures such as `transaction.getPaginatedTransactions` return `401 API token required` without a valid `x-api-key`. The company endpoints are public and return 200 even with an invalid `x-api-key`, so they cannot prove ownership by themselves.
   - *Constraint:* the public OpenAPI (`https://api2.warera.io/openapi.json`, v0.17.4-beta, 39 procedures) identifies no authenticated "current user" or company-rename procedure, and WarEra Terms of Use §9.6 permits only documented endpoints without prior written authorization.
   - *Still unresolved:* the exact authenticated verification call/criteria. The flow is documented conditionally; do not implement it against undocumented endpoints until confirmed by WarEra documentation or written permission.
2. **WarEra API key:** Confirm official format/variants, authentication header, scopes/permissions, expiry/revocation and rate limits.
   - *Observed evidence (2026-04-01, confirmed 2027-01-02):* a working key had format `wae_` + 64 hex chars (68 chars total); `transaction.getPaginatedTransactions` returned 401 without key / with invalid key, and 200 with the provided key using `x-api-key`; `Authorization: Bearer` and raw `Authorization` returned 401 in the same test. A key is private, revocable, and identifies requests on behalf of the account (`https://warera.io/en/articles/api-and-token-3d6872`).
   - *Still unresolved:* official spec, whether other auth headers are supported, scope model, rotation/expiry and rate limits.
3. **Application URL/domain:** Select the production domain and local callback URLs.
4. **Privacy/legal:** Define privacy notice, data retention and account deletion process before public registration; define account recovery without a second credential.
5. **ECharts runtime:** Prove static SVG rendering works inside Cloudflare Workers.
6. **Expected usage:** Estimate active users and peak requests to check Cloudflare free-tier suitability.

## Rules

- Open questions are not permission to guess.
- The Planner may research and recommend options.
- The owner makes final decisions.
- Update this file when a decision is approved.
