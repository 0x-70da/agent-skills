# Queries, Transactions, Concurrency

## Avoid N+1

```ts
// Bad
const rows = await db.select().from(orders);
for (const o of rows) o.items = await db.select().from(items).where(eq(items.orderId, o.id));

// Good: relational API
const rows = await db.query.orders.findMany({ with: { items: true }, limit: 50 });

// Good: single query with inArray when you already have ids
const its = await db.select().from(items).where(inArray(items.orderId, ids));
```

## Select only what you need

```ts
await db.select({ id: users.id, name: users.name }).from(users).where(eq(users.id, id));
```

## Keyset pagination

```ts
import { and, desc, lt, or, eq } from 'drizzle-orm';

// order by (createdAt desc, id desc); cursor = last row's (createdAt, id)
const page = await db
  .select()
  .from(posts)
  .where(
    cursor
      ? or(
          lt(posts.createdAt, cursor.createdAt),
          and(eq(posts.createdAt, cursor.createdAt), lt(posts.id, cursor.id)),
        )
      : undefined,
  )
  .orderBy(desc(posts.createdAt), desc(posts.id))
  .limit(limit + 1); // fetch one extra to know if there is a next page
```
Add an index matching the sort: `index().on(t.createdAt.desc(), t.id.desc())` if the sort is hot.

## Bulk writes and upserts

```ts
await db.insert(tags).values(rows).onConflictDoNothing({ target: tags.slug });

await db
  .insert(counters)
  .values({ key, value: 1 })
  .onConflictDoUpdate({ target: counters.key, set: { value: sql`${counters.value} + 1` } });
```
Chunk very large inserts (e.g. 1000 rows per statement) to stay under parameter limits.

## Transactions

```ts
await db.transaction(async (tx) => {
  const [order] = await tx.insert(orders).values({ userId, total }).returning();
  await tx.insert(orderItems).values(items.map((i) => ({ ...i, orderId: order.id })));
});
// Do emails / payment calls AFTER commit (or via an outbox table).
```
- Use `tx`, never `db`, inside the callback.
- Throwing rolls back; `tx.rollback()` also works.
- Keep transactions short.

## Atomic updates and locking

```ts
// Atomic decrement, no race
const res = await db
  .update(products)
  .set({ stock: sql`${products.stock} - ${qty}` })
  .where(and(eq(products.id, id), gte(products.stock, qty)))
  .returning({ id: products.id });
if (res.length === 0) throw new Error('Out of stock');

// Row lock when you must read then decide
await db.transaction(async (tx) => {
  const [row] = await tx.select().from(accounts).where(eq(accounts.id, id)).for('update');
  // ...validate, then update
});
```
Lock rows in a consistent order across code paths to avoid deadlocks.

## Idempotency

- Table or column with a unique `idempotencyKey`. Insert with `onConflictDoNothing`; if nothing inserted, fetch and return the existing result.
- Webhooks: store the provider event id with a unique constraint before processing.

## Outbox pattern (reliable side effects)

Write the domain change and an `outbox` row in the same transaction; a worker sends emails/events from the outbox and marks them done.

## Dynamic filters

Build an array of conditions and pass `and(...conds)`; `and()` ignores `undefined`. Whitelist sortable columns; never interpolate a column name from user input.

## Money handling

- Keep as integer minor units or `numeric` strings; use a decimal library (e.g. `decimal.js`/`dinero.js`) for arithmetic. Never `parseFloat` for calculations.
