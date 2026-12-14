# My office

A personal assistant set up like an office. Open this repository in Claude Code
(claude.ai/code, the Claude app or the desktop app) and you walk in at the **Front Desk**.

| Room | What it does |
|---|---|
| Front Desk | Routes every request to the right room (`CLAUDE.md`) |
| Mail Room | Inbox summaries, urgent items, reply drafts (needs the Gmail connector) |
| Research | Look things up, compare, briefings, fact checks |
| Communications | Write and edit emails, posts, letters, documents |
| Finance | Budgets, bills, expenses, savings goals |
| Operations | Plans, checklists, reminders, daily routines |
| Trading Desk | Day trading prep, trade plans, risk limits, journal and weekly review |
| Records | Remembers preferences, notes and projects in `records/` |

## How to use it
- Start a new Claude Code session with this repository selected.
- Talk to a room by name — "Finance: build me a monthly budget" — or just ask, and the Front Desk routes it.
- Try: "Good morning, what's on my plate today?" or "Give me a status update from every department."

## Change a department
Each room is a short text file in `.claude/agents/`. Edit its rules and save — or just ask
the Front Desk: "Change the Mail Room so it always signs off with 'Best, A.'".

`office/index.html` is the floor-plan page.
