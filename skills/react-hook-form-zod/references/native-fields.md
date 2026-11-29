# Native field components

Goal: native inputs, consistent label/error/ARIA, minimal code. Build these once per project (e.g. `components/form/fields.tsx`).

## TextField (works for text, email, password, number, date, tel, url)

```tsx
import { useId, type ComponentProps } from 'react';

type TextFieldProps = ComponentProps<'input'> & {
  label: string;
  error?: string;
  hint?: string;
};

// React 19: ref arrives as a normal prop, so {...register()} just works.
// React 18: wrap with forwardRef and pass ref to <input>.
export function TextField({ label, error, hint, id, className, ...props }: TextFieldProps) {
  const autoId = useId();
  const inputId = id ?? autoId;
  const errorId = `${inputId}-error`;
  const hintId = `${inputId}-hint`;
  const describedBy = [error && errorId, hint && hintId].filter(Boolean).join(' ') || undefined;

  return (
    <div className="grid gap-1">
      <label htmlFor={inputId} className="text-sm font-medium">{label}</label>
      <input
        id={inputId}
        aria-invalid={error ? true : undefined}
        aria-describedby={describedBy}
        className={`rounded-md border px-3 py-2 aria-[invalid=true]:border-red-500 ${className ?? ''}`}
        {...props}
      />
      {hint && <p id={hintId} className="text-xs text-neutral-500">{hint}</p>}
      {error && <p id={errorId} role="alert" className="text-sm text-red-600">{error}</p>}
    </div>
  );
}
```
Usage: `<TextField label="Email" type="email" error={errors.email?.message} {...register('email')} />`.
Put `{...register()}` **after** explicit props only if you intend it to win (it supplies `name`, `onChange`, `onBlur`, `ref`).

## SelectField

```tsx
export function SelectField({ label, error, id, children, ...props }:
  ComponentProps<'select'> & { label: string; error?: string }) {
  const autoId = useId(); const selectId = id ?? autoId; const errorId = `${selectId}-error`;
  return (
    <div className="grid gap-1">
      <label htmlFor={selectId}>{label}</label>
      <select id={selectId} aria-invalid={error ? true : undefined}
        aria-describedby={error ? errorId : undefined} {...props}>{children}</select>
      {error && <p id={errorId} role="alert">{error}</p>}
    </div>
  );
}
// <SelectField label="Role" error={errors.role?.message} {...register('role')}>
//   <option value="">Choose…</option><option value="user">User</option>
// </SelectField>
```

## Textarea, checkbox, radio

- Textarea: same pattern with `ComponentProps<'textarea'>`.
- Checkbox: `<input type="checkbox" {...register('acceptTerms')} />` yields a boolean; label wraps or uses `htmlFor`.
- Checkbox group (array of values): `register('tags')` on several checkboxes with different `value`s yields `string[]` (RHF collects checked values). Default `[]`.
- Radio group: use `<fieldset><legend>…</legend>` and `register('plan')` on each `<input type="radio" value="…">`. Error goes after the fieldset with `role="alert"`.

## Third-party/custom components (the only `Controller` case)

```tsx
<Controller
  control={control}
  name="birthDate"
  render={({ field, fieldState }) => (
    <DatePicker
      value={field.value}
      onChange={field.onChange}
      onBlur={field.onBlur}
      ref={field.ref}            // lets RHF focus it on error
      invalid={!!fieldState.error}
    />
  )}
/>
```
Use `useController` when building a reusable controlled component. If a component can accept a ref and native `onChange(event)`, prefer `register`.

## Styling the invalid state with Tailwind

Use `aria-[invalid=true]:border-red-500` (Tailwind 3.2+ and 4) rather than conditional class strings; the ARIA attribute is already set for accessibility.

## Submit button

```tsx
<button type="submit" disabled={isSubmitting} className="...">
  {isSubmitting ? 'Saving…' : 'Save'}
</button>
```
Other buttons inside a form need `type="button"`, or they submit it.
