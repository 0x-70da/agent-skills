# Schema and Types (Drizzle + Postgres)

## Table template

```ts
import { sql } from 'drizzle-orm';
import {
  bigint, text, numeric, timestamp, index, uniqueIndex, check, pgTable,
} from 'drizzle-orm/pg-core';

export const orders = pgTable(
  'orders',
  {
    id: bigint('id', { mode: 'number' }).primaryKey().generatedAlwaysAsIdentity(),
    userId: bigint('user_id', { mode: 'number' })
      .notNull()
      .references(() => users.id, { onDelete: 'restrict' }),
    status: text('status').notNull().default('pending'),
    total: numeric('total', { precision: 12, scale: 2 }).notNull(), // string in JS
    deletedAt: timestamp('deleted_at', { withTimezone: true }),
    createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
    updatedAt: timestamp('updated_at', { withTimezone: true })
      .defaultNow()
      .notNull()
      .$onUpdate(() => new Date()),
  },
  (t) => [
    index('orders_user_id_idx').on(t.userId), // FK index
    index('orders_active_status_idx').on(t.status).where(sql`${t.deletedAt} is null`),
    check('orders_total_nonneg', sql`${t.total} >= 0`),
    check('orders_status_valid', sql`${t.status} in ('pending','paid','shipped','cancelled')`),
  ],
);
```

Notes:
- Return the third argument of `pgTable` as an **array** in current Drizzle versions; older versions use an object. Check the installed version and match the existing code.
- `bigint({ mode: 'number' })` is safe only below 2^53. Use `mode: 'bigint'` for values that can exceed it.
- `numeric` comes back as a string. Convert deliberately (or use integer minor units and a `money` helper) and never do float math on it.
- Prefer `text` over `varchar(n)` unless a hard length limit is a real rule; enforce limits with `check`.

## Primary key choice

| Need | Use |
|---|---|
| Internal tables, default | `bigint` identity |
| Id exposed in URLs/APIs, merges across services | UUID (v7 preferred; native `uuidv7()` exists in Postgres 18, otherwise generate in app) |
| Never | `serial` for new tables; random UUIDv4 on very large, write-heavy tables |

## Foreign keys and onDelete

- `restrict`: default choice for important business entities (orders, invoices).
- `cascade`: only for true children that have no meaning alone (order_items of an order).
- `set null`: optional relationships; column must be nullable.
- Index every FK column (Postgres won't).

## Enums vs alternatives

- `pgEnum`: fixed, small, rarely changing sets. Adding a value is easy; removing/renaming is painful.
- `text` + `check`: easy to change, still enforced.
- Lookup table + FK: when values carry metadata or change often or are managed by admins.

## Soft delete

- Add `deletedAt timestamptz null`.
- Filter `isNull(deletedAt)` in every read path (centralise it in a helper/repository so it can't be forgotten).
- Unique constraints must become partial: `uniqueIndex('users_email_active_uq').on(t.email).where(sql\`${t.deletedAt} is null\`)`.

## Multi-tenancy

- Add `tenantId` (NOT NULL, FK, indexed) to every tenant-owned table.
- Make tenant the leading column of composite indexes and unique constraints (`unique(tenantId, slug)`).
- Always scope queries by tenant in one place (repository layer). Consider Postgres RLS as defense in depth.

## Relations

- Define relations (for the relational query API) separately from FKs. Relations are query-time metadata only, so the DB constraint must still exist.
- Many-to-many: explicit junction table with composite primary key `(a_id, b_id)` and an index on the reverse side `(b_id, a_id)`.

## Anti-patterns

- Storing arrays of ids or comma-separated values in a column instead of a junction table.
- Storing computed totals with no way to reconcile them (if you denormalise, document the source of truth and update atomically).
- Nullable columns that are semantically required.
- A `status` column with no constraint on allowed values.
