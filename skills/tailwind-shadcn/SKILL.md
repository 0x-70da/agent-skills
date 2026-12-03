---
name: tailwind-shadcn
description: Styling and UI building with Tailwind CSS v4 and shadcn/ui (design tokens in globals.css, mobile-first responsive layouts, dark mode, RTL, component variants with cva, shadcn component usage). Use this skill whenever the task involves styling or building UI in a React/Next.js project, including writing Tailwind classes, editing globals.css or the theme, making a layout responsive, adding dark mode, building pages/sections/cards/navbars/dashboards, adding or customizing shadcn/ui components (dialogs, sheets, dropdowns, tabs, data tables, sidebars, toasts), or fixing visual bugs. Use it even when the user only says "make it look better", "add a modal" or "style this".
---

# Tailwind CSS v4 + shadcn/ui

Build UI from **design tokens defined in `globals.css`**, **mobile-first**, with **no hardcoded values** unless truly one-off. Use shadcn/ui for complex interactive widgets instead of building them from scratch. Native HTML for simple things and for forms.

## Never (hard rules)

1. Never hardcode colors, font sizes, radii, shadows, spacing, or z-index (`bg-[#0f172a]`, `text-[13px]`, `p-[13px]`, `rounded-[10px]`, `z-[9999]`, inline `style` colors) when a token or scale utility exists. Arbitrary values only for genuine one-offs (see `references/tokens-and-theme.md`), and prefer referencing tokens inside them (`var(--header-h)`).
2. Never use palette colors for UI (`bg-blue-500`, `text-gray-600`, `border-slate-200`). Use semantic tokens (`bg-background`, `text-muted-foreground`, `border-border`, `bg-primary`). Palette values appear only inside the theme definition.
3. Never write Tailwind v3 syntax in a v4 project (`@tailwind base`, `tailwind.config.js` theming, `bg-opacity-50`, `flex-shrink-0`, `outline-none`). Check the version first; see `references/v3-to-v4-pitfalls.md`.
4. Never build class names dynamically (`` `bg-${color}-500` ``). Use full class names in a map or `cva`.
5. Never write desktop-first CSS (`grid-cols-3 max-md:grid-cols-1`). Unprefixed = mobile; add `sm:` `md:` `lg:` upward.
6. Never put `dark:` on every element for tokenized colors. Tokens switch in `.dark`; `dark:` is for rare exceptions.
7. Never use physical direction utilities when a logical one exists (`ml-*`, `mr-*`, `pl-*`, `pr-*`, `left-*`, `right-*`, `text-left`, `border-l`). Use `ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`, `text-start`, `border-s`.
8. Never write a shadcn component from memory or copy it by hand. Use the CLI, and check the project's base (Radix, Base UI, or React Aria) first. Never mix bases.
9. Never edit `components/ui/*` for a one-off page tweak. Add a variant, a wrapper component, or change tokens.
10. Never fight specificity with `!important` / the `!` modifier. Fix class order with `cn()` or add a variant.
11. Never use shadcn for trivial elements, and never use shadcn `Form` / `Field` / `Input` / `Label` for forms unless the user asks. Forms use native inputs with react-hook-form (see the `react-hook-form-zod` skill if installed).
12. Never remove focus indicators (`outline-none` / `outline-hidden` without a `focus-visible:` ring).

## Workflow

1. **Detect the setup** (do not assume):
   - Tailwind version: `package.json`; v4 uses `@import "tailwindcss"` in CSS and no `tailwind.config.*` theming; v3 uses `@tailwind` directives and `tailwind.config.js`. For a v3 project follow v3 conventions and do not migrate unless asked.
   - The CSS entry (`app/globals.css` or similar): read its `:root`, `.dark`, and `@theme` blocks to learn the existing tokens **before** writing classes.
   - `components.json`: aliases, `cssVariables`, and which base is in use. Run `npx shadcn@latest info` when unsure.
   - Dark mode strategy (class vs media), RTL (`dir="rtl"`, `lang="ar"`), monorepo/Turborepo layout.
2. **Reuse tokens.** If a needed token does not exist, add it properly (variable in `:root`, value in `.dark`, mapping in `@theme inline`) rather than hardcoding.
3. **Write mobile-first.** Base styles for the smallest screen, then `sm:`/`md:`/`lg:`.
4. **Pick the right tool** with the table below; for shadcn, install through the CLI.
5. **Run the checklist.**

## When to use what

| Need | Use |
|---|---|
| Layout, cards, text, buttons, badges, simple lists | Tailwind + tokens, native elements |
| Forms and inputs | Native elements styled with tokens (see `references/component-patterns.md`) |
| Dialog, Sheet, Dropdown/Context menu, Popover, Tooltip, Tabs, Accordion, Combobox/Command, Calendar/Date picker, Navigation menu, Sidebar, Carousel, Resizable, Data table, Toasts (Sonner) | shadcn/ui (accessibility, focus, keyboard handled for you) |
| Variants of a component (size, tone) | `cva` + `cn` |
| Component that adapts to its container | Container queries (`@container`, `@md:`) |

## Baseline rules

**Tokens and theme**
- Semantic names only. New token = three steps: `:root` value, `.dark` value, `@theme inline` mapping (`--color-x: var(--x)`).
- Colors in OKLCH. Radius from `--radius`. Fonts, breakpoints, and type scale in `@theme`.
- Dark mode via tokens; class strategy needs `@custom-variant dark (&:is(.dark *))` and a theme provider (e.g. `next-themes` with `attribute="class"`, `suppressHydrationWarning` on `<html>`).
- Monorepo: add `@source` for UI packages so their classes are generated.

**Responsive**
- Mobile-first. `sm:` means "from 640px up", not "small screens".
- `min-h-dvh` / `h-dvh`, not `100vh`/`h-screen`, for full-height layouts.
- Touch targets about 44px (`min-h-11`). `hover:` effects must not be the only way to reach something.
- Use `gap-*` for spacing in flex/grid rather than `space-x/y-*`.
- Components that live in different-width containers use container queries.

**Classes**
- Variants with `cva`, merging with `cn()` (`twMerge(clsx())`), user `className` last. Use `tailwind-merge` v3+ with Tailwind v4.
- Use `size-*` for equal width/height. Prefer scale values (`p-3`, `gap-4`, `w-72`); in v4 any integer spacing step works (`p-13`).
- Custom one-off utilities with `@utility` in CSS; avoid heavy `@apply`.
- Transitions: name what changes (`transition-colors`), respect `motion-reduce:`.

**shadcn**
- Add via `npx shadcn@latest add <component>` (pnpm: `pnpm dlx shadcn@latest add <component>`). If you changed that component locally, preview with `--diff` or `--dry-run` first.
- Customize in this order: tokens in `globals.css`, then a variant in the component's `cva`, then an app-level wrapper in `components/`, and only last edit the file in `components/ui`.
- Check API details with `npx shadcn@latest docs <component>`: composition APIs differ between Radix (`asChild`) and Base UI (`render`).
- Use Sonner for toasts (the old toast component is deprecated), `tw-animate-css` for animations, `lucide-react` icons sized with `size-4`.
- Dialog/Sheet always include a Title (and Description); hide visually with `sr-only` if needed.
- Link that looks like a button: `<Link className={buttonVariants({ variant: 'outline' })}>`, which works in every base.

**RTL / Arabic**
- Logical utilities are the default everywhere (cheap and harmless in LTR). If the project is RTL or Arabic (`dir="rtl"`, `lang="ar"`, Arabic UI), they are mandatory: also mirror directional icons (`rtl:rotate-180`), check shadcn components that have a `side`/direction (Sheet, Dropdown, Tooltip, Sidebar), use an Arabic-capable font via `next/font`, and give body text a comfortable `leading-*`.

## Which reference to read

- `references/tokens-and-theme.md`: `globals.css` structure, adding tokens/fonts/breakpoints, when arbitrary values are acceptable, dark mode setup, monorepo `@source`.
- `references/responsive-and-rtl.md`: mobile-first patterns, container queries, dvh, touch targets, logical-property mapping, RTL checklist.
- `references/v3-to-v4-pitfalls.md`: the v3 habits AI writes in v4 projects and the correct v4 equivalents.
- `references/shadcn-usage.md`: CLI workflow, bases (Radix/Base UI/React Aria), customization order, specific components, monorepo, presets.
- `references/component-patterns.md`: `cn`, `cva` variants, wrapper components, native input/label/button styling with tokens, cards, empty/loading states, accessibility.

## Checklist before finishing

- [ ] No hardcoded colors/sizes/radii/z-index; only semantic tokens and scale utilities (arbitrary values justified)
- [ ] Mobile-first (no `max-*` as the base), `dvh` for full height, touch targets sized
- [ ] Logical properties (and RTL checks if the project is RTL)
- [ ] Dark mode works through tokens; no stray `dark:` on tokenized colors
- [ ] No dynamic class-name strings; variants via `cva`; `className` merged with `cn()`
- [ ] shadcn components added with the CLI, matching the project's base; no edits to `ui/` for page-specific styling
- [ ] Focus-visible styles and accessible names/titles present
- [ ] Syntax matches the installed Tailwind version
