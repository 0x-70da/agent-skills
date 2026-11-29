# Express integration

Requires ESM (`"type": "module"` or ESM tsconfig). CommonJS is not supported.

## Server setup

```ts
import express from 'express';
import cors from 'cors';
import { toNodeHandler } from 'better-auth/node';
import { auth } from './auth';

const app = express();

app.use(cors({
  origin: process.env.CLIENT_URL,          // exact origin, never '*' with credentials
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  credentials: true,
}));

// Express v5: '/api/auth/*splat'   Express v4: '/api/auth/*'
app.all('/api/auth/*splat', toNodeHandler(auth));

app.use(express.json());                   // AFTER the auth handler
app.use('/api', apiRouter);
```

Common failures:
- `express.json()` before the handler: auth requests hang ("pending") because the body stream was consumed.
- Wrong wildcard for the Express version: every auth route 404s.
- `origin: '*'` with `credentials: true`: browsers reject it.
- Health check: `GET /api/auth/ok` should return OK.

## Auth middleware

```ts
import type { RequestHandler } from 'express';
import { fromNodeHeaders } from 'better-auth/node';

type Session = NonNullable<Awaited<ReturnType<typeof auth.api.getSession>>>;

declare global {
  namespace Express {
    interface Locals { session?: Session }
  }
}

export const requireAuth: RequestHandler = async (req, res, next) => {
  try {
    const session = await auth.api.getSession({ headers: fromNodeHeaders(req.headers) });
    if (!session) return res.status(401).json({ message: 'Unauthorized' });
    res.locals.session = session;
    next();
  } catch (err) {
    next(err);
  }
};

export const requireRole = (...roles: string[]): RequestHandler => (_req, res, next) => {
  const role = res.locals.session?.user.role;
  if (!role || !roles.includes(role)) return res.status(403).json({ message: 'Forbidden' });
  next();
};
```
- Use `auth.api.*` on the server; do not call your own HTTP endpoints.
- Return 401 for "not signed in" and 403 for "signed in but not allowed".
- With the `admin` plugin prefer its permission checks (`auth.api.userHasPermission`) over comparing role strings.

## Ownership checks (prevent IDOR)

```ts
router.get('/orders/:id', requireAuth, async (req, res) => {
  const userId = res.locals.session!.user.id;
  const order = await db.query.orders.findFirst({
    where: and(eq(orders.id, Number(req.params.id)), eq(orders.userId, userId)),
  });
  if (!order) return res.status(404).json({ message: 'Not found' }); // 404, not 403, to avoid leaking existence
  res.json(order);
});
```

## Calling auth endpoints from server code

```ts
const result = await auth.api.signInEmail({
  body: { email, password },
  headers: fromNodeHeaders(req.headers),
  asResponse: false,
});
```
If you need the Set-Cookie headers from a server-side call (to forward them), use the options your version provides (`asResponse` / `returnHeaders`) and copy cookies onto `res`.

## Errors

Better Auth endpoints throw `APIError` with a status and code. Map them to your error format instead of leaking raw messages; avoid revealing whether an email exists on sign-in/reset.

## Behind a proxy / in production

- Trust proxy settings (`app.set('trust proxy', ...)`) must match your hosting so IPs and protocol are correct, and the client-IP header configuration in Better Auth must agree with it.
- Ensure `BETTER_AUTH_URL` is the public HTTPS URL.
