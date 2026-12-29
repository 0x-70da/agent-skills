# Decoration and color

The largest family of AI tells: visual elements added to make a screen look
designed or alive, carrying no information. The fix is almost always removal,
not replacement.

## P1.1 — No colored left borders

**Slop:** every list row/card gets a thick left bar, each a different color
(blue, orange, green, purple…) with no legend and no meaning.
**Fix:** remove the bars. Rows separated by whitespace or one hairline
divider. If a category color system genuinely exists, it needs a legend and
must be the *same* mapping everywhere — and even then a small dot or text
label usually beats a bar.
**Grep:** `border-l-2/4`, `border-left` with per-item colors, `accentColor`
style props on rows.

## P2.1 — No glows or gradients

**Slop:** purple-to-pink gradient buttons/cards/text, colored blurred glows
behind cards, gradient borders. The single most recognizable AI look.
**Fix:** solid token colors. Primary button = solid primary (often plain
black/white in neutral systems). Card = surface color + hairline border or
one subtle neutral shadow. Heading = plain text color.
**Exception:** the product's real brand gradient, used sparingly and
deliberately (logo, one hero moment) — not on every button and card.
**Grep:** `bg-gradient`, `from-`/`to-`/`via-`, `linear-gradient`,
colored `shadow-[...rgba(...)]`, `blur-3xl` glow blobs.

## P2.2 — Emoji are not icons

**Slop:** 🚀 📊 ⚙️ as navigation/menu/feature icons. Renders differently per
platform, can't be colored or sized consistently, reads as placeholder.
**Fix:** the project's icon set (e.g. Lucide) at one size and stroke width,
or no icon at all — text-only nav is fine and often cleaner.
**Exception:** emoji inside user content, reactions, or genuinely playful
consumer copy. Never as UI chrome.
**Grep:** emoji characters in components/templates outside content strings.

## P2.4 — No eyebrow labels

**Slop:** a small uppercase letter-spaced kicker above every heading
("FEATURES" over "Everything you need", "DASHBOARD" over "Overview").
**Fix:** delete the eyebrow; the heading stands alone. If sections need
distinguishing, the heading text itself should do it.
**Grep:** `uppercase` + `tracking-widest/wider` + small text above headings.

## P2.8 — Avoid unusual characters

**Slop:** decorative glyphs as ornament — ¶, ✦, ◆, ❖, arrows and asterisks
sprinkled into labels, dividers, and buttons ("Get started →" everywhere).
**Fix:** plain text. An arrow is allowed when it means direction/navigation
and is used consistently; ornament glyphs go.
**Grep:** `¶ ✦ ◆ ❖ ✧` and similar in UI strings.

## P3.1 — Don't draw your photos

**Slop:** listings/cards where a photo belongs filled with a gradient
"sunset" illustration, abstract shapes, or AI-drawn scenery pretending to be
a photo.
**Fix:** a real photo; if none exists, a plain neutral placeholder (solid
muted surface, maybe a simple icon) or no image area at all. Never fake
photography.
**Note:** deliberate illustration systems (empty states, onboarding) are
fine — the tell is illustration *substituting* for a photo in a photo slot.

## P3.2 — Never use the sparkles icon

**Slop:** ✨ / `Sparkles` on every AI-adjacent button ("Summarize",
"Improve", "Generate"). It says nothing about the action.
**Fix:** label the action in words; if an icon is needed, use one that
depicts the action (wand is the same problem — prefer text, or a specific
icon like `FileText` for summarize). AI features do not need a badge of
AI-ness.
**Grep:** `Sparkles`, `✨`, `Wand2`/`MagicWand` icon imports.

## P3.8 — Use fewer borders

**Slop:** boxes inside boxes inside boxes — a bordered card containing
bordered rows containing bordered chips; every section outlined.
**Fix:** one level of containment maximum. Separate with whitespace and
alignment first, a hairline divider second, a border last. Settings/account
pages are usually plain label/value rows with dividers, not nested cards.
**Test:** squint at the page — if you see a grid of rectangles, remove
borders until structure comes from spacing and type hierarchy.

## P1.6 — Badges are for exceptions

**Slop:** a pill/badge on every row ("Delivered", "Active", "Normal",
"Completed" all badged), so nothing stands out.
**Fix:** expected/normal states are plain muted text or omitted entirely.
Only the exception ("Delayed", "Failed", "Overdue") gets a badge, in a
meaningful color. If everything is badged, the badge means nothing.

## P2.3 — No fake live dots

**Slop:** green pulsing dots and "Live" pills on things that are not live —
future calls, static lists, every avatar "online".
**Fix:** live/online indicators only from real presence/state data, only on
the items actually live right now. A scheduled thing shows its time, not a
dot. Remove pulse animations from status that does not change.
**Grep:** `animate-ping`, `animate-pulse` on dots, hardcoded `Live` labels.

## P3.4 — Use color only for meaning

**Slop:** rainbow lists — each row/icon/tag a different hue for variety.
**Fix:** neutral by default (text, muted, surface, border tokens). Color
appears where it encodes something: error/destructive, success, warning,
the primary action, a real category system with a legend. One row needing
attention ("Water today", "Overdue") in red among neutral rows works
*because* the rest is neutral.
**Test:** for each colored element ask "what does this color tell the user?"
No answer → neutral.

## P4.5 — No arrows on buttons

**Slop:** a trailing "→" on every button and link ("Get a quote →",
"Book now →"), added to make plain buttons feel designed. Extends P2.8.
**Fix:** buttons are just their label. Two arrows survive because they mean
something: "↗" on links that leave the site/app, and a "›" chevron on rows
that navigate deeper. Everything else loses the arrow.
**Grep:** `→` inside button/link labels.

## P4.7 — No grid backgrounds

**Slop:** a faint blueprint/graph-paper grid (or dot grid) behind the hero
or whole page — the landing-page cousin of the gradient (P2.1).
**Fix:** plain background. If a section needs separation, use a surface
color change or whitespace, not a pattern. A grid is only justified when
the product itself is spatial (canvas, map, design tool) and the grid is
functional.
**Grep:** `background-image` with `linear-gradient` grid lines or
`radial-gradient` dot patterns, `bg-[linear-gradient...]` utilities.

## P4.9 — Number only real steps

**Slop:** feature/benefit lists numbered "01 / 02 / 03" to look structured,
when nothing is sequential — the numbers imply an order that does not exist.
**Fix:** numbers only where order matters: real steps in a flow ("How it
works" 1-2-3), ranked lists, ordered instructions. Feature lists get plain
headings. Same logic as badges (P1.6): a marker used everywhere means
nothing.

## P5.2 — Beige is the new AI slop

**Slop:** the cream/beige landing page with a serif headline and a
terracotta button — the "tasteful" default every AI now reaches for after
purple gradients (P2.1) got called out. A palette chosen because it is
safe, not because it is the product's.
**Fix:** commit to an actual palette and type voice that fit this product
(dark green + lime, navy + yellow, plain white + blue — anything chosen,
not defaulted). If beige/serif/terracotta is genuinely the brand, keep it;
the tell is that it appears regardless of what the product is.
**Test:** swap the logo for a competitor's — if the page still works
unchanged, the design says nothing about this product.

## P5.4 — No separator characters

**Slop:** metadata crammed into one string joined by "•" and "|"
("2 beds • 64 m² • Floor 3 | $1,450 per month • Free from Feb 1").
Extends P2.8: layout should do this job.
**Fix:** let structure separate: title on its own line, specs as spaced
columns or a muted second line, price aligned in its column (P4.4),
availability as its own line. Separator characters in a string mean the
layout gave up.
**Grep:** `•` and `|` inside rendered metadata strings (not in prose).

## P5.9 — Change the default font and icons

**Slop:** the untouched default sans (Inter/system) plus the default thin
outline icon set on every product, whatever its audience — a kids' swim
school that looks like a dev tool.
**Fix:** pick a typeface and icon style with some character that fit the
product, and apply them consistently. This is the positive side of P5.2:
identity comes from deliberate choices. Keep readability and one icon
style/weight (P2.2 still applies — characterful, not emoji).
**Note:** inside dense app UI, a neutral font is often right; this rule
bites hardest on marketing pages and consumer products where the default
look is the whole identity.

## P5.10 — Show logos, skip the names

**Slop:** an integrations/connect list as rows of plain text names, each
with its own "Connect" button, when every entry has a logo users
recognize faster than the word.
**Fix:** a grid of logo tiles; the logo is the label and the tile is the
target. Keep names available for accessibility (alt text / aria-label)
and for genuinely unknown brands. Same deletion logic as P1.2: remove
what the visual already says.
