# WarEra Elections — Project Requirements

**Document status:** Phase 1 scope  
**Application default language:** European Portuguese (`pt-PT`)

## 1. Product vision

WarEra Elections is a modular web platform for a WarEra community. The platform will contain multiple independent mini-applications that share a common shell and common account/profile services.

The election system is one future mini-application. It is not part of the initial implementation.

## 2. Phase 1 objective

Build the initial platform foundation:
1. Astro SSR application.
2. Shared header, main content area and footer.
3. Dashboard landing page.
4. Guest entry using a WarEra nickname stored locally.
5. Registered-account authentication using Better Auth, with authentication records stored in Cloudflare D1.
6. User profile page and profile editing foundation.
7. D1 database and Drizzle schema/migrations.
8. Modular structure ready for future mini-applications.
9. Automated tests and local Cloudflare development workflow.

Do not implement election voting, Discord bots, or advanced WarEra API features in Phase 1 unless separately approved.

## 3. User types and access

### 3.1 Guest

A guest:
- can enter a WarEra nickname;
- can access the public dashboard;
- can browse public platform areas and future public app listings;
- has the nickname remembered in localStorage;
- can leave guest mode or replace the nickname.

A guest is not an authenticated account. The nickname is user-supplied and may be changed or impersonated. It must not be used for authorization, ownership claims, voting or private data.

### 3.2 Registered email user

A registered user:
- can register with an email address;
- authenticates through the email-based flow configured in Better Auth;
- verifies email ownership when required by the selected Better Auth flow;
- can sign in and sign out;
- has a server-managed session;
- can view and edit their profile;
- may later link Discord and a verified WarEra account.

Email authentication must not depend on Discord. Better Auth manages registered-account identity and sessions; its user, account, session and verification records are persisted in the project's Cloudflare D1 database. Drizzle remains the ORM for application-owned tables. The exact email flow and transactional email provider are still to be selected.

## 4. Dashboard and application shell

The application shell must contain:

### Header
- Platform name/logo placeholder.
- Current guest nickname or registered-user indicator.
- Language selector.
- Account action on the right: sign in/register for guests; profile menu/sign out for registered users.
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

## 5. Profile

A registered user can:
- view their email and verification status;
- set or edit their preferred WarEra nickname;
- see Discord linking status (not linked in the initial release unless OAuth linking is separately implemented);
- see WarEra API key status (not configured in the initial release unless secure key handling has been implemented);
- update profile fields that are explicitly supported.

Never show a stored API key in plaintext. Do not create a fake connected status for integrations that are not implemented.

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
- Community tools.
- Statistics and WarEra data.
- Discord bot integrations.

These are future placeholders only. Do not implement their business functionality in Phase 1.

## 8. Non-functional requirements

- Responsive on desktop and mobile.
- Accessible semantic HTML and keyboard navigation.
- Server-side authorization for protected routes/actions.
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
7. Better Auth registration/login can be tested end-to-end once the email flow and provider have been selected and configured.
8. Better Auth user, account, session and verification records persist in the project's D1 database.
9. A registered user can sign out and the server invalidates the session.
10. Profile routes enforce ownership using the validated Better Auth server session.
11. Better Auth and application-schema migrations work locally and are version-controlled.
12. Automated tests cover guest behavior, authentication/session behavior, profile authorization and locale behavior.
12. Lint, typecheck, tests and production build pass.
13. No production deployment or paid service is activated without owner approval.

If the email flow/provider selection is not complete, implement only the approved Better Auth integration boundary and test doubles needed for local tests; do not claim production email delivery or end-to-end email authentication is complete.

## 10. Out of scope for Phase 1

- Election creation, voting, Borda count and results.
- Discord bots.
- Discord as mandatory login.
- Automatic WarEra account verification unless the API mechanism is proven and separately approved.
- Persisting WarEra API keys before encryption and verification are implemented.
- Paid Cloudflare services.
- Non-approved third-party authentication platforms.
