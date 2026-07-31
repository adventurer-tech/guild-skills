---
name: guild-todo
description: List and manage Guild personal todos and assigned workflow actions via the guild CLI. Use when the user asks about todos, 待办, 工作台, personal reminders, or completing personal todo items.
metadata:
  requires:
    bins: ["guild"]
    cliHelp: "guild todo --help"
---

# guild-todo

## Overview

Manage the current user's Guild todos through `guild todo` subcommands.

- `guild todo list` returns a **unified** `items` array: personal todos (`source: "todo"`) and assigned workflow actions (`source: "action"`).
- Personal todo writes use `guild todo create|update|complete|restore|delete`.
- Workflow actions are **not** completed via `guild todo`; use `guild ticket action` (requires project config).

## When to use

- User says 记一条待办 / 添加到工作台 / list my todos / 今天做什么 / complete that todo.
- Inspect pending todos before acting.

## Boundary with tickets

| Intent | Command family |
| --- | --- |
| Personal reminder / misc chore | `guild todo` |
| Deliverable work (IDEA / BUG / STORY / SUBTASK) | `guild ticket` |
| Kanban workflow (take / submit / approve / …) | `guild ticket action` |

If the user asks to “finish” a todo row:

1. Run `guild todo list` (or use an id already in context).
2. If `source` is `todo` → `guild todo complete --id <id>`.
3. If `source` is `action` → `guild ticket action --no <ticketNo> --name <actionName>` (set `--project-id` / `.guild/config.json` first). For `submit`, ask for `--pull-request-url` when missing.

## Typical workflow

1. List: `guild todo list` (default pending only).
2. Include done or everything: `guild todo list --status completed` / `--status all`.
3. Create: `guild todo create --title "..." [--due YYYY-MM-DD] [--tag x]`.
4. Complete personal todo: `guild todo complete --id <id>`.
5. Tags: `guild todo tags list` / `guild todo tags set --tag a --tag b`.

## Hard rules

1. Prefer `guild todo list` before mutating when the target id is unclear; ask if multiple matches.
2. Do **not** invent todo ids.
3. `guild todo` does **not** require `projectId`; `guild ticket` still does.
4. Never treat an `action` item as a personal todo for `complete` / `delete`.
5. Auth must already work (`guild auth status`); if not, follow `guild-shared`.
