# Architecture — WarEra Elections

## 1. Architectural style

Use a modular monolith for the initial platform. Do not introduce microservices.

Astro owns routing, SSR pages and server endpoints. Shared application services are separated from page components. Future mini-applications are isolated by module boundaries.

## 2. High-level request flow

Browser
→ Cloudflare Worker running Astro SSR
→ route/action validation
→ Better Auth session validation and authorization
→ application service
→ repository/data-access layer (Drizzle for application data; Better Auth database integration for auth data)
→ Cloudflare D1

External WarEra or Discord requests, when implemented, must be made from server-side integration modules.

## 3. Proposed source structure

The exact structure may be refined by the Planner before implementation, but preserve these boundaries:

```text
src/
  components/
    layout/
      Header.astro
      Footer.astro
      AppShell.astro
    dashboard/
    profile/
    ui/
  modules/
    dashboard/
    elections/          # future module; no Phase 1 business logic
    community/          # future module
    statistics/         # future module
  lib/
    auth/
    database/
      client.ts
      schema/
      repositories/
    i18n/
    validation/
    warera/             # integration boundary; future implementation
    discord/            # integration boundary; future implementation
  pages/
    index.astro
    login/
    profile/
    api/
  styles/
  tests/
```

Keep framework-specific code at the edges. Business rules should be testable without rendering Astro pages.

## 4. Authentication boundaries

- Guest nickname is browser convenience state only.
- Registered account identity comes from a validated server session.
- The server derives the current user from the session; never trust a client-supplied account ID.
- Better Auth is the registered-account authentication authority; user identity and session data are persisted in the project's D1 database.
- The Astro server exposes Better Auth's request handler through the appropriate auth route and resolves the current session server-side.
- The exact email authentication flow and transactional email provider remain configurable decisions.
- Discord linking and WarEra credential handling are separate optional integrations; neither is a substitute for Better Auth account authentication.

## 5. Database boundaries

- Drizzle schema is the source of truth for application-owned data structures.
- Better Auth owns the shape and lifecycle of its authentication tables; those tables live in the same D1 database.
- The Planner must document how Better Auth schema generation/migrations and Drizzle application migrations are coordinated, reviewed and applied. Do not let two migration systems silently overwrite one another.
- Migrations are checked into Git.
- Repository functions own database reads/writes.
- Route handlers must not contain ad hoc SQL or duplicate data-access logic.
- Local and production D1 bindings must be distinct.

Authentication tables (for example, user, session, account and verification) are defined by the selected Better Auth configuration/version. Do not independently recreate these tables as application entities.

Application-owned profile data should reference the Better Auth user identifier through a foreign key where appropriate. Avoid duplicating authentication fields in a separate users table unless a documented requirement justifies it. Better Auth verification tokens/codes must not be exposed in logs or client-visible errors; follow the selected flow's expiry, one-time-use and rate-limiting requirements.

## 6. Mini-application model

The dashboard is a launcher and shared shell, not a monolithic page containing every feature.

Each future mini-app should define:
- route namespace;
- navigation metadata;
- required permissions;
- service dependencies;
- tests;
- translations.

A future module must not bypass shared authentication, authorization, logging or validation policies.

## 7. ECharts

Keep chart generation behind a server-side chart service. Phase 1 only needs a compatibility proof of concept if charting is not yet visible in the dashboard. Generate static SVG and sanitize/validate generated output before returning it.

## 8. Runtime validation gates

Before committing to production:
- verify Astro adapter and Workers runtime;
- verify D1 local/remote binding separation;
- verify Drizzle migrations;
- verify email delivery provider;
- verify ECharts SVG SSR inside Workers before using it;
- verify any WarEra API assumptions against real documented behavior.
