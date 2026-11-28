---
name: drizzle-postgres
description: Database best practices for PostgreSQL + Drizzle ORM (schema design, indexes, queries, transactions, migrations, connection pooling, security). Use this skill whenever the task touches a database in a Drizzle/Postgres project, including writing or editing a schema file, adding tables or columns, writing queries or repositories, designing relations, running or generating migrations, fixing slow queries, handling money/dates/enums, pagination, upserts, or serverless/Next.js connection issues. Use it even when the user only says "add a table", "save this in the DB", "fix this query" or "add a field", without mentioning Drizzle.
---

# Drizzle + PostgreSQL Best Practices

Follow these rules whenever you create or change anything database-related. They exist because each one prevents a real production failure (data loss, slow queries, race conditions, exhausted connections).

## Workflow

1. **Inspect first.** Read the existing schema files, `drizzle.config.ts`, the installed `drizzle-orm` / `drizzle-kit` versions, and how the DB client is created. Match existing naming and structure; don't introduce a second convention.
2. **Design in the DB, not just the app.** Enforce invariants with constraints (see Core rules).
3. **Write the change** (schema, query, or migration) following the rules below.
4. **Generate a migration, never `push`,** for anything beyond throwaway local dev. Read the generated SQL before applying it.
5. **Self-review with the checklist at the bottom** before finishing, and mention any rule you deliberately broke and why.

## Core rules (always apply)

**Schema**
- Primary keys: `bigint ... generatedAlwaysAsIdentity()` by default (not `serial`). Use UUID only when the id is exposed publicly or generated across services, and prefer time-ordered UUIDv7 over random v4 for large tables.
- Money: `numeric(precision, scale)` or integer minor units. Never `float`/`real`/`doublePrecision`. Remember Drizzle returns `numeric` as a **string**.
- Timestamps: always `timestamp({ withTimezone: true })`. Add `createdAt` (`defaultNow().notNull()`) and `updatedAt` (`defaultNow().notNull().$onUpdate(() => new Date())`) to every table.
- Put `notNull`, `unique`, `check` and foreign keys in the schema. Validation in Zod is not a substitute (races, scripts, other writers).
- Always set `onDelete` explicitly on every FK (`cascade` / `restrict` / `set null`). Choose deliberately; don't rely on the default.
- Enums: `pgEnum` only for values that are truly fixed. If values change over time, use a lookup table or `text` + `check`.
- Use `jsonb` only for genuinely flexible/unstructured data. Relational data gets real tables and columns.
- Never hard-delete financial or audit-relevant rows; use soft delete (`deletedAt`) plus partial indexes.

**Indexes**
- Postgres does **not** auto-index foreign keys. Add an index on every FK column that is joined or filtered on.
- Composite index order: equality columns first, then range/sort columns.
- Use partial indexes for soft delete and status filters (`.where(sql\`...\`)`). A unique constraint on a soft-deletable column should be a partial unique index.
- Don't index everything. Each index slows writes. Index for real queries and verify with `EXPLAIN (ANALYZE, BUFFERS)`.

**Queries**
- No N+1: use the relational query API (`db.query.x.findMany({ with })`) or a join, never a query inside a loop.
- Select only needed columns. Avoid `select()` of everything on wide tables.
- Paginate large lists with keyset/cursor pagination, not deep `offset`. Always add a deterministic `orderBy` (with a unique tiebreaker).
- Batch inserts in one `insert().values([...])` (chunk very large batches). Use `onConflictDoUpdate` / `onConflictDoNothing` instead of select-then-insert.
- Never build SQL from user input with `sql.raw()`. Use `sql` template placeholders.

**Transactions and concurrency**
- Wrap related writes in `db.transaction()`. Use the `tx` handle for every query inside it.
- No external I/O (payment APIs, email, HTTP) inside a transaction.
- Avoid read-modify-write in application code for counters/stock/balances. Use atomic updates (`set stock = stock - 1 where stock > 0`) or `.for('update')` row locks.
- Make retryable operations idempotent (unique idempotency key + `onConflictDoNothing`).

**Migrations**
- Workflow: `drizzle-kit generate` → review SQL → `drizzle-kit migrate`. `push` is for local prototyping only.
- Check generated SQL for accidental `DROP` + `CREATE` where a rename was intended (data loss).
- Destructive changes use expand → backfill → contract across separate deploys.
- Adding a NOT NULL column to a populated table: add nullable (or with a safe default), backfill, then set NOT NULL.
- Large tables: `CREATE INDEX CONCURRENTLY` (edit the migration by hand; it can't run in a transaction).
- Never edit a migration that has already been applied elsewhere; add a new one.

**Connections**
- One shared client/pool per process, created in a single module. In Next.js dev, cache it on `globalThis` to survive hot reload.
- Serverless: keep the pool `max` very small and use the provider's pooler (pgBouncer / Supabase / Neon). With transaction-mode poolers and `postgres.js`, set `prepare: false`.
- The runtime DB user must not be owner/superuser. Run migrations with a separate privileged credential. Credentials come from env vars only.

## When to read the reference files

Read only what the task needs:

- `references/schema-and-types.md` — writing or changing tables, columns, relations, enums, soft delete, multi-tenancy, with Drizzle code.
- `references/queries-and-transactions.md` — repositories, pagination, upserts, locking, idempotency, N+1, bulk operations.
- `references/migrations-and-ops.md` — generating/applying migrations, zero-downtime changes, connection setup, slow-query debugging, security.

## Pre-finish checklist

- [ ] Every FK has an explicit `onDelete` and an index
- [ ] Money uses numeric/integer, timestamps use `withTimezone`
- [ ] Constraints (`notNull`/`unique`/`check`) match the real invariants
- [ ] No queries in loops; columns selected explicitly where tables are wide
- [ ] Multi-step writes are in one transaction, with no external calls inside
- [ ] Concurrent-update paths use atomic SQL or row locks
- [ ] Migration generated and its SQL reviewed (no unintended drops, safe NOT NULL, concurrent index if large)
- [ ] No secrets in code; no `sql.raw` with user input
