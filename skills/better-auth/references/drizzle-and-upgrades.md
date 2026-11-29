# Drizzle schema, migrations, and upgrades

## Generating the schema

```bash
npx auth@latest generate --output src/db/auth-schema.ts   # check flags for your CLI version
npx drizzle-kit generate --name auth_tables
npx drizzle-kit migrate
```
- Re-run `generate` whenever you add/remove a plugin, add `additionalFields`, rename models/fields, or upgrade Better Auth.
- Review the generated SQL like any other migration (no unexpected drops).
- Export the generated tables from the schema module you pass to `drizzleAdapter(db, { provider: 'pg', schema })`.
- The `auth migrate` command targets the built-in adapter; with Drizzle use drizzle-kit for migrations.
- Customize naming via config (`modelName`, `fields`, `usePlural`) and regenerate, rather than editing generated files by hand.

## Foreign keys to the auth tables

Better Auth ids are strings.
```ts
import { user } from './auth-schema';

export const orders = pgTable('orders', {
  id: bigint('id', { mode: 'number' }).primaryKey().generatedAlwaysAsIdentity(),
  userId: text('user_id').notNull().references(() => user.id, { onDelete: 'cascade' }),
  // ...
}, (t) => [index('orders_user_id_idx').on(t.userId)]);
```
- `text`, not `uuid`/`bigint`. Always an explicit `onDelete` (`cascade` for owned data, `restrict` for financial records) and an index.
- `user` is a reserved word in Postgres. Drizzle quotes it; in raw SQL write `"user"`.
- If you configured a custom id generator (`advanced.database.generateId`), keep FK types consistent with it.

## Extra columns

Use `user.additionalFields` (and `session`/`account` equivalents) so Better Auth knows about them and types flow to the client via `inferAdditionalFields`. Sensitive fields: `input: false`. After changing them, regenerate and migrate; backfill existing rows before making a new column required.

## Plugins and tables

Each plugin (2FA, organization, admin, API keys, passkey, SSO, ...) adds tables/columns. Only enable what you use. Adding a plugin to an existing production database = generate, review SQL, migrate, deploy server and client together.

## Upgrading Better Auth

1. Read the changelog/release notes for **every** version you skip; breaking changes appear in minor releases, and there are stable, RC, and beta tracks. Stay on stable unless you need otherwise.
2. Try the upgrade helper: `npx auth upgrade`.
3. Re-run `npx auth@latest generate`, diff the schema, migrate.
4. Notable 1.7 (RC) breaking changes at the time of writing: `Account.accountId` renamed to `Account.providerAccountId` and `Account.issuer` required (a data migration is needed for existing accounts); the joins option moved to `advanced.database.joins`; adapters that cannot return joined data fall back to extra queries, so Drizzle projects must have the required relations in the schema (regenerate to get them). Re-verify against the current release notes.
5. The old OIDC Provider plugin is deprecated in favor of `@better-auth/oauth-provider`.
6. Pin versions in `package.json` for all `@better-auth/*` packages together; keep them at matching versions.
7. Test sign-in, sign-out, social login, password reset, and session refresh against a copy of the database before upgrading production.

## Testing

Use a separate test database, run real migrations, and create users through `auth.api` rather than inserting rows by hand (so hashes and related rows are correct). Reset between tests by truncating tables.
