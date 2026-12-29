# Audit checklist

Run through all 50 rules for the pages/components in scope. Mark each
**pass**, **fix** (with file/component), or **n/a**. A rule passes only when
checked on the rendered UI, not just in code.

## Decoration and color

- [ ] P1.1 No colored left borders on rows/cards
- [ ] P2.1 No gradients or glows (buttons, cards, text, backgrounds)
- [ ] P2.2 No emoji used as icons
- [ ] P2.4 No eyebrow/kicker labels above headings
- [ ] P2.8 No decorative unusual characters (¶ ✦ ◆ …)
- [ ] P3.1 No drawn/gradient fake photos in photo slots
- [ ] P3.2 No sparkles icon anywhere
- [ ] P3.8 Borders: one containment level max, whitespace does the work
- [ ] P4.5 No arrows on buttons (↗ external and › row chevrons excepted)
- [ ] P4.7 No grid/dot-pattern backgrounds
- [ ] P4.9 Numbers only on real steps, not feature lists
- [ ] P5.2 Palette/type chosen for this product, not beige-serif default
- [ ] P5.4 No • / | separator strings; layout does the separating
- [ ] P5.9 Font and icons deliberately chosen, not untouched defaults
- [ ] P5.10 Recognizable logos shown as tiles, names not repeated
- [ ] P1.6 Badges only on exceptions; normal states plain
- [ ] P2.3 Live dots/pills only on genuinely live items, from real data
- [ ] P3.4 Every colored element encodes meaning; rest is neutral

## Copy and data

- [ ] P1.2 No filler text; every sentence earns its place
- [ ] P1.4 Plain copy, user's vocabulary
- [ ] P1.5 Second deletion pass done after first cleanup
- [ ] P2.6 Every button names its action (no Submit/OK/Confirm/Yes)
- [ ] P2.9 No invented numbers, stats, counts, or ratings
- [ ] P3.3 Dates and numbers formatted one way, via shared formatters
- [ ] P3.7 No AI buzzwords (supercharge, seamlessly, elevate, unlock…)
- [ ] P4.3 Errors name the specific cause and next action (no "Oops!")
- [ ] P4.6 Labels in words customers know, no internal jargon
- [ ] P5.7 No greeting block; page leads with the work/summary

## Layout and consistency

- [ ] P1.10 One skeleton per content type, shaped like the real content
- [ ] P2.7 Font sizes from a small scale; no arbitrary sizes
- [ ] P2.10 Same job = same component/control everywhere
- [ ] P3.9 Same content width across pages of the same layout
- [ ] P3.10 Edges, baselines, and padding aligned to the grid
- [ ] P4.1 Screens share headers, rows, buttons — feels like one app
- [ ] P4.4 Numeric columns right-aligned, decimals lined up
- [ ] P4.10 Nested corners concentric; one radius scale
- [ ] P5.1 One strong visual anchor per view
- [ ] P5.5 Text not squeezed by oversized controls
- [ ] P5.8 Spacing groups related things (tight within, wide between)

## Interaction and structure

- [ ] P1.3 No nested modals
- [ ] P1.7 No layout shift on load (media space reserved)
- [ ] P1.8 Navigating rows fully clickable
- [ ] P1.9 Standard flows follow real-app conventions
- [ ] P2.5 Scrollbar sane: visible, consistent, no double scroll
- [ ] P3.5 Interactive rows highlight on hover (+ focus-visible)
- [ ] P3.6 Exactly one primary button per view/section
- [ ] P4.2 No toast for results already visible on screen
- [ ] P4.8 No fade-in-everything entrance animation
- [ ] P5.3 Filters/search/sort state kept in the URL
- [ ] P5.6 Controls sit next to what they change

## Fast grep sweep (candidates, confirm visually)

```text
gradient | Sparkles | animate-ping | border-l- | tracking-widest
Submit | Confirm | seamlessly | supercharge | elevate | unlock
text-\[ | mt-\[ | p-\[            (arbitrary values breaking the scale)
emoji in components               (outside user content)
hardcoded %, counts, "left", ratings in JSX/templates
Something went wrong | Oops | successfully   (generic errors, filler toasts)
```
