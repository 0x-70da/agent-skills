# Component patterns

## `cn`

```ts
// lib/utils.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';
export const cn = (...inputs: ClassValue[]) => twMerge(clsx(inputs));
```
Always put the caller's `className` last: `cn(base, variants, className)`.

## Variants with cva

```tsx
import { cva, type VariantProps } from 'class-variance-authority';

const badge = cva(
  'inline-flex items-center gap-1 rounded-md px-2 py-1 text-xs font-medium',
  {
    variants: {
      tone: {
        neutral: 'bg-muted text-muted-foreground',
        success: 'bg-success/15 text-success',
        danger: 'bg-destructive/15 text-destructive',
      },
    },
    defaultVariants: { tone: 'neutral' },
  },
);

type BadgeProps = React.ComponentProps<'span'> & VariantProps<typeof badge>;
export function Badge({ tone, className, ...props }: BadgeProps) {
  return <span className={cn(badge({ tone }), className)} {...props} />;
}
```
No class names built from props; every class appears in full in the source.

## Native form control styling with tokens (no shadcn Form)

Keep native elements and style them with the same tokens shadcn uses so everything matches:

```tsx
export const field =
  'w-full rounded-md border border-input bg-background px-3 py-2 text-sm ' +
  'placeholder:text-muted-foreground ' +
  'focus-visible:outline-none focus-visible:ring-3 focus-visible:ring-ring/50 focus-visible:border-ring ' +
  'aria-[invalid=true]:border-destructive aria-[invalid=true]:ring-destructive/20 ' +
  'disabled:cursor-not-allowed disabled:opacity-50';
// <input className={cn(field, className)} ... />
```
Labels: `text-sm font-medium`; error text: `text-sm text-destructive`; hint text: `text-xs text-muted-foreground`. See the `react-hook-form-zod` skill's `TextField` for the wiring and ARIA.

## Buttons and links

Use shadcn `Button` / `buttonVariants` if the project has them; otherwise a small `cva` button with `bg-primary text-primary-foreground hover:bg-primary/90 focus-visible:ring-3 focus-visible:ring-ring/50` and size variants. Minimum touch height `min-h-10` or `h-11` on mobile.

## Cards and sections

```tsx
<article className="rounded-lg border border-border bg-card p-4 text-card-foreground shadow-xs md:p-6">
  <h3 className="text-lg font-semibold">{title}</h3>
  <p className="mt-1 text-sm text-muted-foreground">{description}</p>
</article>
```
Section rhythm: `py-12 md:py-16`, container `mx-auto w-full max-w-6xl px-4 md:px-6`. Put the container in one `Container` component instead of repeating the classes.

## Wrapper components over editing `ui/`

```tsx
// components/confirm-dialog.tsx  (built on shadcn AlertDialog)
export function ConfirmDialog({ title, description, onConfirm, children }: Props) {
  return (
    <AlertDialog>
      <AlertDialogTrigger asChild>{children}</AlertDialogTrigger>   {/* or render= in Base UI; check the repo */}
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>{title}</AlertDialogTitle>
          <AlertDialogDescription>{description}</AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel>Cancel</AlertDialogCancel>
          <AlertDialogAction onClick={onConfirm}>Confirm</AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  );
}
```

## Styling parts with `data-slot`

shadcn components mark their parts with `data-slot`. Style them from a parent without editing the component:
```tsx
<Card className="[&_[data-slot=card-title]]:text-xl">
```
Prefer a variant if you use this often.

## Loading, empty, and error states

- Skeletons: `animate-pulse rounded-md bg-muted` blocks that match the final layout to avoid layout shift.
- Empty state: icon (`size-8 text-muted-foreground`), one-line title, one-line hint, one primary action.
- Respect `motion-reduce:animate-none`.

## Accessibility basics

- Semantic elements (`button`, `a`, `nav`, `main`, `section` with a heading, `ul`/`li`).
- Visible focus: `focus-visible:ring-3 focus-visible:ring-ring/50`.
- Icon-only buttons need `aria-label`; decorative icons `aria-hidden`.
- Color is never the only signal (pair error color with text/icon).
- Check contrast of every token pair in light and dark.
- Dialogs/sheets: title, description, focus returns to the trigger (handled by the primitives; do not break it with custom unmounting).

## Animations

Use `tw-animate-css` utilities (`animate-in fade-in-0 zoom-in-95`) or `@theme` animation tokens. Keep durations short (150-250ms), animate `opacity`/`transform`, and add `motion-reduce:` fallbacks.
