# Submission patterns

## 1) TanStack Query mutation

```tsx
const qc = useQueryClient();
const mutation = useMutation({
  mutationFn: createPost,
  onSuccess: () => qc.invalidateQueries({ queryKey: ['posts'] }),
});

const onSubmit = async (values: PostOutput) => {
  try {
    await mutation.mutateAsync(values); // awaited, so isSubmitting is accurate
    reset();
  } catch (e) {
    applyServerError(e, setError);
  }
};
```
`handleSubmit` rethrows errors from `onSubmit`, so catch them. Use `mutateAsync` (not `mutate`) so RHF waits for completion.

## 2) Mapping server errors

Have the API return `{ fieldErrors: { email: ['Already used'] }, message?: string }`:
```ts
function applyServerError<T extends FieldValues>(e: unknown, setError: UseFormSetError<T>) {
  const err = e as { fieldErrors?: Record<string, string[]>; message?: string };
  if (err.fieldErrors) {
    for (const [name, msgs] of Object.entries(err.fieldErrors)) {
      setError(name as Path<T>, { type: 'server', message: msgs[0] });
    }
  } else {
    setError('root.server', { type: 'server', message: err.message ?? 'Something went wrong' });
  }
}
```
Render `errors.root?.server?.message` near the submit button with `role="alert"`. Server errors on a field clear when the user edits it and revalidates.

## 3) Server Action called from RHF (recommended with RHF)

```ts
// actions.ts
'use server';
import { signUpSchema } from './schema';

export async function signUpAction(input: unknown) {
  // 1) authenticate/authorize if needed
  const parsed = signUpSchema.safeParse(input);
  if (!parsed.success) {
    return { ok: false as const, fieldErrors: z.flattenError(parsed.error).fieldErrors };
  }
  // 2) business rules (uniqueness etc.), then write
  return { ok: true as const };
}
```
```tsx
const onSubmit = async (values: SignUpOutput) => {
  const res = await signUpAction(values);
  if (!res.ok) {
    Object.entries(res.fieldErrors).forEach(([k, v]) =>
      setError(k as keyof SignUpInput, { message: v?.[0] }));
    return;
  }
  router.push('/welcome');
};
```
Pass a plain typed object, not `FormData`. Server Actions are public endpoints: always validate and authorize inside.

## 4) `<form action>` + `useActionState` (progressive enhancement)

Valid alternative when the form must work without JS: the action receives `FormData`, validates with `safeParse`, and returns errors for `useActionState`. RHF adds little here. Do not combine `action={...}` with `handleSubmit` in the same form.

## 5) Redirect and reset

- Redirect on success (`router.push`) instead of `reset()` when leaving the page.
- Create forms: `reset()` after success. Edit forms: `reset(savedValues)` with the returned record, not an empty reset.
- Use `formState.isSubmitSuccessful` sparingly; prefer explicit state changes in `onSubmit`.

## 6) Double submit and pending UI

`disabled={isSubmitting}` on the button; for pending text: `{isSubmitting ? 'Saving…' : 'Save'}`. For fieldset-wide disabling: `<fieldset disabled={isSubmitting}>`.

## 7) Optimistic or auto-saving forms

Prefer an explicit Save. If auto-saving, debounce, and subscribe without re-rendering:
```ts
useEffect(() => {
  const sub = form.subscribe({ formState: { values: true }, callback: ({ values }) => debouncedSave(values) });
  return () => sub();
}, [form]);
```
(`subscribe` exists in recent RHF 7.x; verify against the installed version.)
