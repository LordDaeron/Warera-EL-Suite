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

Do not implement authentication, user profiles, election voting, or advanced WarEra API features in Phase 1 unless separately approved.

## 3. User types and access

### 3.1 Guest (Phase 1)

A guest:
- can enter a WarEra nickname;
- can access the public dashboard;
- can browse public platform areas and future public app listings;
- has the nickname remembered in localStorage;
- can leave guest mode or replace the nickname.

A guest is not an authenticated account. The nickname is user-supplied and may be changed or impersonated. It must not be used for authorization, ownership claims, voting or private data.

### 3.2 Authenticated WarEra user (Phase 2)

Phase 2 introduces authentication using only the personal WarEra API key provided by the game (warera.io). Phase 1 must not implement this flow, but the platform shell must leave room for it.

An authenticated user (Phase 2):
- enters their WarEra API key;
- is authenticated server-side from the validated key, with the WarEra `userId` bound to a server-managed session in D1;
- reads their enterprises via `company.getCompanies` and sees the first enterprise returned by the query; if no enterprises exist, authentication fails;
- is asked to append the phrase `EL-Suite` to that enterprise's name;
- is verified only after the server confirms the change through a documented, authenticated WarEra API mechanism;
- can sign in and sign out and view their verified status.

The exact authenticated operation that ties the key to the `userId` and confirms the enterprise-name change is an open decision pending authoritative WarEra documentation or written permission. Drizzle remains the ORM for all application-owned tables.

## 4. Dashboard and application shell

The application shell must contain:

### Header
- Platform name/logo placeholder.
- Current guest nickname indicator (when set).
- Language selector.
- Account action on the right: a non-functional "Sign in with WarEra" placeholder or link marked as planned for Phase 2 (no real auth flow in Phase 1).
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

Profile functionality is Phase 2 scope. When implemented (with explicit owner approval):
- A user signs in by entering their personal WarEra API key provided by the game (warera.io).
- The platform reads the user's enterprises via `company.getCompanies` and selects the first enterprise returned by the query; if there are none, authentication fails.
- The platform shows that enterprise's exact current name and asks the user to append the phrase `EL-Suite` to it.
- WarEra account ownership is verified only after the server confirms the change through a documented, authenticated WarEra API mechanism that ties the key owner to the enterprise. A valid key or public lookup alone is not sufficient ownership proof.
- A user can see their verified status and WarEra API key status (configured/not configured), with the key never shown in plaintext.

Do not create a fake connected/verified status for integrations that are not implemented.

Profile ownership is determined by the authenticated server session bound to the WarEra `userId`, never by a user ID supplied by the browser.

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
7. No authentication, registration, login, session or profile flow is implemented in Phase 1 (only a planned placeholder may be shown).
8. No protected authenticated routes exist in Phase 1; public routes work without a session.
9. The project structure and documentation keep Phase 2 auth boundaries clear (WarEra API key + D1; the exact authenticated ownership-proof operation still open pending authoritative documentation or written permission).
10. Automated tests cover guest behavior, locale behavior, shell rendering and the absence of real auth flows in Phase 1.
11. Lint, typecheck, tests and production build pass.
12. No production deployment or paid service is activated without owner approval.

## 10. Out of scope for Phase 1

- WarEra API-key authentication, encrypted key storage, sessions and authenticated profile routes (Phase 2).
- Election creation, voting, Borda count and results.
- Automatic WarEra account verification or WarEra API key storage/verification flows (requires Phase 2 + confirmed authenticated API mechanism).
- Persisting WarEra API keys before encryption and verification are implemented.
- Paid Cloudflare services.
- Authentication methods other than the WarEra API key.
