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
| ADR-012 | Better Auth for registered-account authentication; auth records stored in Cloudflare D1. Email flow/provider remain open. |
| ADR-013 | Discord is optional account linking and future bot integration, not mandatory login |
| ADR-014 | Initial product is a modular dashboard/platform shell; elections are a future mini-app |
| ADR-015 | OpenCode team: Planner, Coder, Auditor, plus bounded specialist subagents |
| ADR-016 | Better Auth is the authentication library; use the same D1 database as the application. Prefer native D1 support, with Drizzle retained for application data. Validate migration coordination in a proof of concept. |

## Open questions — must be resolved before relevant implementation

1. **Better Auth email flow/provider:** Choose email/password, magic link or OTP as appropriate, and select the transactional email provider. Compare free quotas, sender-domain requirements, data processing terms and reliability.
2. **WarEra identity verification:** Which documented WarEra API operation proves that a user owns the supplied game account?
3. **WarEra API key:** Confirm exact length, format, authentication header, scopes/permissions, expiry/revocation and rate limits.
4. **Discord linking:** Confirm OAuth application ownership, redirect URLs, scopes and whether guild membership is required for all users or only selected features.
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
