# Layout and consistency

Real products look designed mostly because everything is the same where it
should be the same. AI generates each screen fresh, so widths, sizes, and
components drift. Consistency is the fix.

## P1.10 — Use one skeleton

**Slop:** every loading state a different invented skeleton — random bars,
circles, and blocks that don't match the content that replaces them.
**Fix:** one skeleton pattern per content type, shaped like the real layout
(same avatar size, same line heights, same row count rhythm), reused
everywhere that content loads. The skeleton should be a grey version of the
page, not a different page.

## P2.7 — Use fewer font sizes

**Slop:** a page using 8–12 distinct sizes — 13px here, 15px there, 17px
headings, 11px labels — each element sized by feel.
**Fix:** a small type scale (typically 4–6 sizes for app UI: e.g. caption,
body, body-large/emphasis, heading, page title) defined as tokens/utilities.
Every text element picks from the scale; arbitrary sizes (`text-[13px]`)
are a smell. Hierarchy comes from size + weight + color together, so fewer
sizes still give clear structure.
**Grep:** count distinct `text-[...]` arbitrary values and inline
`font-size` declarations.

## P2.10 — Reuse components

**Slop:** the same kind of setting/row/card built three ways on one screen —
toggles here, a dropdown there, segmented controls elsewhere for equivalent
choices; five slightly different card styles across pages.
**Fix:** one component per job, reused. Same kind of choice → same control
type. Audit by looking for near-duplicate components and merge them; when
building new UI, search the codebase for the existing component before
writing a new one.

## P3.9 — Keep every page the same width

**Slop:** content column jumping between pages — settings at 720px,
dashboard full-bleed, profile at 960px — so navigation feels like switching
apps.
**Fix:** one content max-width (per layout type: app shell vs reading page)
applied by the layout, not per page. Pages opt out only for a real reason
(wide data table, editor canvas), and the exception should be obvious.

## P3.10 — Align everything exactly

**Slop:** elements almost aligned — labels a few px off the column, icons
not on the text baseline grid, cards with mismatched padding, headings
starting at different x positions down the page.
**Fix:** a shared spacing scale and grid; align left edges down the page,
align icon+text pairs, equal padding inside repeated components. Check by
overlaying guides or scanning down each edge — misalignment of 2–4px is
exactly what reads as "off" without users knowing why. Use the design
system's spacing tokens; arbitrary margins (`mt-[13px]`) break the grid.

## P4.1 — Make it feel like one app

**Slop:** screens that each look generated separately — row heights, type
sizes, button shapes/widths, and label styles drifting from page to page,
so moving through the app feels like switching products. The umbrella rule
over P2.10, P3.9, and P3.10.
**Fix:** shared layout primitives: one header pattern, one row height/
padding rhythm, one button shape and label style ("Book class", "Add
booking", "Edit profile" — same component, same casing). Audit by putting
screens side by side; anything that changes shape between screens without
a reason is drift. Fix the shared component, not each screen.

## P4.4 — Line up your numbers

**Slop:** amounts left-aligned in a ragged column, so magnitudes can't be
compared at a glance and totals don't line up with the rows they sum.
**Fix:** numeric columns right-aligned (tabular figures where the font
supports them, e.g. `tabular-nums`), decimals aligned, total in the same
column. Applies to invoices, tables, prices, stats — any column of numbers
meant to be scanned or compared. Left-align text, right-align numbers.

## P4.10 — Match nested corners

**Slop:** a square-cornered photo inside a rounded card, buttons with
mismatched radii side by side (small radius next to a full pill) — corners
chosen per element instead of as a system.
**Fix:** concentric radii: inner radius = outer radius − padding, so nested
corners curve in parallel. One radius scale for the app (card, button,
input, chip each pick a step and keep it everywhere). When a card is
rounded, its image/media corners are rounded to match.
**Grep:** mixed `rounded-*` values on sibling buttons/cards; images inside
rounded containers without their own rounding/overflow clipping.
