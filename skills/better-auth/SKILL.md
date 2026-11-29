---
name: better-auth
description: Authentication with Better Auth in TypeScript projects (Express and Next.js, Drizzle + PostgreSQL). Use this skill whenever the task touches authentication or authorization in a project that uses Better Auth (check package.json for `better-auth`), including login, sign up, sessions, protected routes, auth middleware, roles and permissions, email verification, password reset, social/OAuth login, 2FA, organizations, auth schema or migrations, cookies/CORS between a Next.js client and an Express API, or upgrading Better Auth. Use it even when the user only says "protect this route", "add a role", "make users log in" or "get the current user".
---

# Better Auth (Express + Next.js + Drizzle/Postgres)

Better Auth handles authentication (sign in, sessions, providers, plugins). **Authorization (who may do what) is the app's job** and must be enforced next to the data. Follow these rules whenever you add or change anything auth-related. Each one prevents a real security or breakage problem.

## Never (hard rules)

1. Never use a cookie-existence check (`getSessionCookie`, "is there a cookie") as authorization. It is an optimistic redirect only.
2. Never define a sensitive `user.additionalFields` entry (`role`, `banned`, `plan`, `isAdmin`...) without `input: false`. Otherwise anyone can set it at sign-up.
3. Never mount `express.json()` before the Better Auth handler.
4. Never disable CSRF/origin checks (`disableCSRFCheck`, `disableOriginCheck`) to fix a CORS problem. Fix `trustedOrigins` and CORS instead.
5. Never hand-roll password hashing, session tokens, or JWT signing next to Better Auth.
6. Never import the server `auth` module as a value in client code (it drags secrets and the DB into the bundle). Use `import type { auth }`.
7. Never hardcode the secret, and never rely on the default secret or on inferred `baseURL`.
8. Never create a foreign key to `user.id` with a non-`text` type. Better Auth ids are strings.
9. Never add or remove a plugin without regenerating the auth schema and running a migration.
10. Never skip the ownership check: queries on user data must filter by `session.user.id`, not only "is logged in".
11. Never upgrade Better Auth without reading the changelog. Breaking changes ship in minor versions.
12. Never store session tokens in `localStorage` or build a parallel session system.

## Workflow

1. **Inspect first**: `package.json` (`better-auth` version, `express`/`next` versions), the existing `auth.ts`, the DB schema, and how client and API are deployed (same origin or different origins). Match the project's structure.
2. **Check docs for the installed version.** The stable line was 1.x with a 1.7 RC and a 1.8 beta in the docs; option names and schema differ. If something is unclear, search the docs for that version rather than guessing.
3. Make the change following the rules below and the matching reference file.
4. If plugins, `additionalFields`, or the version changed: `npx auth@latest generate`, then `drizzle-kit generate` + `migrate`.
5. Run the checklist at the bottom.

## Baseline config

```ts
// auth.ts
import { betterAuth } from 'better-auth';
import { drizzleAdapter } from 'better-auth/adapters/drizzle';
import { db } from './db';
import * as schema from './db/schema';

export const auth = betterAuth({
  baseURL: process.env.BETTER_AUTH_URL,       // explicit
  secret: process.env.BETTER_AUTH_SECRET,     // explicit, long random value
  trustedOrigins: [process.env.CLIENT_URL!],  // frontend origin(s)
  database: drizzleAdapter(db, { provider: 'pg', schema }),
  emailAndPassword: { enabled: true, requireEmailVerification: true },
  session: {
    expiresIn: 60 * 60 * 24 * 7,
    updateAge: 60 * 60 * 24,
    cookieCache: { enabled: true, maxAge: 5 * 60 },
  },
  user: {
    additionalFields: {
      role: { type: 'string', defaultValue: 'user', input: false },
    },
  },
  // plugins: [..., nextCookies()]  // nextCookies() must be the LAST plugin (Next.js Server Actions)
});
```

## Core rules

**Configuration**
- `baseURL`, `secret`, and `trustedOrigins` are always explicit and come from env vars. The secret is long and random (e.g. `openssl rand -base64 32`).
- Keep `trustedOrigins` to the exact frontend origins. Do not use broad wildcards.
- In production use HTTPS so cookies are `secure`.

**Express**
- Order: CORS, then `app.all('/api/auth/*splat', toNodeHandler(auth))` (Express v5; `'/api/auth/*'` on v4), then `express.json()`.
- CORS: specific `origin`, `credentials: true`.
- ESM only (Better Auth does not support CommonJS).
- Protect routes with a `requireAuth` middleware using `auth.api.getSession({ headers: fromNodeHeaders(req.headers) })`; check roles and ownership in the handler or a second middleware.

**Next.js**
- Route handler `app/api/auth/[...all]/route.ts` with `toNextJsHandler(auth)` when Better Auth runs inside Next.
- Server Components and Server Actions: `auth.api.getSession({ headers: await headers() })`.
- `proxy.ts` (Next 16) or `middleware.ts` only redirects optimistically; real checks happen in the data layer or action.
- If client and API are on different origins, read `references/nextjs-integration.md` first (cookies and `proxy.ts` behave differently).

**Drizzle / Postgres**
- Schema comes from `npx auth@latest generate`; pass `schema` to the adapter; customize through config (`modelName`, `fields`, `additionalFields`), not by hand-editing generated tables.
- FKs to `user.id` are `text` with an explicit `onDelete` and an index.

**Sessions**
- Tune `expiresIn` / `updateAge`. `cookieCache` saves DB reads but delays visibility of revokes and role changes up to `maxAge`; keep it short or skip it for sensitive checks.
- Use session freshness (`freshAge`) for sensitive actions instead of custom timers.
- Revoke other sessions after password change/reset.

**Authorization**
- Roles live on the server. Use the `admin` or `organization` plugin for real RBAC instead of inventing one.
- Always filter by owner (`where userId = session.user.id`) to prevent IDOR.

**Flows**
- Email verification on; `sendVerificationEmail` and `sendResetPassword` implemented.
- Do not `await` email sending inside the auth callbacks (timing leaks and slow requests); queue or fire-and-forget with error logging.
- Account linking only for trusted providers with verified emails.

**Operations**
- Behind a proxy, configure the trusted client-IP header so rate limiting cannot be bypassed by spoofing; use shared storage for rate limits on multi-instance deployments.
- Plan secret rotation with the versioned `secrets` option.
- Pin the `better-auth` version and read changelogs before upgrading.

## Which reference to read

- `references/config-and-security.md`: baseURL/secret/trustedOrigins, CSRF and origin checks, cookies, rate limiting, proxies, secret rotation.
- `references/express-integration.md`: handler order, CORS, `requireAuth` / `requireRole`, typing `res.locals`, error handling.
- `references/nextjs-integration.md`: route handler, `nextCookies()`, Server Components/Actions, `proxy.ts`, client setup, and the same-origin vs different-origin vs subdomain decision.
- `references/drizzle-and-upgrades.md`: schema generation, FK types, plugin changes, migrations, version upgrades (1.6 to 1.7 breaking changes).
- `references/authorization-and-flows.md`: roles, `additionalFields`, admin/organization plugins, ownership checks, email flows, social login, account linking, 2FA.

## Checklist before finishing

- [ ] `baseURL`, `secret`, `trustedOrigins` explicit via env; no disabled CSRF/origin checks
- [ ] Express: CORS first, auth handler before `express.json()`, correct route pattern for the Express version
- [ ] Next.js: `nextCookies()` last (if Server Actions sign in), proxy is optimistic only, client imports `type` only
- [ ] Authorization enforced at the data layer with ownership checks; sensitive fields use `input: false`
- [ ] Auth schema regenerated and migrated after any plugin/field/version change; FKs to `user.id` are `text`
- [ ] Email verification, reset flow, and email sending are non-blocking
- [ ] Rate limiting and proxy headers configured for the deployment
- [ ] Version pinned and checked against the docs for that version
