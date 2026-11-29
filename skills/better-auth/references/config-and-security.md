# Config and security

Verify option names against the docs for the installed Better Auth version.

## Required settings

| Setting | Rule |
|---|---|
| `baseURL` / `BETTER_AUTH_URL` | Always explicit. Relying on inference from the request is discouraged. Must be the **public** URL where Better Auth is reachable (see nextjs-integration for the rewrite case). |
| `secret` / `BETTER_AUTH_SECRET` | Long random value from env. A default exists for dev only and production refuses to run without a real secret. Different per environment. |
| `trustedOrigins` | Exact frontend origin(s). Better Auth also trusts `baseURL`. Validates `Origin`/`Referer` and URLs such as `callbackURL`, `redirectTo`, `errorCallbackURL`. |

## CSRF and origin checks

Better Auth validates `Origin`/`Referer` against `trustedOrigins` and applies Fetch Metadata checks. Two separate switches exist (`disableCSRFCheck`, `disableOriginCheck`). Leave both off. If requests are rejected with an origin error, add the real origin to `trustedOrigins`; for non-browser clients that send an `Origin`/`Referer`, that value must also be listed.

## Cookies

- Defaults are secure on HTTPS (`secure`, `httpOnly`, `sameSite=lax`). Use HTTPS in production, including behind a TLS-terminating proxy (make sure `baseURL` is `https://...`).
- Cookie names/prefix can be changed (`advanced.cookiePrefix`); anything that reads the cookie name yourself (e.g. `getSessionCookie` in a proxy) must use the same name/prefix.
- Cross-subdomain sharing: `advanced.crossSubDomainCookies: { enabled: true, domain: '.example.com' }`, plus `trustedOrigins` for each subdomain.
- Do not set `sameSite: 'none'` unless you truly need cross-site cookies; browsers increasingly block third-party cookies.

## Sessions

```ts
session: {
  expiresIn: 60 * 60 * 24 * 7,   // total lifetime
  updateAge: 60 * 60 * 24,       // sliding refresh threshold
  freshAge: 60 * 5,              // "recent login" window for sensitive actions
  cookieCache: { enabled: true, maxAge: 5 * 60 },
},
```
- Using a session past `updateAge` extends its expiry.
- `cookieCache` skips DB lookups until it expires, so revocation, bans, and role changes are visible only after `maxAge`. Keep short, or fetch fresh data for sensitive operations.
- Sensitive operations (change password/email, delete account, payments) should require a fresh session; check `session.createdAt` against `freshAge` (Better Auth enforces this on its own sensitive endpoints).
- Revoke sessions on password change/reset and on suspected compromise (`revokeOtherSessions`, `revokeSessions`, or `emailAndPassword.revokeSessionsOnPasswordReset` if available in your version).

## Passwords

Default hashing is scrypt. Customize only with a proper `hash` + `verify` pair. Set sensible `minPasswordLength` and consider checking for breached passwords with a plugin/hook. Never log passwords or tokens.

## Rate limiting

Built in and on by default, with stricter limits on risky routes (sign-in, etc.).
```ts
rateLimit: { enabled: true, window: 60, max: 100, storage: 'secondary-storage' }
```
- Multi-instance deployments: use shared storage (secondary storage such as Redis, or the database), not process memory.
- Client IP comes from `X-Forwarded-For` by default. Behind your own proxy, configure the trusted IP header (`advanced.ipAddress.ipAddressHeaders`) so only the proxy's header is accepted; otherwise an attacker can spoof it and dodge limits.

## Secret rotation

```ts
secrets: [
  { version: 2, value: process.env.AUTH_SECRET_V2! },  // current: used for new encryption
  { version: 1, value: process.env.AUTH_SECRET_V1! },  // old: still decrypts
],
```
Or `BETTER_AUTH_SECRETS=2:new,1:old`. Old data is lazily re-encrypted when written. Note that in-flight OAuth/SAML state cookies may not survive certain upgrades between key formats; deploy all servers together and expect users mid-login to retry.

## Hooks and logging

- Use `databaseHooks` / `hooks` for auditing (login events, role changes) instead of patching routes.
- Log failures with context but never secrets, tokens, or full request bodies.
