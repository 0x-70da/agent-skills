# agent-skills

My collection of agent skills.

## Skills

| Skill | What it does |
|---|---|
| `drizzle-postgres` | PostgreSQL + Drizzle ORM best practices: schema, indexes, queries, transactions, migrations |
| `react-hook-form-zod` | Forms with react-hook-form + Zod and native inputs: schemas, submission, server errors, field arrays |

## Install

```bash
npx skills add 0x-70da/agent-skills --list                          # list
npx skills add 0x-70da/agent-skills                                 # pick interactively
npx skills add 0x-70da/agent-skills --skill react-hook-form-zod     # one skill
npx skills add 0x-70da/agent-skills --skill react-hook-form-zod -g -a claude-code   # global, Claude Code only
```

## Update

```bash
npx skills check && npx skills update
```
