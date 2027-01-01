# Architecture — WarEra EL-Suite

## 1. Architectural style

Use a modular monolith for the initial platform. Do not introduce microservices.

Astro owns routing, SSR pages and server endpoints. Shared application services are separated from page components. Future mini-applications are isolated by module boundaries.

## 2. High-level request flow

Browser
→ Cloudflare Worker running Astro SSR
→ route/action validation
→ Better Auth session validation and authorization (Phase 2+; Phase 1 has no auth routes)
→ application service
→ repository/data-access layer (Drizzle for application data; Better Auth database integration for auth data in Phase 2+)
→ Cloudflare D1

External WarEra requests, when implemented, must be made from server-side integration modules. Discord OAuth linking (future, optional) must also be handled server-side; Discord must not be used for validation or authorization.

## 3. Proposed source structure

The exact structure may be refined by the Planner before implementation, but preserve these boundaries. This is a target structure across phases: in Phase 1 do **not** create real `login/`, `profile/`, or auth API routes/handlers; only the public dashboard/shell and guest-local nickname flow are in scope.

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
    discord/            # future optional OAuth linking boundary only; no validation/authorization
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

- Phase 1 has no authentication: guest nickname is browser convenience state only and must never be treated as identity or authorization.
- Registered account identity (Phase 2) comes from a validated server session.
- The server derives the current user from the session; never trust a client-supplied account ID.
- Better Auth is the registered-account authentication authority for Phase 2 email auth; user identity and session data are persisted in the project's D1 database.
- The Astro server exposes Better Auth's request handler through the appropriate auth route and resolves the current session server-side (Phase 2).
- Better Auth is the approved authentication provider/library. The exact Better Auth email flow and the transactional email delivery provider remain configurable decisions.
- WarEra account verification is a separate Phase 2/3 flow: after API key entry, the user renames one of their WarEra companies to include `EL-Suite` and the platform verifies the change via WarEra API using a confirmed server-side, authenticated mechanism. A valid key alone is not ownership proof.
- Discord OAuth may be used only as optional future account linking. Discord must not be used for validation or authorization, and is not a substitute for Better Auth account authentication.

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

## 9. WarEra integration boundary (evidence-based)

- Keep WarEra access in an isolated server-side client module (`src/lib/warera/`).
- Treat OpenAPI/observed behavior as evidence, not a stable contract: current observed calls are `GET /trpc/<procedure>?input=<URL-encoded JSON>`.
- Separate concerns: username resolution (`search.searchAnything`) -> user read (`user.getUserById` by `userId`) -> company lookup/read (`company.getCompanies`, `company.getById`) -> ownership verification (authenticated mechanism, still to be confirmed).
- Public endpoints must not be used as ownership proof. The ownership-proof call must be authenticated with the user's stored (encrypted) WarEra API key and validated server-side.
- Validate and normalize all WarEra responses before use; store only minimum required fields.
