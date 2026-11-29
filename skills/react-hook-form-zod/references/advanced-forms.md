# Advanced forms

## Edit forms (data from an API)

```tsx
function EditProfile({ id }: { id: string }) {
  const { data, isPending } = useQuery(userQ.detail(id));
  if (isPending) return <Skeleton />;
  return <ProfileForm initial={toFormValues(data)} />;
}

function ProfileForm({ initial }: { initial: ProfileInput }) {
  const form = useForm<ProfileInput, unknown, ProfileOutput>({
    resolver: zodResolver(profileSchema),
    defaultValues: initial,
  });
  // ...
}
```
Mount the form only once data exists. Convert API values to form values (null becomes `''`, dates become `YYYY-MM-DD`).
Alternative: `useForm({ values: data, resetOptions: { keepDirtyValues: true } })` so refetches do not overwrite what the user typed.
After a successful save: `reset(savedValues)` so `isDirty` is computed against the new baseline.

## Field arrays

```tsx
const { fields, append, remove, move } = useFieldArray({ control, name: 'items' });

{fields.map((field, i) => (
  <fieldset key={field.id}>
    <TextField label="Name" error={errors.items?.[i]?.name?.message} {...register(`items.${i}.name`)} />
    <TextField label="Qty" type="number"
      error={errors.items?.[i]?.qty?.message}
      {...register(`items.${i}.qty`, { valueAsNumber: true })} />
    <button type="button" onClick={() => remove(i)}>Remove</button>
  </fieldset>
))}
<button type="button" onClick={() => append({ name: '', qty: 1 })}>Add item</button>
```
Never keep a parallel `useState` array. `key={field.id}`, never the index. `append` with a complete object.

## Multi-step wizard

```tsx
const methods = useForm<Input, unknown, Output>({ resolver: zodResolver(fullSchema), defaultValues, mode: 'onTouched' });
const [step, setStep] = useState(0); // UI step index is legitimate useState
const stepFields = [['email', 'password'], ['name', 'phone'], []] as const;

const next = async () => {
  const ok = await methods.trigger(stepFields[step] as any);
  if (ok) setStep((s) => s + 1);
};

<FormProvider {...methods}>
  <form onSubmit={methods.handleSubmit(onSubmit)}>
    {step === 0 && <StepAccount />}  {/* use useFormContext() inside steps */}
    ...
  </form>
</FormProvider>
```
One `useForm` for the whole wizard. Unmounted fields keep their values by default (`shouldUnregister: false`). Build per-step schemas with `schema.pick(...)` if you want step-level validation, and the full schema at the end.

## Conditional fields

Render with a child that uses `useWatch`:
```tsx
function ShippingFields({ control }: { control: Control<Input> }) {
  const sameAsBilling = useWatch({ control, name: 'sameAsBilling' });
  if (sameAsBilling) return null;
  // register shipping fields here
}
```
In the schema use `z.discriminatedUnion` or `superRefine` so hidden fields do not fail validation. Hidden-but-registered required fields still validate unless unregistered.

## Performance

- Keep `register` for native inputs (uncontrolled, no re-render per keystroke).
- Isolate `useWatch` in the smallest component that needs the value, or use `getValues()` in handlers.
- Read only needed `formState` keys. On very large forms split into sections/components; avoid reading `formState.isValid` with a heavy resolver.
- Do not create the Zod schema inside the component body; define it at module scope (or `useMemo` if it depends on props).

## Unsaved changes warning

```tsx
const { formState: { isDirty } } = form;
useEffect(() => {
  if (!isDirty) return;
  const handler = (e: BeforeUnloadEvent) => { e.preventDefault(); };
  window.addEventListener('beforeunload', handler);
  return () => window.removeEventListener('beforeunload', handler);
}, [isDirty]);
```
For in-app navigation, confirm before router transitions using your router's pattern.

## File uploads

`register('avatar')` gives a `FileList`. Preview with `URL.createObjectURL` (revoke it on cleanup). Upload with `FormData` (or a presigned URL) inside `onSubmit`; do not put base64 in form state.

## Testing

Use React Testing Library + `user-event`: type into fields by label, click submit, assert error text and the submitted payload. Test the Zod schema separately with plain unit tests (valid/invalid cases).
