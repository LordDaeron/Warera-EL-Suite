# WarEra EL-Suite - Project Requirements

**Document status:** Phase 1 scope (Phase 2 auth defined, not implemented in Phase 1)  
**Application default language:** European Portuguese (`pt-PT`)

## 1. Product vision

WarEra EL-Suite is a modular web platform for a WarEra community. The platform will contain multiple independent mini-applications that share a common shell and common account/profile services.

The election system is one future mini-application. It is not part of the initial implementation.

## 2. Phase 1 objective

Build the initial platform foundation with guest-only access (no authentication in Phase 1):
1. Astro SSR application.
2. Shared header, main content area and footer.
3. Dashboard landing page.
4. Guest entry using a WarEra nickname stored locally.
5. Modular structure ready for future mini-applications.
6. Internationalization foundation (`pt-PT` default, `es`, `en`).
7. Automated tests and local Cloudflare development workflow.

Do not implement email authentication, user profiles, election voting, Discord integrations, or advanced WarEra API features in Phase 1 unless separately approved.

## 3. User types and access

### 3.1 Guest (Phase 1)

A guest:
- can enter a WarEra nickname;
- can access the public dashboard;
- can browse public platform areas and future public app listings;
- has the nickname remembered in localStorage;
- can leave guest mode or replace the nickname.

A guest is not an authenticated account. The nickname is user-supplied and may be changed or impersonated. It must not be used for authorization, ownership claims, voting or private data.

### 3.2 Registered email user (Phase 2)

Phase 2 will introduce registered accounts using Better Auth (email authentication). Phase 1 must not implement this flow, but the platform shell must leave room for it.

A registered user (Phase 2):
- can register with an email address;
- authenticates through the email-based flow configured in Better Auth;
- verifies email ownership when required by the selected Better Auth flow;
- can sign in and sign out;
- has a server-managed session;
- can view and edit their profile;
- may later link a verified WarEra account.

Email authentication must not depend on Discord. Better Auth is the approved authentication provider/library and manages registered-account identity and sessions; its user, account, session and verification records are persisted in the project's Cloudflare D1 database. Drizzle remains the ORM for application-owned tables. The specific Better Auth email flow and the transactional email delivery provider are still to be selected.

## 4. Dashboard and application shell

The application shell must contain:

### Header
- Platform name/logo placeholder.
- Current guest nickname indicator (when set).
- Language selector.
- Account action on the right: a non-functional "Sign in / Register" placeholder or link marked as planned for Phase 2 (no real auth flow in Phase 1).
- Responsive mobile layout.

### Main area
- Dashboard welcome area.
- Mini-application cards or entry points.
- Phase 1 may show placeholder cards for future modules, clearly marked as planned or unavailable.
- The shell must allow future routes/modules to use the same header and footer.

### Footer
- Platform name.
- Current application version placeholder.
- Links/placeholders for help, privacy and terms where appropriate.
- Current locale or language selector if not placed in the header.

## 5. Profile (Phase 2 foundation, not implemented in Phase 1)

Profile functionality is Phase 2 scope. When implemented (with explicit owner approval and a selected auth flow):
- A user registers/signs in with email using Better Auth.
- A registered user can view their email and verification status.
- A registered user can set or edit their preferred WarEra nickname.
- A registered user can see WarEra API key status (not configured until secure handling is implemented).
- A registered user enters the WarEra API key provided by the game (warera.io) in their profile.
- WarEra account ownership is verified by a user-confirmed challenge: the user modifies the name of one of their WarEra companies by adding `EL-Suite`, and the platform verifies that the change was made through the WarEra API using a confirmed server-side, authenticated mechanism. A valid key or public lookup alone is not sufficient ownership proof.
- The platform may later support optional Discord OAuth linking (separate future integration), but Discord must not be used for validation or authorization.

Never show a stored API key in plaintext. Do not create a fake connected/verified status for integrations that are not implemented.

Profile ownership is determined by the authenticated server session, never by a user ID supplied by the browser.

## 6. Internationalization

- Default locale: `pt-PT`.
- Supported locales: `pt-PT`, `es`, `en`.
- All interface text must be translated.
- The default first-run experience is European Portuguese.
- Locale selection must be consistent across navigation and page rendering.
- Use a documented fallback when a translation is missing.

## 7. Future mini-applications

The architecture must make it possible to add independent modules without rewriting the platform shell.

Planned future modules may include:
- Elections and ranked voting.
- Newcommers sweep.
- MU Operational Readiness Commanding officer.
- Discord bot integrations (future, separately approved).

These are future placeholders only. Do not implement their business functionality in Phase 1.

## 8. Non-functional requirements

- Responsive on desktop and mobile.
- Accessible semantic HTML and keyboard navigation.
- Server-side authorization for protected routes/actions (when authentication exists in Phase 2+).
- No sensitive credentials in localStorage.
- Local development must be isolated from production.
- Automated tests for core flows.
- Clear loading, empty, success and error states.
- Avoid unnecessary client-side JavaScript.
- Graceful errors when external services are unavailable.

## 9. Phase 1 acceptance criteria

Phase 1 is complete when:

1. The application starts locally using the documented commands.
2. Astro SSR runs using the Cloudflare adapter/runtime.
3. The dashboard renders with shared header and footer.
4. The UI defaults to `pt-PT` and supports `es` and `en`.
5. A visitor can enter a WarEra nickname and return to the dashboard with that nickname remembered locally.
6. Guest state is clearly treated as unverified.
7. No email authentication, registration, login, session or profile flow is implemented in Phase 1 (only a planned placeholder may be shown).
8. No protected authenticated routes exist in Phase 1; public routes work without a session.
9. The project structure and documentation keep Phase 2 auth boundaries clear (Better Auth as auth provider + D1; email flow and transactional email delivery provider still open).
10. Automated tests cover guest behavior, locale behavior, shell rendering and the absence of real auth flows in Phase 1.
11. Lint, typecheck, tests and production build pass.
12. No production deployment or paid service is activated without owner approval.

## 10. Out of scope for Phase 1

- Better Auth registration/login implementation, email verification delivery, sessions and authenticated profile routes (Phase 2).
- Election creation, voting, Borda count and results.
- Discord bots and Discord OAuth implementation.
- Automatic WarEra account verification or WarEra API key storage/verification flows (requires Phase 2 profile + verified API mechanism).
- Persisting WarEra API keys before encryption and verification are implemented.
- Paid Cloudflare services.
- Non-approved third-party authentication platforms.
