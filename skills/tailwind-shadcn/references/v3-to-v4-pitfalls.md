# Tailwind v3 habits in v4 projects

AI models trained mostly on v3 often write these. Confirm the installed version, then use the v4 form. Verify exact names against the upgrade guide for the installed v4 release.

## Setup and config

| v3 | v4 |
|---|---|
| `@tailwind base; @tailwind components; @tailwind utilities;` | `@import "tailwindcss";` |
| `tailwind.config.js` for theme/colors/fonts | `@theme { ... }` in CSS (config file only if needed via `@config`) |
| `content: [...]` globs | automatic source detection; extra paths via `@source` |
| `tailwindcss` + `autoprefixer` + `postcss-import` | `@tailwindcss/postcss` (Next) or `@tailwindcss/vite` |
| `@plugin 'tailwindcss-animate'` | `@import "tw-animate-css";` |
| `darkMode: 'class'` in config | `@custom-variant dark (&:is(.dark *));` |
| `container` config (center, padding) | `@utility container { margin-inline: auto; padding-inline: ... }` |
| `theme('colors.red.500')` in CSS | `var(--color-red-500)` |
| `@layer components { .btn { @apply ... } }` for custom utilities | `@utility` |

## Class renames and removals

| v3 | v4 |
|---|---|
| `bg-opacity-50`, `text-opacity-*` | `bg-black/50`, `text-foreground/70` |
| `flex-shrink-0`, `flex-grow` | `shrink-0`, `grow` |
| `overflow-ellipsis` | `text-ellipsis` |
| `decoration-slice` / `decoration-clone` | `box-decoration-slice` / `box-decoration-clone` |
| `shadow-sm` -> `shadow-xs`; `shadow` -> `shadow-sm` | the whole scale shifted by one step (same for `blur`, `drop-shadow`, `backdrop-blur`) |
| `rounded-sm` -> `rounded-xs`; `rounded` -> `rounded-sm` | same one-step shift |
| `outline-none` | `outline-hidden` (and still add `focus-visible:` ring) |
| `ring` (3px) | `ring-3` for the old width; bare `ring` is 1px |
| `!bg-red-500` (prefix important) | `bg-red-500!` (suffix) |
| `bg-[--my-var]` | `bg-(--my-var)` |
| `grid-cols-[max-content,auto]` | `grid-cols-[max-content_auto]` (underscores, not commas) |

## Behavior changes that bite

- Default border and ring colors are now `currentColor`; always set a color (`border border-border`).
- Variants stack left-to-right (e.g. `*:first:pt-0` order matters differently than in v3).
- `hover:` applies only on devices that support hover.
- Buttons use the default cursor (add `cursor-pointer` only if the design wants it).
- Placeholder text color follows the current text color at reduced opacity.
- `space-x/y-*` selectors changed; prefer `gap-*`.
- Colors are OKLCH-based; some palette values look slightly different from v3.
- `tailwind-merge` must be v3+ for v4 class names (older versions do not know the renamed utilities and merge incorrectly).

## shadcn on v4

- Components are updated for v4 and React 19: no `forwardRef`, `data-slot` attributes on parts, `@theme inline` mapping for tokens.
- `toast` is deprecated in favor of Sonner.
- Animations come from `tw-animate-css`, not `tailwindcss-animate`.

## Migration

Run the official upgrade tool (`npx @tailwindcss/upgrade`) on a clean git branch, review the diff, and re-test visually. Do not mix v3 and v4 syntax in the same project.
