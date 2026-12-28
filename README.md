# agent-skills

My collection of agent skills.

## Skills

| Skill | What it does |
|---|---|
| `drizzle-postgres` | PostgreSQL + Drizzle ORM best practices: schema, indexes, queries, transactions, migrations |
| `react-hook-form-zod` | Forms with react-hook-form + Zod and native inputs: schemas, submission, server errors, field arrays |
| `better-auth` | Better Auth with Express + Next.js + Drizzle: config, sessions, cookies/CORS, authorization, schema, upgrades |
| `tailwind-shadcn` | Tailwind CSS v4 + shadcn/ui: design tokens, mobile-first, dark mode, RTL, cva variants, shadcn usage |
| `unslop-ui` | Audit and fix AI-generated-looking UI: gradients/glows, emoji & sparkle icons, buzzword copy, fake data, inconsistent formats — 40 rules from @gkurttech's unslop series |

## Install

```bash
npx skills add 0x-70da/agent-skills --list                          # list
npx skills add 0x-70da/agent-skills                                 # pick interactively
npx skills add 0x-70da/agent-skills --skill tailwind-shadcn         # one skill
npx skills add 0x-70da/agent-skills --skill tailwind-shadcn -g -a claude-code   # global, Claude Code only
```

## Update

```bash
npx skills check && npx skills update
```
