# Responsive and RTL

## Mobile-first

Unprefixed utilities apply to every width; prefixes apply from that breakpoint **up**.

```tsx
<section className="px-4 py-8 md:px-6 md:py-12 lg:px-8">
  <div className="mx-auto grid max-w-6xl grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
    ...
  </div>
</section>
```

Default breakpoints: `sm` 40rem, `md` 48rem, `lg` 64rem, `xl` 80rem, `2xl` 96rem. Use `max-*` (e.g. `max-md:hidden`) only for exceptions.

Patterns:
- Stack on mobile, row on larger: `flex flex-col gap-4 md:flex-row md:items-center`.
- Hide/show: base `hidden` + `md:block`, or `md:hidden` for mobile-only. Do not duplicate whole trees when a class change is enough.
- Navigation: a Sheet/menu button below `md`, inline links from `md` up.
- Tables on mobile: card list below `md` (`md:hidden` / `hidden md:table`) or horizontal scroll in an `overflow-x-auto` wrapper.
- Typography: scale up with breakpoints (`text-2xl md:text-4xl`), not fixed pixel sizes. Prefer `text-balance` on headings and `max-w-prose` for long text.

## Viewport units and safe areas

- `min-h-dvh` / `h-dvh` instead of `100vh` / `h-screen` (mobile browser bars change height).
- Fixed bottom bars: add safe-area padding (`pb-[env(safe-area-inset-bottom)]`, with `viewport-fit=cover` in the viewport meta).

## Touch and interaction

- Interactive targets at least ~44px: `min-h-11 min-w-11` (or padding that achieves it).
- In v4, `hover:` styles only apply on devices that support hover; still never hide essential actions behind hover.
- Always provide `focus-visible:` styles. Use `active:` for touch feedback if needed.

## Container queries

For a component reused in a sidebar and in a full-width area:
```tsx
<div className="@container">
  <div className="grid grid-cols-1 gap-4 @md:grid-cols-2 @xl:grid-cols-3">...</div>
</div>
```
Name containers (`@container/card`, `@md/card:`) when nesting.

## Images and media

`next/image` with `sizes`; `aspect-video`/`aspect-square` plus `object-cover`; avoid fixed pixel widths on responsive images.

## Logical properties (default everywhere)

| Physical (avoid) | Logical (use) |
|---|---|
| `ml-*` / `mr-*` | `ms-*` / `me-*` |
| `pl-*` / `pr-*` | `ps-*` / `pe-*` |
| `left-*` / `right-*` | `start-*` / `end-*` |
| `text-left` / `text-right` | `text-start` / `text-end` |
| `border-l` / `border-r` | `border-s` / `border-e` |
| `rounded-l-*` / `rounded-r-*` | `rounded-s-*` / `rounded-e-*` |
| `float-left` / `float-right` | `float-start` / `float-end` |
| `space-x-*` | `gap-*` |

## RTL checklist (Arabic or any RTL UI)

- `<html lang="ar" dir="rtl">` (set per locale if the app is bilingual).
- Use logical utilities everywhere; use `rtl:` / `ltr:` only for things with no logical form (e.g. `rtl:rotate-180` on arrow/chevron icons, `rtl:-scale-x-100`).
- Flex/grid order follows direction automatically; do not hardcode `flex-row-reverse` to fake RTL.
- Check shadcn components with sides or direction: Sheet (`side`), Dropdown/Popover/Tooltip alignment, Sidebar, Carousel arrows, Breadcrumb separators, Pagination arrows. Prefer the component's direction/`dir` support or flip `side` based on direction.
- Fonts: load an Arabic-capable font with `next/font` (e.g. Cairo, Tajawal, IBM Plex Sans Arabic) and set it as `--font-sans`; use more generous line-height for Arabic body text (`leading-relaxed` or similar).
- Numbers, dates, and currency formatting use the locale (`Intl.*`); keep Latin/Arabic-Indic digit choice consistent.
- Mixed-direction content (English words, emails, URLs inside Arabic text): wrap in `<bdi>` or set `dir="ltr"` on the fragment so punctuation does not jump.
- Test both directions at 360px, 768px, and 1280px widths.
