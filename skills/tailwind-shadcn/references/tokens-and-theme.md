# Tokens and theme (Tailwind v4)

## globals.css structure

```css
@import "tailwindcss";
@import "tw-animate-css";
@custom-variant dark (&:is(.dark *));

:root {
  --radius: 0.625rem;
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --card: oklch(1 0 0);
  --card-foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  --secondary: oklch(0.97 0 0);
  --secondary-foreground: oklch(0.205 0 0);
  --muted: oklch(0.97 0 0);
  --muted-foreground: oklch(0.556 0 0);
  --accent: oklch(0.97 0 0);
  --accent-foreground: oklch(0.205 0 0);
  --destructive: oklch(0.577 0.245 27.325);
  --border: oklch(0.922 0 0);
  --input: oklch(0.922 0 0);
  --ring: oklch(0.708 0 0);
  --header-h: 3.5rem;                  /* layout tokens are fine as plain variables */
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  /* ... every color token gets a dark value */
}

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);
}

@layer base {
  * { @apply border-border outline-ring/50; }
  body { @apply bg-background text-foreground; }
}
```
This mirrors what `shadcn init` generates; **read the project's actual file and extend it**, do not replace it. Why `@theme inline`: the theme values reference other variables, and `inline` makes utilities resolve them at use time so `.dark` overrides work.

## Adding a token (always three steps)

```css
:root { --success: oklch(0.72 0.17 150); --success-foreground: oklch(0.98 0.01 150); }
.dark { --success: oklch(0.6 0.15 150);  --success-foreground: oklch(0.98 0.01 150); }
@theme inline {
  --color-success: var(--success);
  --color-success-foreground: var(--success-foreground);
}
```
Now `bg-success text-success-foreground border-success/40` work. Always add a `*-foreground` partner for readable text and check contrast in both modes.

## Other theme namespaces (in `@theme`)

```css
@theme {
  --font-sans: var(--font-geist-sans), ui-sans-serif, system-ui, sans-serif;
  --breakpoint-3xl: 120rem;          /* gives 3xl: */
  --text-display: 3.5rem;            /* text-display */
  --shadow-card: 0 1px 2px oklch(0 0 0 / 8%);
  --animate-fade-in: fade-in 200ms ease-out;
}
```
- Fonts: load with `next/font` and point `--font-sans` at the CSS variable it exposes.
- Spacing is driven by `--spacing` (default 0.25rem); any integer step works (`p-13`, `w-17`), so arbitrary pixel values are almost never needed.

## Custom utilities

```css
@utility scrollbar-hidden {
  scrollbar-width: none;
  &::-webkit-scrollbar { display: none; }
}
```
Use `@utility` for a reusable single-purpose class. For a reusable chunk of UI, make a React component, not a CSS class with `@apply`.

## Arbitrary values: when OK

| OK | Not OK |
|---|---|
| `aspect-[4/3]`, `grid-cols-[1fr_auto]`, `grid-cols-[repeat(auto-fill,minmax(16rem,1fr))]` | `text-[13px]` (use a scale/token) |
| `h-[calc(100dvh-var(--header-h))]` (references a token) | `bg-[#123456]`, `border-[#e5e7eb]` |
| `w-(--sidebar-width)` (variable shorthand in v4) | `p-[13px]`, `mt-[7px]` |
| `translate-y-[-1px]` style micro-adjustments with a comment | `z-[9999]` (use a z-index scale) |

If an arbitrary value appears twice, promote it to a token or utility.

## Z-index and layers

Keep a small scale and name it: `z-10` (sticky), `z-20` (dropdown), `z-50` (modal/toast). shadcn overlays already use `z-50`; avoid higher numbers.

## Dark mode setup (Next.js)

```tsx
// app/layout.tsx
<html lang="en" suppressHydrationWarning>
  <body>
    <ThemeProvider attribute="class" defaultTheme="system" enableSystem disableTransitionOnChange>
      {children}
    </ThemeProvider>
  </body>
</html>
```
`ThemeProvider` is `next-themes`'s provider in a client component. The `.dark` class on `<html>` matches the `@custom-variant dark` rule above. Without that custom variant, `dark:` follows `prefers-color-scheme` instead of the class.

## Sources in monorepos

Tailwind v4 detects sources automatically but ignores `node_modules` and git-ignored files. In a Turborepo where UI lives in `packages/ui`, add to the app's CSS:
```css
@source "../../packages/ui/src";
```
If utilities used inside a shared package are missing in the built CSS, this is the first thing to check.

## Tooling

- Next.js: `@tailwindcss/postcss` in `postcss.config.mjs`. Vite: `@tailwindcss/vite`. No autoprefixer or postcss-import needed.
- Prettier: `prettier-plugin-tailwindcss` sorts classes; for v4 point it at the stylesheet (`tailwindStylesheet` option).
- Tailwind v4 targets modern browsers (roughly Safari 16.4+, Chrome 111+, Firefox 128+); if older support is needed, stay on v3.
