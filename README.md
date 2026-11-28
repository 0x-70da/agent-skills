# agent-skills

My collection of agent skills.

## Skills

| Skill | What it does |
|---|---|
| `drizzle-postgres` | PostgreSQL + Drizzle ORM best practices: schema, indexes, queries, migrations |

## Install

```bash
npx skills add 0x-70da/agent-skills --list                        # list
npx skills add 0x-70da/agent-skills                               # pick interactively
npx skills add 0x-70da/agent-skills --skill drizzle-postgres      # one skill
npx skills add 0x-70da/agent-skills --skill drizzle-postgres -g -a claude-code   # global, Claude Code only
```