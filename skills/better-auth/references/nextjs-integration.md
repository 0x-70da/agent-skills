# Next.js integration

## 1) Decide the deployment shape first

| Shape | `baseURL` | Cookies | Notes |
|---|---|---|---|
| **A. Same origin via rewrites** (recommended when Next and Express are separate) | the public Next URL (e.g. `https://app.example.com`) | set on the Next origin | `/api/*` is proxied to Express. `proxy.ts` can see the session cookie. OAuth redirect URIs use the Next origin. |
| **B. Auth inside Next** (route handler) | Next URL | Next origin | No Express for auth. |
| **C. Different subdomains** (`app.x.com` + `api.x.com`) | API URL | shared with `crossSubDomainCookies` on `.x.com` | `trustedOrigins` includes the app origin; CORS with credentials; `proxy.ts` can read the cookie only because of the shared domain. |
| **D. Different sites** (`app.com` + `api.other.com`) | API URL | third-party cookies | Avoid. Browsers may block them. `proxy.ts` cannot see the API-domain cookie. |

In dev, `localhost:3000` and `localhost:4000` are same-site, so D looks fine locally and breaks in production. Test the real topology early.

### A. Rewrites example

```ts
// next.config.ts
const nextConfig = {
  async rewrites() {
    return [{ source: '/api/:path*', destination: `${process.env.API_URL}/api/:path*` }];
  },
};
export default nextConfig;
```
Express: `trustedOrigins: [<Next public origin>]`, `baseURL` = Next public origin. Register OAuth callbacks as `https://<next-origin>/api/auth/callback/<provider>`.

## 2) Route handler (when auth runs inside Next)

```ts
// app/api/auth/[...all]/route.ts
import { toNextJsHandler } from 'better-auth/next-js';
import { auth } from '@/lib/auth';
export const { GET, POST } = toNextJsHandler(auth);
```

## 3) Server Components and Actions

```ts
import { auth } from '@/lib/auth';
import { headers } from 'next/headers';

const session = await auth.api.getSession({ headers: await headers() });
if (!session) redirect('/login');
```
- Server Actions are public endpoints: check the session and permissions **inside every action**.
- Use a small `getSession()` helper in a data-access layer (wrap with React `cache()` to dedupe per request) and import it everywhere. Add `import 'server-only'`.
- When sign-in/sign-up runs in a Server Action (`auth.api.signInEmail`), add `nextCookies()` as the **last** plugin so cookies are set on the response.

## 4) `proxy.ts` (Next 16; `middleware.ts` before 16)

Optimistic redirect only:
```ts
import { NextRequest, NextResponse } from 'next/server';
import { getSessionCookie } from 'better-auth/cookies';

export function proxy(request: NextRequest) {
  const cookie = getSessionCookie(request);   // existence check, NOT validation
  if (!cookie) return NextResponse.redirect(new URL('/login', request.url));
  return NextResponse.next();
}
export const config = { matcher: ['/dashboard/:path*'] };
```
- If you customized cookie name/prefix, pass it to `getSessionCookie` (it does not read `auth.ts`).
- In shapes A/B/C the cookie is visible to the proxy; in D it is not.
- Full validation in the proxy (Node runtime in Next 16) is possible but adds a DB/session lookup to every matched request; prefer validating in the page/action/data layer.
- Rename `middleware.ts` to `proxy.ts` and the exported function to `proxy` when moving to Next 16 (codemod: `npx @next/codemod@latest middleware-to-proxy .`).

## 5) Client

```ts
// lib/auth-client.ts
import { createAuthClient } from 'better-auth/react';
import { inferAdditionalFields } from 'better-auth/client/plugins';
import type { auth } from '@/server/auth';   // type-only import

export const authClient = createAuthClient({
  baseURL: process.env.NEXT_PUBLIC_AUTH_URL,   // omit for same-origin (shape A/B)
  plugins: [inferAdditionalFields<typeof auth>()],
  // shapes C/D: fetchOptions: { credentials: 'include' }
});
export const { signIn, signUp, signOut, useSession } = authClient;
```
- `import type` only: a value import ships server code to the browser.
- Mirror server plugins with their client counterparts (`twoFactorClient`, `adminClient`, ...).
- Use `useSession()` for UI state only; never for authorization.

## 6) Forms

Sign-in/up forms use react-hook-form + Zod (see the `react-hook-form-zod` skill if installed). Map Better Auth errors to fields/`root.server` with `setError`, and show generic messages for credential errors (do not reveal which part was wrong).

## 7) Common pitfalls

- Missing `nextCookies()` (or not last) -> signing in from a Server Action succeeds but no cookie is set.
- Cookie-only proxy treated as protection -> bypassable with any fake cookie; always validate at the data layer.
- Different-site deployment -> proxy sees no cookie, redirects loop.
- Wrong `baseURL` in shape A (using the Express URL) -> bad callback URLs and origin errors.
