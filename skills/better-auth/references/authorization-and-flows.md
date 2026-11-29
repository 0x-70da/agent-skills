# Authorization and flows

## Roles and sensitive fields

```ts
user: {
  additionalFields: {
    role: { type: 'string', defaultValue: 'user', input: false },  // clients cannot set this
  },
},
```
Without `input: false` a user can send `role: 'admin'` while signing up (mass assignment). Change roles only from trusted server code or through the `admin` plugin.

## Prefer plugins for RBAC

- `admin` plugin: roles, ban/unban, impersonation, permission checks (`auth.api.userHasPermission`). Add `adminClient()` on the client.
- `organization` plugin: multi-tenant orgs, members, invitations, per-org roles. Scope every tenant-owned query by the active organization and verify membership server-side.
- Keep permission definitions in one shared file (resources and actions) rather than scattering role-string comparisons.

## Ownership (IDOR) checks

Every read/update/delete of user-owned data filters by the session user (or tenant). Return 404 (not 403) when the row exists but isn't theirs. Do this in the query, not after loading.

## Email flows

```ts
emailAndPassword: {
  enabled: true,
  requireEmailVerification: true,
  sendResetPassword: async ({ user, url }) => { void enqueueEmail('reset', user.email, url); },
},
emailVerification: {
  sendOnSignUp: true,
  sendVerificationEmail: async ({ user, url }) => { void enqueueEmail('verify', user.email, url); },
},
```
- Do not `await` the send inside the callback (response-time differences can reveal whether an email exists, and slow SMTP blocks the request). Queue it or fire-and-forget with error logging.
- Responses for sign-in/reset should not reveal whether an email exists.
- Reset and verification links go to a page on the frontend that handles the token; make sure that origin is in `trustedOrigins`.
- Revoke other sessions after a password reset.

## Social login

- Register redirect URIs exactly: `<baseURL>/api/auth/callback/<provider>` for every environment (local, preview, production).
- Request minimal scopes. Store client IDs/secrets in env vars.
- Verify behavior for users whose provider email is unverified.

## Account linking

```ts
account: { accountLinking: { enabled: true, trustedProviders: ['google'] } },
```
Link automatically only for providers you trust to verify emails; otherwise an attacker can claim someone's email at a weak provider and take over the account.

## Two-factor and step-up

- Use the `twoFactor` plugin (TOTP/OTP, backup codes); add the client plugin and handle the "2FA required" sign-in response in the UI.
- Require a fresh session (or re-auth) for sensitive actions: change email/password, disable 2FA, delete account, payments.

## Hooks for cross-cutting rules

Use `hooks.before/after` and `databaseHooks` for auditing, blocking sign-ups from disallowed email domains, or syncing profile rows. Keep them fast and idempotent; do not perform slow external calls inline.

## Logout and account deletion

- `signOut` clears the session; `revokeSessions` ends all sessions.
- Account deletion: decide per table (`cascade` vs anonymize) in your own FKs; confirm with a fresh session or password.

## Testing the auth boundary

Test as: anonymous, normal user, other user (IDOR), admin, banned user. Assert 401/403/404 behavior and that a forged session cookie does not pass data-layer checks.
