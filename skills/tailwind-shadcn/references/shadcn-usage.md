# shadcn/ui usage

shadcn/ui copies component source into your repo (you own it). It is not a runtime dependency; you update it deliberately.

## Detect the setup

```bash
npx shadcn@latest info        # shows framework, Tailwind version, aliases, and base
```
Also read `components.json` (CSS path, aliases, `cssVariables`, icon library). New projects use **Base UI** by default; **Radix** remains fully supported, and **React Aria** is available as a base (`--base aria`). Existing projects stay on the base they were created with. Do not mix bases in one project. If scripts/CI call `shadcn init` non-interactively, pass the base explicitly (`-b radix` or `--base base`/`aria` per CLI help).

## CLI workflow

```bash
pnpm dlx shadcn@latest add dialog              # install a component (and its dependencies)
pnpm dlx shadcn@latest add dialog --dry-run    # see what would change
pnpm dlx shadcn@latest add dialog --diff       # compare with your modified local copy
pnpm dlx shadcn@latest add dialog --view       # inspect the payload
pnpm dlx shadcn@latest docs combobox           # docs/examples/API for the current base
pnpm dlx shadcn@latest init --preset <code>    # apply a design-system preset
```
- Never hand-write a shadcn component from memory; fetch it with the CLI so the code matches the project's base and version.
- Before re-adding a component you customized, use `--diff`/`--dry-run`; otherwise you may overwrite local changes.
- Do not install `@radix-ui/*`/Base UI packages by hand for components the CLI manages.

## Choosing shadcn vs native

Use shadcn for interaction-heavy widgets where accessibility and focus management are hard: Dialog, AlertDialog, Sheet, Drawer, DropdownMenu, ContextMenu, Popover, Tooltip, HoverCard, Tabs, Accordion, Collapsible, Select/Combobox/Command, Calendar/DatePicker, NavigationMenu, Menubar, Sidebar, Carousel, Resizable, ScrollArea, Data Table (TanStack Table), Sonner.
Use native HTML + Tailwind for: layout, cards, text, badges, simple buttons/links, lists, and forms. Complex pickers (Select, Combobox, DatePicker) from shadcn can be used inside a react-hook-form form through `Controller`.

## Customization order

1. **Tokens** in `globals.css` (colors, radius, fonts). Changes the whole system with no component edits.
2. **A variant** in the component's `cva` (e.g. add `tone: 'success'` to Badge or `size: 'xl'` to Button).
3. **A wrapper** in `components/` (e.g. `PageHeader`, `ConfirmDialog` built on `AlertDialog`) so app-specific composition lives outside `ui/`.
4. **Editing the file in `components/ui`** only when the change should apply everywhere.

Avoid repeating long `className` overrides at every call site; that is a missing variant or wrapper.

## Composition API differences

- Radix: `asChild` merges props into a child element.
- Base UI: a `render` prop replaces the element.
Always look at the existing component code in the repo and `shadcn docs <component>` before composing triggers (`DialogTrigger`, `DropdownMenuTrigger`, etc.). Link that looks like a button works in every base:
```tsx
<Link href="/pricing" className={buttonVariants({ variant: 'outline', size: 'lg' })}>Pricing</Link>
```

## Component-specific rules

- **Dialog / AlertDialog / Sheet / Drawer**: include `Title` and `Description` (use `sr-only` if you do not want them visible). Control open state with `open`/`onOpenChange` only when you need to.
- **Sonner**: render `<Toaster />` once in the root layout; call `toast(...)` from client code. The old `toast` component is deprecated.
- **Select vs native select**: native `<select>` for simple lists; shadcn `Select`/`Combobox` when you need search, custom rendering, or consistent styling across browsers.
- **Data Table**: built on TanStack Table; keep column definitions in their own file and keep server-side pagination/sorting for large data. Do not use it for a short static list.
- **Sidebar**: set the width tokens it expects; check RTL `side`.
- **Calendar**: check locale and week-start; check RTL.
- **Icons**: `lucide-react`, named imports, `size-4`; buttons auto-size nested SVGs unless a `size-*` class is present.
- **Client components**: components using state/effects need `"use client"`; wrap them in small client islands rather than turning whole pages into client components.

## Theming and presets

`shadcn init --preset <code>` applies a portable design system (colors, fonts, radius, style) and reconfigures components; `shadcn/create` previews presets on real components. After changing presets, re-check custom tokens you added (e.g. `--success`) still exist in both `:root` and `.dark`.

## Monorepo (Turborepo)

Keep shared components in a UI package with its own `components.json`; the app also has a `components.json` whose aliases point at the package. Add `@source` in the app CSS for the package path, and make sure the package imports the same `globals.css` tokens. Verify with the CLI template for monorepos if starting fresh.

## Updating

shadcn does not auto-update your copied files. To adopt upstream fixes, run `add <component> --diff`, merge deliberately, and re-test. Keep a short note of which `ui/` files you modified and why.

## Official shadcn skill

shadcn publishes its own agent skill that teaches agents the base differences and CLI flags. It complements this skill; this skill adds the project's token, responsive, and RTL conventions.
