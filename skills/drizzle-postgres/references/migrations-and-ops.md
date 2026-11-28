# Migrations, Connections, Debugging, Security

## Migration workflow

1. Edit the schema.
2. `drizzle-kit generate` (give it a descriptive `--name`).
3. **Read the SQL.** Look for: `DROP COLUMN/TABLE` (was it a rename?), type changes that rewrite the table, new `NOT NULL` without default, FKs/indexes created on huge tables.
4. Apply with `drizzle-kit migrate` (or the programmatic migrator in CI/deploy).
5. Commit the migration files and the `meta` snapshot together.

`drizzle-kit push` is for disposable local databases only. `drizzle-kit check` helps detect inconsistent migration history.

## Zero-downtime patterns

| Change | Safe approach |
|---|---|
| Rename column | add new → dual-write → backfill → switch reads → drop old (separate deploys) |
| Add NOT NULL | add nullable → backfill in batches → `SET NOT NULL` (consider adding a `CHECK ... NOT VALID` then `VALIDATE`) |
| Add FK on big table | `ADD CONSTRAINT ... NOT VALID` then `VALIDATE CONSTRAINT` |
| Add index on big table | `CREATE INDEX CONCURRENTLY` (hand-edit migration, one statement per file as needed) |
| Drop column | stop reading/writing it first, deploy, then drop |
| Change type | add new column + backfill + swap, instead of in-place `ALTER TYPE` on large tables |

Backfill in batches (e.g. 1-10k rows) with short transactions, not one giant `UPDATE`.

## Connection setup

```ts
// db/client.ts  (node-postgres)
import { drizzle } from 'drizzle-orm/node-postgres';
import { Pool } from 'pg';
import * as schema from './schema';

const globalForDb = globalThis as unknown as { pool?: Pool };
const pool =
  globalForDb.pool ??
  new Pool({ connectionString: process.env.DATABASE_URL, max: Number(process.env.DB_POOL_MAX ?? 10) });
if (process.env.NODE_ENV !== 'production') globalForDb.pool = pool;

export const db = drizzle(pool, { schema });
```

- Serverless/edge: use the provider's pooled connection string and a very small `max` (often 1-3 per instance), or the provider's HTTP/serverless driver.
- `postgres.js` behind a transaction-mode pooler: `postgres(url, { prepare: false })`.
- Use a direct (non-pooled) URL for migrations when the pooler restricts DDL or session features.
- Set sensible timeouts (`statement_timeout`, `idle_in_transaction_session_timeout`) at the role or connection level.

## Debugging slow queries

1. Enable `pg_stat_statements`; sort by total time and mean time.
2. Reproduce the SQL (Drizzle `logger: true` or `.toSQL()`).
3. `EXPLAIN (ANALYZE, BUFFERS)`: look for Seq Scan on big tables, big row-estimate mismatches, sorts spilling to disk, nested loops over many rows.
4. Fix with: a matching index, a partial index, fewer columns, rewriting the query, keyset pagination. Re-run EXPLAIN to confirm.
5. Keep tables analyzed; check autovacuum is not starved on hot tables.

## Security

- Drizzle parameterises values; keep it that way. `sql.raw()` and string-built identifiers must never contain user input.
- Least privilege: app role gets only `SELECT/INSERT/UPDATE/DELETE` on needed tables; migrations use a separate role.
- Secrets only from environment/secret manager, never committed (including in `drizzle.config.ts`).
- Don't log full rows containing PII or tokens. Hash/encrypt sensitive fields as appropriate.
- Backups: confirm automated backups and test a restore before launch.

## Testing DB code

- Run tests against a real Postgres (Docker/testcontainers), not SQLite or mocks, so constraints, types and locking behave like production.
- Apply real migrations in test setup; reset between tests with transactions rolled back or truncated tables.
