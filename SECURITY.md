# Security and Privacy Requirements

## 1. Trust boundaries

Treat all browser-provided values as untrusted, including:
- WarEra nickname in localStorage;
- form fields;
- query parameters;
- cookies before validation;
- client-supplied IDs and role names.

Guest nickname is not identity proof.

## 2. Better Auth and email authentication

- Use Better Auth as the authentication authority for registered accounts.
- Persist Better Auth user, account, session and verification records in Cloudflare D1.
- Keep the Better Auth secret in Cloudflare Worker secrets; never commit it or expose it to the browser.
- Choose and configure a vetted transactional email provider before enabling production email verification or passwordless login.
- Follow the selected Better Auth flow's token/code expiry, one-time-use, rate-limiting and account-enumeration protections.
- Use secure server-managed sessions and cookies (`HttpOnly`, `Secure` and appropriate `SameSite` attributes).
- Invalidate sessions on logout and test session revocation/expiry behavior.
- Do not log passwords, OTPs, magic-link tokens, Better Auth secrets or session identifiers.
- Verify CSRF protections and trusted-origin configuration for the deployed application.

## 3. Authorization

- Enforce authorization on the server for every protected route and mutation.
- Derive the current user from the validated session.
- Never authorize based on localStorage, nickname, email text or a client-supplied user ID.
- Deny by default.
- Test both allowed and denied access.

## 4. Credentials and integrations

- Never store API keys or OAuth tokens in localStorage.
- Encrypt WarEra API keys before D1 persistence.
- Keep encryption keys and OAuth client secrets in Cloudflare Worker secrets.
- Use authenticated encryption and include a key-version strategy for rotation.
- Never return plaintext credentials to the browser after saving.
- Never include secrets in logs, analytics, error reports or test fixtures.
- Discord linking must use OAuth state validation and server-side token exchange.
- Verify guild membership server-side if a feature requires it.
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
