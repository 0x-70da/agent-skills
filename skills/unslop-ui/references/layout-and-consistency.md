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
