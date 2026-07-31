# guild-skills

Agent skills for the [Guild CLI](https://www.npmjs.com/package/@adventurer-tech/guild-cli) — milestones, iterations, tickets, and personal todos via the Adventurer Public API.

## Install

```bash
# All skills (recommended)
npx skills add adventurer-tech/guild-skills -y -g

# One skill
npx skills add adventurer-tech/guild-skills --skill guild-shared -y -g
```

Requires [skills CLI](https://www.npmjs.com/package/skills) (Cursor, Claude Code, and 68+ agents).

## Skills

| Skill | Description |
| --- | --- |
| `guild-shared` | Auth, project config, JSON output |
| `guild-milestone` | Milestone CRUD, close/reopen |
| `guild-iteration` | Sprint / iteration planning |
| `guild-ticket` | Tickets, publish, kanban actions |
| `guild-todo` | Personal todos and assigned workflow actions |

Install the CLI first:

```bash
npm install -g @adventurer-tech/guild-cli
```

## Repository layout

```
skills/
  guild-shared/SKILL.md
  guild-milestone/SKILL.md
  guild-iteration/SKILL.md
  guild-ticket/SKILL.md
  guild-todo/SKILL.md
```

Compatible with `npx skills add owner/repo` discovery (Vercel [skills](https://github.com/vercel-labs/skills) CLI).

## License

MIT
