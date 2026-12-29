# Interaction and structure

Slop is not only visual. AI-built UI often has interaction patterns no real
product would ship: stacked dialogs, jumping layouts, tiny click targets,
missing hover states.

## P1.3 — Never nest modals

**Slop:** a dialog opening another dialog on top of it (confirm inside
edit inside create), sometimes three deep, each dimming the last.
**Fix:** one modal layer maximum. A sub-flow becomes: a step/view inside the
same dialog, an inline expansion, a popover/menu for small choices, or a
full page for real workflows. Destructive confirmation inside a dialog can
swap the dialog's content instead of stacking a second one.
**Grep:** dialog components rendering other dialog components; state like
`confirmOpen` inside a modal component.

## P1.7 — No layout shift

**Slop:** content jumping as images load, fonts swap, or data arrives —
buttons moving under the user's cursor, text reflowing.
**Fix:** reserve space: aspect-ratio boxes or fixed dimensions for media,
skeletons matching final layout (P1.10), min-heights for async regions.
Check by loading the page on a throttled connection and watching for jumps
(CLS). Shift is felt as cheapness even when users can't name it.

## P1.8 — Make the full row clickable

**Slop:** list rows that navigate, but only the small title link is
clickable; the rest of the row is dead space.
**Fix:** the whole row is the target (stretched-link pattern or row-level
handler), with cursor and hover feedback (P3.5). Keep secondary actions
(buttons/menus inside the row) independently clickable and stop their
propagation. Keyboard focus must still land somewhere sensible.

## P1.9 — Study real apps

**Slop:** inventing patterns from scratch — a checkout, settings page, or
table that works unlike any product users know, because the model improvised.
**Fix:** before building a standard flow, look at how established products
do it (the checkout, the settings layout, the empty state) and follow the
convention users already learned. Novelty belongs in the product's value,
not in where the save button sits. When reviewing AI output, "would a real
app do it this way?" is the test.

## P2.5 — Fix your scrollbar

**Slop:** custom thin/colored/hidden scrollbars that fight the OS, panels
that scroll invisibly with no affordance, double scrollbars (page + panel),
scrollbars overlaying content.
**Fix:** default OS scrollbar unless there is a strong reason; if styled,
keep it visible, grabbable, and consistent everywhere. One scroll region
per view where possible. Content must not hide under the scrollbar, and
horizontal scrollbars on app pages are a bug, not a style.

## P3.5 — Highlight rows on hover

**Slop:** clickable rows/cards with no hover feedback — the user can't tell
what is interactive.
**Fix:** a clear hover background on interactive rows (and cursor pointer),
consistent across lists. Hover is feedback, not decoration: non-interactive
rows get none. Keep an equally clear focus-visible state for keyboard
users; hover never replaces focus.

## P3.6 — One primary button

**Slop:** every action styled as primary — Edit, Download, Duplicate, and
Send all solid black side by side, so nothing is *the* action.
**Fix:** decide the one action the view exists for; it gets primary style.
Everything else: secondary/outline, ghost, or menu items. In dialogs, the
confirming action is primary and Cancel is quiet. If two actions truly
compete, the view probably needs splitting, not two primaries.
**Test:** squint — the eye should land on exactly one button.

## P4.2 — No toast for the obvious

**Slop:** a "✓ Success! Setting updated successfully." toast for flipping a
toggle whose new state is already visible on screen. Feedback about
feedback.
**Fix:** if the result is visible where the user acted (toggle state,
inline edit, item removed from the list), that is the confirmation — no
toast. Reserve toasts for results the user cannot see: background/async
completion, actions whose effect is elsewhere, or failures. Never toast
"successfully" — the word is filler (see P1.2).
**Grep:** toast calls on toggle/switch handlers; `successfully` in toast
strings.

## P4.8 — Stop fading everything in

**Slop:** every section/element fading-and-rising in on load with staggered
delays, so the page starts blank and assembles itself — motion as
decoration, and content the user came for arrives last.
**Fix:** content is simply there on load. Animation is for state changes
the user caused (open/close, add/remove, navigation continuity), kept
short and purposeful. If an entrance animation exists at all, it must not
delay reading or clicking, and must respect `prefers-reduced-motion`.
**Grep:** `animate-` fade/slide utilities on page sections, staggered
`animation-delay`/`transition-delay` chains, scroll-reveal libraries on
above-the-fold content.

## P5.3 — Keep filters in the URL

**Slop:** filter/search/sort state living only in page state — refresh
loses it, the link can't be shared, back button breaks expectations, and
the list may not even match the selected filters.
**Fix:** filters, search query, sort, and pagination go in the URL query
string (`?dogs=yes&max=10km`), read on load and updated on change. The URL
is the state: shareable, bookmarkable, refresh-safe. Verify the results
actually match the filters shown.
**Grep:** filter state in `useState` with no search-params sync.

## P5.6 — Put controls next to what they change

**Slop:** a "Quick actions" bar at the top collecting every button
(Change plan / Replace card / Edit address / Add member) far from the
sections they affect, so users map buttons to sections by guessing.
**Fix:** each control sits inline with its section/row (Plan [Change],
Payment [Replace]). Proximity says what the button acts on; no mapping
needed. A global actions bar is only for actions that are genuinely
global.
