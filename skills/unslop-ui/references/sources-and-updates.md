# Sources and updates

This skill is distilled from @gkurttech's "How to unslop your UI" series on
X. Each part is a short post plus a ~60-second video listing 10 rules with
before/after mock-UI examples. Rule IDs in this skill are `P<part>.<number>`
using the numbering inside each part, so new parts can be appended without
renumbering existing rules.

## Synced sources

| Part | Post | Date | Rules |
|---|---|---|---|
| 1 | https://x.com/gkurttech/status/2136014514784989589 | 2026-12-24 | P1.1–P1.10 |
| 2 | https://x.com/gkurttech/status/2136422260567314558 | 2026-12-25 | P2.1–P2.10 |
| 3 | https://x.com/gkurttech/status/2137095387035128179 | 2026-12-27 | P3.1–P3.10 |
| 4 | https://x.com/gkurttech/status/2137453999968153607 | 2026-12-28 | P4.1–P4.10 |
| 5 | https://x.com/gkurttech/status/2137800281685471526 | 2026-12-29 | P5.1–P5.10 |

Last synced: 2026-12-29 (parts 1–5, 50 rules). Part 5 is titled "the end"
and its outro says "Follow for more" with no part 6 tease, so the series
appears complete; the update procedure below still applies if he posts
more.

Note: in part 2's thread the author pointed readers to an existing
`deslop-ui` skill by @gwevans6 (github.com/gwevans/skills), and in part 5's
thread he listed several community skills covering these rules
(gwevans/skills, impeccable.style, heydamir/unslop, usehallmark.com,
unslop-anything.dev, a gist by @Una, felipebasurto/unslop-ui,
febbhav/signs-of-ai-design). This skill is an independent write-up of the
same posts, structured for this repo; check those when updating, in case
they track new material faster.

## How to update when a new part drops

1. Open the new post (and any author thread replies). The rules are in the
   video: intro/outro list of 10, then one slide per rule with a mock-UI
   example. Extract rule titles + what the bad/good examples show.
2. Add the post to the table above with its date and rule range
   (`P6.1–P6.10`, etc.), and bump "Last synced".
3. For each new rule, add an entry (Slop / Fix / Grep where useful) to the
   matching thematic reference file — or a new reference file if it starts a
   new theme. Keep the author's rule title as the heading.
4. Update `SKILL.md`: the grouped rule list, and the hard-rules section only
   if a new rule is truly a never-do. Update the rule count in the intro.
5. Add the new rules to `references/audit-checklist.md` under their theme.
6. If a new part contradicts or refines an old rule, edit the old entry and
   note the change there instead of leaving both versions.
7. Re-read the whole skill once for duplicates: later parts may restate an
   earlier rule in new words — merge, don't duplicate.
