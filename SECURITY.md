# Security and Privacy Requirements

## 1. Trust boundaries

Treat all browser-provided values as untrusted, including:
- WarEra nickname in localStorage;
- form fields;
- query parameters;
- cookies before validation;
- client-supplied IDs and role names.

Guest nickname is not identity proof.

## 2. WarEra API-key authentication

- The personal WarEra API key is the sole authentication credential; validate it server-side against the WarEra API and derive the authenticated WarEra `userId` from the validated response.
- Bind server-managed sessions in D1 to that `userId` using Drizzle; never derive identity from localStorage, a nickname or a client-supplied user ID.
- Encrypt the API key with reversible authenticated encryption before persistence; keep the versioned encryption key in Cloudflare Worker secrets.
- Use secure cookies (`HttpOnly`, `Secure` and appropriate `SameSite` attributes).
- Invalidate sessions on sign-out and test session revocation/expiry behavior.
- Do not log API keys, encryption keys or session identifiers.
- Verify CSRF protections, trusted-origin configuration and rate limiting for authentication and challenge endpoints.
- The exact authenticated WarEra operation that ties the key to the `userId` and confirms the enterprise-name challenge is an open decision pending authoritative documentation or written permission; do not implement it against undocumented endpoints.

## 3. Authorization

- Enforce authorization on the server for every protected route and mutation.
- Derive the current user from the validated session.
- Never authorize based on localStorage, nickname or a client-supplied user ID.
- Deny by default.
- Test both allowed and denied access.

## 4. Credentials and integrations

- Never store API keys in localStorage.
- Encrypt WarEra API keys before D1 persistence using reversible authenticated encryption (not a hash). Decrypt only server-side immediately before calling WarEra.
- Keep encryption keys in Cloudflare Worker secrets.
- Use authenticated encryption and include a key-version strategy for rotation.
- Validate WarEra API key format before storage using confirmed evidence/config (observed working format: `wae_` + 64 hex chars, 68 chars total). Do not hardcode this as the only accepted format without authoritative confirmation.
- Never return plaintext credentials to the browser after saving.
- Never include secrets in logs, analytics, error reports or test fixtures.
- WarEra account verification (Phase 2) must use server-side WarEra API calls with the stored encrypted key and a confirmed authenticated ownership-proof mechanism: the first enterprise returned by `company.getCompanies` (authentication fails if none), with `EL-Suite` appended to its `name` and verified via API. A valid key or a public-profile lookup alone is not ownership proof.
- Treat all WarEra API responses as untrusted external input: validate schema/shape, enforce timeouts/size limits, and apply data minimization (store/display only required fields).
- Revoke/unlink flows must remove or invalidate stored integration credentials.

## 5. Database

- Use parameterized ORM operations.
- Validate inputs before database writes.
- Apply least privilege to database access patterns.
- Keep local, test and production databases separate.
- Avoid storing data not needed for a documented feature.
- Add migrations and review them before production deployment.

## 6. Operational safety

- Do not commit `.env`, secrets, credentials or production exports.
- Provide `.env.example` with placeholder names only.
- Require explicit owner approval for production deploys, destructive migrations, data deletion and paid services.
- Add rate limiting to authentication and other abuse-prone endpoints.
- Return generic errors to users and safe diagnostic details to server logs.

## 7. Future secret-ballot requirements

When the election module is designed, separate voter eligibility/identity records from ballot contents. Administrative interfaces must not expose a mapping between a voter and their choices. Define threat model, audit design and data retention before implementing voting.
