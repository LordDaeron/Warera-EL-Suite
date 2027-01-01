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
| ADR-012 | Better Auth for registered-account email authentication in Phase 2; auth records stored in Cloudflare D1. Better Auth is the auth provider (decided). Email flow and transactional email delivery provider remain open. Phase 1 has no authentication. |
| ADR-013 | Discord OAuth may be used only as optional account linking in a future integration; Discord must not be used for validation or authorization. Discord bots are future scope. |
| ADR-014 | Initial product is a modular dashboard/platform shell; elections are a future mini-app |
| ADR-015 | OpenCode team: Planner, Coder, Auditor, plus bounded specialist subagents |
| ADR-016 | Better Auth is the authentication library; use the same D1 database as the application. Prefer native D1 support, with Drizzle retained for application data. Validate migration coordination in a proof of concept. |
| ADR-017 | WarEra account ownership verification flow (Phase 2/3): after email registration/login and API key entry in profile, user proves ownership by modifying one of their WarEra company names to include `EL-Suite`; the platform verifies the change via WarEra API. |

## Open questions - must be resolved before relevant implementation

1. **Better Auth email flow and transactional email delivery provider:** The authentication provider/library is Better Auth (decided). Choose the Better Auth email flow (email/password, magic link or OTP) and select a transactional email delivery provider for verification/passwordless messages. Compare free quotas, sender-domain requirements, data processing terms and reliability. Do not replace Better Auth with another auth provider without owner approval.
2. **WarEra identity verification (ownership proof):** Which documented WarEra API operation(s), authenticated with the user's own WarEra API key, prove that the user owns the supplied game account and can read/confirm the company-name change (`EL-Suite`) challenge?
   - *Observed evidence (2026-04-01, OpenAPI v0.17.4-beta):* `search.searchAnything` resolves username -> user IDs; `user.getUserById` reads a user by `userId` (not username); `company.getCompanies` can list companies by `userId`; `company.getById` reads a company by `companyId`. These appear usable for lookup/verification checks, but the public OpenAPI does not document an ownership-proof/"current user" endpoint.
   - *Still unresolved:* the exact authenticated ownership-proof mechanism and the exact company-rename verification call/criteria.
3. **WarEra API key:** Confirm official format/variants, authentication header, scopes/permissions, expiry/revocation and rate limits.
   - *Observed evidence (2026-04-01):* a working key had format `wae_` + 64 hex chars (68 chars total). A protected endpoint (`transaction.getPaginatedTransactions`) returned 401 without key / with invalid key, and 200 with the provided key using `x-api-key`; `Authorization: Bearer` and raw `Authorization` returned 401 in the same test. Public endpoints returned 200 without auth.
   - *Still unresolved:* official spec, whether other auth headers are supported, scope model, rotation/expiry and rate limits.
4. **Discord OAuth linking (optional, future):** Confirm OAuth application ownership, redirect URLs and minimal scopes for identity linking only. Discord must not be used for validation or authorization.
5. **Better Auth migration workflow:** Prove how Better Auth's native D1 schema and Drizzle application migrations are generated, reviewed, tested and applied without conflicts. Keep both in version control.
6. **Application URL/domain:** Select the production domain and local callback URLs.
7. **Privacy/legal:** Define privacy notice, data retention and account deletion process before public registration.
8. **ECharts runtime:** Prove static SVG rendering works inside Cloudflare Workers.
9. **Expected usage:** Estimate active users and peak requests to check Cloudflare free-tier suitability.

## Rules

- Open questions are not permission to guess.
- The Planner may research and recommend options.
- The owner makes final decisions.
- Update this file when a decision is approved.
