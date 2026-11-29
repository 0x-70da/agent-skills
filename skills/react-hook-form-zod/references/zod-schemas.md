# Zod schemas for forms

Examples use Zod 4. For Zod 3 replace `z.email()` with `z.string().email()` and `{ error: '...' }` with `{ message: '...' }`.

## Input vs output types

```ts
type Input = z.input<typeof schema>;   // what the form fields hold
type Output = z.output<typeof schema>; // what you get after parse (what onSubmit receives)
useForm<Input, unknown, Output>({ resolver: zodResolver(schema) });
```
`z.infer` equals the output type. Using it for `useForm` values breaks as soon as there is a `transform`, `coerce`, or `default`.

## Required strings

```ts
name: z.string().trim().min(1, { error: 'Required' }),
```
`.trim()` prevents `"   "` passing. An empty `<input>` yields `""`, so use `.min(1)`, not just `z.string()`.

## Optional text fields (empty string is not undefined)

```ts
phone: z
  .string()
  .trim()
  .transform((v) => (v === '' ? undefined : v))
  .pipe(z.string().regex(/^\+?[0-9]{8,15}$/, { error: 'Invalid phone' }).optional()),
```
Simpler alternative when no format check is needed:
```ts
bio: z.string().trim().max(300).transform((v) => v || undefined),
```

## Numbers

- Required number: `z.coerce.number({ error: 'Enter a number' }).positive()` or `register('age', { valueAsNumber: true })` with `z.number()`.
- Optional number: do **not** use `coerce` (it turns `""` into `0`). Use `valueAsNumber` (empty becomes `NaN`) and `z.number().optional()` after mapping `NaN` to `undefined`:
```ts
age: z.preprocess((v) => (v === '' || Number.isNaN(v) ? undefined : v), z.number().int().min(18).optional()),
```
- Money: validate as string with a regex or use integer minor units; avoid float math.

## Dates

`<input type="date">` returns `"YYYY-MM-DD"`. Keep it a string in the form, validate with `z.iso.date()` (Zod 4) or a regex, and convert on the server. `z.coerce.date()` is fine for required dates.

## Checkbox, select, radio

```ts
acceptTerms: z.boolean().refine((v) => v === true, { error: 'You must accept the terms' }),
role: z.enum(['user', 'admin'], { error: 'Choose a role' }),
```
A native `<select>` with a placeholder option `value=""` needs a default of `''`, and the enum fails with the message above until chosen.

## Cross-field rules

```ts
.refine((v) => v.end >= v.start, { path: ['end'], error: 'End must be after start' })
```
Always set `path`, or the error will not appear under any field. Use `superRefine` for several issues or async checks.
Note: object-level refinements only run after all field-level checks pass.

## Arrays

```ts
items: z.array(z.object({ name: z.string().min(1), qty: z.number().int().min(1) }))
  .min(1, { error: 'Add at least one item' }),
```
The array-level error is at `errors.items?.root?.message` (or `errors.items?.message` depending on version); check with the installed RHF.

## Files

`<input type="file">` registers a `FileList`:
```ts
avatar: z
  .custom<FileList>((v) => v instanceof FileList, { error: 'Select a file' })
  .refine((l) => l.length === 1, { error: 'Select one file' })
  .refine((l) => l[0]?.size <= 2 * 1024 * 1024, { error: 'Max 2MB' })
  .refine((l) => ['image/png', 'image/jpeg'].includes(l[0]?.type), { error: 'PNG or JPEG only' }),
```
`FileList` does not exist on the server; for shared schemas validate `File` there (`z.instanceof(File)`) in a separate schema.

## Sharing client and server

- Keep schemas in a file without `'use client'` (e.g. `schema.ts`).
- Server: `const parsed = schema.safeParse(input); if (!parsed.success) return { ok: false, fieldErrors: z.flattenError(parsed.error).fieldErrors };` (Zod 4; in Zod 3 use `parsed.error.flatten().fieldErrors`).
- If the server needs extra rules (uniqueness, permissions), add them after parsing; never trust client-only checks.

## Messages

Keep messages in the schema (or an i18n map), short and user-facing ("Enter a valid email"), never technical.
