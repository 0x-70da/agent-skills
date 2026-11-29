---
name: react-hook-form-zod
description: Form handling in React and Next.js with react-hook-form + Zod, using native HTML inputs. Use this skill whenever the task involves any form or user input that gets submitted or validated, such as sign up, login, contact, checkout, settings, edit-profile, create/edit-record forms, multi-step wizards, dynamic field lists, or validating form data with Zod. Also use it when the user says "add a field", "validate this input", or "handle the submit", even if they never mention react-hook-form. Prevents the most common AI mistake of managing each field with its own useState.
---

# react-hook-form + Zod (native inputs)

Every form is built with **react-hook-form (RHF) + a Zod schema**. Fields are **native HTML elements** (`<input>`, `<select>`, `<textarea>`) wired with `register`. Do not introduce shadcn/ui or any other form UI library; use one only if the project already depends on it and the user asks for it.

## Never (hard rules)

1. **Never use `useState` per field** (or one `useState` object for the form values). No `value` / `onChange` handlers written by hand for form fields.
2. Never write manual validation (`if (!email.includes('@'))`, regex in a submit handler). Validation lives in the Zod schema.
3. Never store errors, touched, dirty, or loading flags in `useState`. RHF provides `errors`, `touchedFields`, `dirtyFields`, `isSubmitting`.
4. Never call `watch()` at the top of a form component to read values for rendering. Use `useWatch` in a small child component, or `getValues()` inside handlers.
5. Never sync form values with `useEffect` + `setValue`/`reset` without a guard (it wipes user edits on refetch).
6. Never use `Controller` for plain native inputs. Never combine `register` and `value={...}` on the same input.
7. Never trust client validation alone. The server (API route or Server Action) re-validates with the **same schema** using `safeParse`.
8. Never use `key={index}` for field arrays; use `field.id`.

`useState` is fine for UI state that is not form data (modal open, active tab, show-password toggle). A single throwaway input with no validation (a search box) can stay a plain input.

## Workflow

1. **Check versions** in `package.json`: `react-hook-form`, `zod`, `@hookform/resolvers`, `react`. Zod 4 syntax (`z.email()`, `{ error: '...' }`) vs Zod 3 (`z.string().email()`, `{ message: '...' }`) must match the installed version. With React 18, a custom field component needs `forwardRef`; with React 19, `ref` is a normal prop.
2. **Write the schema first** in its own file (no `'use client'`, so the server can import it). Export `z.input` and `z.output` types.
3. **Build the form** with the template below. Add `defaultValues` for every field.
4. **Wire submission**: async `onSubmit`, map server errors with `setError`, disable the button only while `isSubmitting`.
5. **Re-validate on the server** with the same schema.
6. Run the checklist at the bottom.

## Template

```tsx
// schema.ts
import { z } from 'zod';

export const signUpSchema = z
  .object({
    email: z.email({ error: 'Enter a valid email' }),
    password: z.string().min(8, { error: 'At least 8 characters' }),
    confirmPassword: z.string(),
  })
  .refine((v) => v.password === v.confirmPassword, {
    path: ['confirmPassword'],
    error: 'Passwords do not match',
  });

export type SignUpInput = z.input<typeof signUpSchema>;
export type SignUpOutput = z.output<typeof signUpSchema>;
```

```tsx
// SignUpForm.tsx
'use client';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { signUpSchema, type SignUpInput, type SignUpOutput } from './schema';

export function SignUpForm() {
  const {
    register,
    handleSubmit,
    setError,
    formState: { errors, isSubmitting },
  } = useForm<SignUpInput, unknown, SignUpOutput>({
    resolver: zodResolver(signUpSchema),
    defaultValues: { email: '', password: '', confirmPassword: '' },
    mode: 'onTouched',
  });

  const onSubmit = async (values: SignUpOutput) => {
    const res = await signUp(values);
    if (!res.ok) setError('root.server', { message: res.message });
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <TextField label="Email" type="email" autoComplete="email"
        error={errors.email?.message} {...register('email')} />
      <TextField label="Password" type="password" autoComplete="new-password"
        error={errors.password?.message} {...register('password')} />
      <TextField label="Confirm password" type="password" autoComplete="new-password"
        error={errors.confirmPassword?.message} {...register('confirmPassword')} />
      {errors.root?.server && <p role="alert">{errors.root.server.message}</p>}
      <button type="submit" disabled={isSubmitting}>Create account</button>
    </form>
  );
}
```
`TextField` is a small native wrapper (label + input + error with correct ARIA). See `references/native-fields.md`. If the project has none, create it once and reuse it.

## Core rules

- `defaultValues` always complete (`''` for strings, `false` for checkboxes, `[]` for arrays). Never leave fields `undefined`.
- Use the three generics `useForm<Input, unknown, Output>` whenever the schema has `transform`, `coerce`, or `default`. The form holds the **input** type; `onSubmit` receives the **output** type.
- Validation mode: `onTouched` for most forms (default `onSubmit` is also fine). Not `onChange` on everything.
- Do not disable the submit button with `!isValid`. Show errors; disable only on `isSubmitting`.
- Read only the `formState` keys you render (it is a Proxy; reading `isValid`/`isDirty` subscribes to them).
- Native elements use `register`. Use `Controller`/`useController` only for third-party components that don't expose a ref + `onChange`/`onBlur`.
- Empty optional inputs return `""`, not `undefined`. Handle it in the schema (see `references/zod-schemas.md`).
- Numbers: `register('age', { valueAsNumber: true })` plus `z.number()`, or `z.coerce.number()` for required numeric fields only.
- Accessibility: every input has a `<label htmlFor>`, `aria-invalid`, and `aria-describedby` pointing at its error; errors use `role="alert"`; set `type`, `inputMode`, and `autoComplete`.
- Edit forms: render the form after data arrives and pass it as `defaultValues` (or use `values` with `resetOptions: { keepDirtyValues: true }`).
- Dynamic lists: `useFieldArray`, `key={field.id}`, `append` with a full default object.
- Multi-step: one `useForm` in the parent + `FormProvider`; call `trigger([...stepFields])` before advancing.
- Server errors: field-specific with `setError('fieldName', ...)`, general with `setError('root.server', ...)`.
- `mutateAsync` (TanStack Query) inside `onSubmit` needs `try/catch`; `handleSubmit` rethrows.
- Do not mix `<form action={serverAction}>` with `handleSubmit` in the same form. Pick one (see `references/submission-patterns.md`).

## Which reference to read

- `references/zod-schemas.md`: optional/empty fields, coercion, trim, cross-field refine, enums, arrays, files, input vs output types, Zod 3 vs 4 differences.
- `references/submission-patterns.md`: TanStack Query mutation, Server Actions, API errors, reset after success, double submit, shared server validation.
- `references/native-fields.md`: `TextField`/`SelectField`/`CheckboxField` wrappers, textarea, radio groups, `Controller` for custom components, Tailwind styling of invalid state.
- `references/advanced-forms.md`: edit forms, field arrays, multi-step wizards, conditional fields, performance on large forms, file uploads, unsaved-changes warning.

## Checklist before finishing

- [ ] No `useState` for field values, errors, or loading; no manual `onChange`
- [ ] Zod schema in its own file, reused on the server with `safeParse`
- [ ] `defaultValues` complete; generics `<Input, unknown, Output>` when transforms exist
- [ ] Native inputs use `register`; `Controller` only where unavoidable
- [ ] Labels, `aria-invalid`, `aria-describedby`, `role="alert"` present
- [ ] Submit button disabled only by `isSubmitting`; server errors surfaced via `setError`
- [ ] No top-level `watch()`; no `key={index}` in field arrays
- [ ] Versions checked (Zod 3 vs 4, React 18 vs 19)
