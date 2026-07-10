---
name: guild-ticket
description: Create, update, publish, and manage Guild tickets (IDEA, BUG, STORY, SUBTASK) via the guild CLI. Use when the user asks about tickets, bugs, stories, subtasks, or ticket workflows in Guild.
metadata:
  requires:
    bins: ["guild"]
    cliHelp: "guild ticket --help"
---

# guild-ticket

## Overview

Manage tickets through `guild ticket` subcommands. Ticket numbers (`--no`) are project-scoped.

## Hierarchy rules

| Type | Parent | `--parent-no` | `--milestone-no` |
| --- | --- | --- | --- |
| IDEA / BUG | Must be root (no parent) | Not allowed | Allowed |
| STORY | Parent must be IDEA | **Required** | **Not allowed** |
| SUBTASK | Parent must be STORY or BUG | **Required** | **Not allowed** |

`guild ticket create` enforces the STORY / SUBTASK rules client-side before calling the API.

## Parent resolution (必问)

STORY and SUBTASK always need a parent. When the user does **not** clearly name the parent ticket (by `--no` or equivalent, e.g. "需求 #10", "故事 #25"), **stop and ask** before creating anything. Never invent or auto-create a parent to unblock yourself.

### Hard rules

1. **Do not auto-create parents.** If the user has not named a parent and has not explicitly agreed to create one, do **not** run `guild ticket create` for an IDEA or STORY just to satisfy `--parent-no`.
2. **Creating STORY without a parent:**
   - List candidates: `guild ticket list --type IDEA` (optionally filter by title keywords from the request).
   - Ask the user: attach under which IDEA (`--no`), **or** create a new IDEA.
   - If they choose a new IDEA: confirm title (and milestone if relevant), create the IDEA only after they confirm, then create the STORY with that `--parent-no`.
3. **Creating SUBTASK without a parent:**
   - List candidates: `guild ticket list --type STORY` (or `--type BUG` when the context is bug breakdown).
   - Ask which parent to use.
   - If they need a new STORY: that STORY also needs an IDEA parent — follow step 2 until the full chain is resolved, then create in order (IDEA → STORY → SUBTASK as needed).
4. **Skip asking only when the parent is already explicit** in the user message (e.g. "挂到需求 #10", "给用户故事 #25 加子任务").
5. Ask one clear parent-resolution question; wait for an answer before any `create` that depends on the parent.

### Examples of insufficient input (must ask)

- "新建一条用户故事：支持导出 CSV"
- "加一条子任务：实现 API 端点"

### Examples of sufficient input (may create directly)

- "把需求 #10 拆成 2～3 条用户故事"
- "给用户故事 #25 加一条开发子任务：实现 API"

## Milestone inheritance

- Only IDEA and BUG can be assigned a milestone directly (`--milestone-no` on create, or `set-milestone` later).
- STORY and SUBTASK **inherit** `milestoneId` from their parent at creation time. They never accept `--milestone-no`.
- Milestone planning views filter by each ticket's own `milestoneId`, not by walking the parent tree.
- Ensure the parent root card already has a milestone **before** creating children, or run `set-milestone` on the root afterward (cascades to all descendants).

```bash
# Preferred: assign milestone when creating the idea
guild ticket create --type IDEA --title "..." --milestone-no 3
guild ticket create --type STORY --parent-no <ideaNo> --title "..."

# Or assign milestone to the root after children exist (cascades)
guild ticket set-milestone --no <ideaNo> --milestone-no 3
```

## Typical workflow (parent already known)

Use this path only when the parent ticket number is already known, or after Parent resolution is complete.

1. Create IDEA or BUG at root (optionally with milestone): `guild ticket create --type IDEA --title "..." --milestone-no 3`
2. Break down STORY under the idea: `guild ticket create --type STORY --parent-no <ideaNo> --title "..."`
3. Add SUBTASK under STORY or BUG: `guild ticket create --type SUBTASK --parent-no <storyOrBugNo> --title "..."`
4. Set level: `guild ticket set-level --no <n> --level 2`
5. Reassign milestone on root if needed: `guild ticket set-milestone --no <n> --milestone-no 3`
6. Publish: `guild ticket publish --no <n>`
7. Move to todo lane (creates take action): `guild ticket set-stage --no <n> --stage todo`
8. Take / submit / approve: `guild ticket action --no <n> --name take|submit|approve|reject|untake`

If the user asks for a STORY or SUBTASK without naming a parent, follow **Parent resolution** first — do not skip ahead to step 2 or 3 by creating a parent yourself.

Publish only marks the ticket as published; you must set stage to `todo` before developers can take it (same as moving a card on the kanban).

Approve/reject actions are assigned to the ticket **owner** (usually PO), not PM.

Submit accepts an optional `--pull-request-url`; the repo must be bound to the project or omit the URL.

## Commands

```bash
guild ticket list [--type IDEA|BUG|STORY|SUBTASK] [--status ...] --json
guild ticket get --no <n>

# Root cards (IDEA / BUG)
guild ticket create --type IDEA --title "..." [--milestone-no <n>] [--content-file path]
guild ticket create --type BUG --title "..." [--milestone-no <n>] [--content-file path]

# Child cards (STORY / SUBTASK) — --parent-no required, --milestone-no forbidden
guild ticket create --type STORY --parent-no <ideaNo> --title "..." [--content-file path]
guild ticket create --type SUBTASK --parent-no <storyOrBugNo> --title "..." [--content-file path]

guild ticket update --no <n> [--title ...] [--content-file path]
guild ticket delete --no <n>
guild ticket set-milestone --no <n> [--milestone-no <n>]
guild ticket set-level --no <n> --level <n>
guild ticket set-stage --no <n> --stage todo|doing|review|done
guild ticket set-stage --no <n> --clear
guild ticket set-iteration --no <n> [--iteration-no <n>]
guild ticket publish --no <n>
guild ticket unpublish --no <n>
guild ticket close --no <n>
guild ticket reopen --no <n>
guild ticket action --no <n> --name take|untake|submit|approve|reject [--pull-request-url ...]
```

## Permissions (summary)

- IDEA/BUG create: project access
- STORY/SUBTASK create: `P.ticket.manage`
- publish / unpublish: `P.ticket.publish` / `P.ticket.unpublish`
- set-stage: `P.ticket.manage`
- close / reopen: `P.ticket.close`
- actions: `P.ticket.action`

## Help

When parameters are unclear, run help first:

```bash
guild ticket --help
guild ticket create --help
guild ticket action --help
```

## Tips

- Use `--content-file` for long markdown bodies.
- Use `--json` (default) for machine-readable output.
- Do not use internal UUIDs; always use `--no`.
- Never pass `--milestone-no` when creating STORY or SUBTASK; set the milestone on the parent IDEA/BUG instead.
- Never invent a parent ticket; always ask when the parent is missing.
