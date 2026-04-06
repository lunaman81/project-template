# Project Template

A starter template for building new projects with Claude Code.

## How to use this template

1. Use this repo as a GitHub template (click "Use this template" on GitHub) to create a new repo
2. Open the new repo in Claude Code
3. Paste this as your first message:

```
My project is called [NAME]. It [one sentence about what it does]. Let's get started.
```

Claude reads the CLAUDE.md automatically, asks you three questions (what does done look like, smallest version, what should this NOT do), then starts planning and building.

## What's included

| File | What it does |
|---|---|
| `CLAUDE.md` | Instructions for how Claude should work with you — planning, verification, session management |
| `tasks/todo.md` | Where Claude writes the plan before coding — checkable task list |
| `tasks/lessons.md` | Running log of mistakes and the rules that prevent them |
| `session-log.md` | End-of-session log — what changed, what's open, what to check next |
| `CHANGELOG.md` | Version history of changes |

## How it works

The CLAUDE.md file tells Claude to:

- **Ask before building** — three questions to scope the work
- **Plan before coding** — write tasks to `tasks/todo.md` and confirm with you
- **Verify everything** — never mark something done without proving it works
- **Learn from mistakes** — log lessons to `tasks/lessons.md` so the same mistake doesn't happen twice
- **Log every session** — update `session-log.md` so the next session picks up where this one left off
