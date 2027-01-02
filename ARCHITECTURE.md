# Architecture — WarEra EL-Suite

## 1. Architectural style

Use a modular monolith for the initial platform. Do not introduce microservices.

Astro owns routing, SSR pages and server endpoints. Shared application services are separated from page components. Future mini-applications are isolated by module boundaries.

## 2. High-level request flow

Browser
→ Cloudflare Worker running Astro SSR
→ route/action validation
→ WarEra API-key session validation and authorization (Phase 2+; Phase 1 has no auth routes)
→ application service
→ repository/data-access layer (Drizzle for all application-owned data, including sessions and challenge state)
→ Cloudflare D1

External WarEra requests must be made from server-side integration modules only.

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
  pages/
    index.astro
    api/
  styles/
  tests/
```

Keep framework-specific code at the edges. Business rules should be testable without rendering Astro pages.

## 4. Authentication boundaries

- Phase 1 has no authentication: guest nickname is browser convenience state only and must never be treated as identity or authorization.
- Phase 2 authentication uses only the personal WarEra API key; the Astro server validates the key server-side, derives the authenticated WarEra `userId`, and resolves the current user from a server-managed session bound to that `userId` in D1. Never trust a client-supplied account ID.
- Authentication and ownership verification flow: the server reads the user's enterprises via `company.getCompanies` and selects the first enterprise returned by the query (no enterprises means authentication fails); the platform shows that enterprise's exact name and asks the user to append `EL-Suite`; the server verifies the change through a documented, authenticated WarEra API mechanism. A valid key or a public lookup alone is not ownership proof.
- The exact authenticated operation that ties the key to the `userId` and confirms the enterprise-name change is an open decision pending authoritative WarEra documentation or written permission (Terms of Use §9.6). Do not implement or assume undocumented endpoints before that decision is resolved.

## 5. Database boundaries

- Drizzle schema is the source of truth for all application-owned data structures, including encrypted API-key records, server-managed sessions bound to the authenticated WarEra `userId`, and ownership-challenge state.
- Migrations are checked into Git and reviewed before application.
- Repository functions own database reads/writes.
- Route handlers must not contain ad hoc SQL or duplicate data-access logic.
- Local and production D1 bindings must be distinct.
- Do not expose credentials, session identifiers or challenge details in logs or client-visible error messages; enforce expiry, one-time-use and rate-limiting requirements server-side.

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
- verify ECharts SVG SSR inside Workers before using it;
- verify any WarEra API assumptions against real documented behavior.

## 9. WarEra integration boundary (evidence-based)

- Keep WarEra access in an isolated server-side client module (`src/lib/warera/`).
- Treat OpenAPI/observed behavior as evidence, not a stable contract: current observed calls are `GET /trpc/<procedure>?input=<URL-encoded JSON>`.
- Separate concerns: username resolution (`search.searchAnything`) -> user read (`user.getUserById` by `userId`) -> company lookup/read (`company.getCompanies`, `company.getById`) -> ownership verification (authenticated mechanism, still to be confirmed).
- Public endpoints must not be used as ownership proof. The ownership-proof call must be authenticated with the user's stored (encrypted) WarEra API key and validated server-side.
- The exact authenticated operation for the ownership proof is an open decision pending authoritative WarEra documentation or written permission (Terms of Use §9.6); do not assume undocumented endpoints.
- Validate and normalize all WarEra responses before use; store only minimum required fields.
