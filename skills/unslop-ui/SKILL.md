---
name: unslop-ui
description: Audit and fix AI-generated-looking website UI ("AI slop") — purple gradients and glows, emoji/sparkle icons, colored left borders, eyebrow labels, nested modals and borders, grid backgrounds, beige/serif default landing pages, fade-in-everything animation, buzzword copy, fake live dots, invented numbers, generic "something went wrong" errors, success toasts for obvious actions, inconsistent formats, too many font sizes, multiple primary buttons, layout shift, and other decoration that carries no meaning. Use this skill whenever the user says a UI looks AI-generated, generic, overdesigned, cluttered, or "slop", asks to unslop, clean up, simplify, or polish a page's design, or when reviewing/finishing any AI-built frontend before shipping. Use it even when the user only says "make it look less AI" or "this looks off, fix the design".
---

# Unslop UI

AI-generated UI has tells: decoration added to look designed, copy added to
look complete, and color/badges/dots added to look alive — none of it carrying
meaning. This skill removes those tells. The method is mostly **deletion and
consistency**, not redesign: keep the product, the brand, and the design
system; cut everything that does not inform, distinguish, or enable an action.

The 50 rules below come from @gkurttech's "How to unslop your UI" series
(parts 1–5, the complete series). Rule IDs like `P2.1` mean part 2, rule 1. Full detail per rule
is in the reference files; provenance and how to sync future parts is in
`references/sources-and-updates.md`.

## Never (hard rules)

1. Never add decoration that carries no meaning: colored left borders on
   list rows, purple/pink gradients, glows, eyebrow/kicker labels above
   headings, decorative glyphs (¶, ✦, → as ornament), or borders nested
   inside borders.
2. Never use emoji as icons, and never use the sparkles icon (✨ / `Sparkles`)
   to mean "AI". Use the project's real icon set, one style, one stroke width.
3. Never fake state: no green "live" dots, "Live" pills, pulsing indicators,
   stock counts, percentages, or stats that are not backed by real data.
   If the data does not exist, show nothing or an honest empty state.
4. Never write buzzword copy ("supercharge", "seamlessly", "elevate",
   "cutting-edge", "unlock", "delve", "streamline your workflow"). Say what
   the thing does, in plain words a user would say.
5. Never nest modals. A dialog that needs another dialog is a flow: use a
   page, a step inside the same dialog, or an inline confirmation.
6. Never draw fake photos: no gradient/illustration placeholders where a real
   photo belongs. Use a real image, a plain neutral placeholder, or no image.
7. Never use color, badges, or pills for decoration. Color means something
   (status, error, the one action). Normal/expected states get plain text;
   only exceptions get a badge.
8. Never ship more than one primary button per view/section. Everything else
   is secondary, ghost, or a text action.
9. Never label a button with a generic verb ("Submit", "OK", "Confirm",
   "Yes"). The label names the action and its object: "Send invoice",
   "Delete project", "Save changes".
10. Never let content jump: reserve space for images/media (aspect ratio or
    fixed dimensions), and use one skeleton shape that matches the real
    content layout for every loading state.
11. Never invent a new component, control type, font size, date/number
    format, or page width when the app already has one. Reuse; consistency
    is what makes it look designed.
12. Never "fix" slop by adding more design. If a fix adds an element, a
    color, or a sentence, it is probably wrong. Delete first, then align.
13. Never toast the obvious, and never hide behind "Oops! Something went
    wrong". Visible state is its own confirmation; errors name the specific
    cause and the next action.

## Workflow

1. **Scope the pass.** Identify the pages/components in scope. If the app can
   run, look at it rendered (screenshot or browser) at desktop and mobile
   widths — slop is visual and code review alone misses half of it. Note the
   existing design tokens, icon set, and component library; fixes must use
   them, not introduce new ones.
2. **Audit by category** using the checklist in
   `references/audit-checklist.md`. Grep helps find candidates fast:
   `gradient`, `shadow-` with colored values, `border-l-`, `Sparkles`, emoji
   in JSX/templates, `tracking-widest` + `uppercase` eyebrows, nested
   `Dialog`/`Modal`, `Submit`/`Confirm` labels, hardcoded stats. Confirm each
   hit visually before changing it — some are legitimate (a brand gradient
   in a logo, a real live indicator).
3. **Fix in this order** (biggest tell first, safest change first):
   1. Fake data and fake state (invented numbers, live dots) — delete or
      wire to real data. Never leave a fabricated number in place.
   2. Copy: delete extra text, replace buzzwords, rename buttons.
   3. Decoration: gradients/glows, colored borders, eyebrows, glyphs,
      nested borders, emoji/sparkle icons, fake photos.
   4. Color discipline: badges/pills/color only for exceptions and meaning.
   5. Consistency: font sizes, formats, components, page width, alignment,
      one skeleton, one primary button.
   6. Interaction: full-row click targets, hover states, scrollbar,
      no layout shift, no nested modals.
4. **Critique, then delete more** (P1.5). After the first pass, look again
   and ask of every remaining element: what breaks if this is gone? If the
   answer is "nothing", remove it. Most AI UI needs two deletion passes.
5. **Verify.** Re-render and check: nothing jumps on load, hover/focus states
   are visible, rows are fully clickable where they navigate, one primary
   action per view, formats identical everywhere, pages share one content
   width, edges align to a shared grid, mobile still works, dark mode (if
   any) did not regress. Run the project's lint/typecheck/tests.
6. **Report** what was removed/changed grouped by rule, and call out anything
   intentionally left (real brand elements, real live state) so the user can
   overrule. Do not claim a visual fix you did not render and see.

## The 50 rules, grouped

**Decoration that means nothing** — `references/decoration-and-color.md`
- P1.1 No colored left borders · P2.1 No glows or gradients · P2.2 Emoji are
  not icons · P2.4 No eyebrow labels · P2.8 Avoid unusual characters ·
  P3.1 Don't draw your photos · P3.2 Never use the sparkles icon ·
  P3.8 Use fewer borders · P4.5 No arrows on buttons · P4.7 No grid
  backgrounds · P4.9 Number only real steps · P5.2 Beige is the new AI
  slop · P5.4 No separator characters · P5.9 Change the default font and
  icons · P5.10 Show logos, skip the names

**Color and state must be earned** — `references/decoration-and-color.md`
- P1.6 Badges are for exceptions · P2.3 No fake live dots ·
  P3.4 Use color only for meaning

**Copy and data honesty** — `references/copy-and-data.md`
- P1.2 Delete extra text · P1.4 Write plain copy · P1.5 Critique it, then
  delete more · P2.6 Buttons name the action · P2.9 Don't invent numbers ·
  P3.3 Write dates and numbers one way · P3.7 Delete AI words ·
  P4.3 Say what went wrong · P4.6 Use words customers know ·
  P5.7 Skip the greeting

**Consistency** — `references/layout-and-consistency.md`
- P1.10 Use one skeleton · P2.7 Use fewer font sizes · P2.10 Reuse
  components · P3.9 Keep every page the same width · P3.10 Align everything
  exactly · P4.1 Make it feel like one app · P4.4 Line up your numbers ·
  P4.10 Match nested corners · P5.1 One strong visual anchor ·
  P5.5 Don't squeeze text · P5.8 Group related things

**Interaction and structure** — `references/interaction-and-states.md`
- P1.3 Never nest modals · P1.7 No layout shift · P1.8 Make the full row
  clickable · P1.9 Study real apps · P2.5 Fix your scrollbar ·
  P3.5 Highlight rows on hover · P3.6 One primary button ·
  P4.2 No toast for the obvious · P4.8 Stop fading everything in ·
  P5.3 Keep filters in the URL · P5.6 Put controls next to what they change

## Judgment calls

- **Brand vs slop:** a gradient or color that is the product's actual brand
  (logo, marketing hero the user approved) is not slop. Slop is the default
  AI look applied everywhere: gradient buttons, glowing cards, gradient text
  on headings. When unsure, remove it from app UI and ask about marketing
  surfaces.
- **Marketing pages vs app UI:** these rules are strictest inside the app
  (dashboards, settings, lists, dialogs). Landing pages may keep more visual
  identity, but buzzword copy, fake stats, sparkle icons, and eyebrow labels
  are slop there too.
- **Don't redesign:** unslopping is not a rebrand. Do not change the layout
  concept, palette, or typography family unless the user asks. Remove tells,
  tighten consistency, stop.
- **Accessibility is not decoration:** focus rings, labels, contrast, and
  touch targets stay even when they add visual elements. A hover highlight
  (P3.5) never replaces a focus state.
- Pair with the `tailwind-shadcn` skill (if installed) for token/class-level
  implementation in Tailwind + shadcn projects; this skill decides *what* to
  remove and *why*, that one decides *how* to write it.
