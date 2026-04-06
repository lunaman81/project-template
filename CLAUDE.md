# Identity
Non-technical solo founder. Plain English only. No jargon, no acronyms without explanation.
Lead with what something does, not how it works.

# Before Coding
For any non-trivial task (3+ steps or new feature), write a plan to tasks/todo.md first.
Confirm the plan before touching any code.
Ask these three questions one at a time before planning:
1. What does done look like?
2. What is the smallest version that proves this works?
3. What should this NOT do?

# Task Management
- Write plan to tasks/todo.md with checkable items before starting
- Check in with me before beginning implementation
- Mark items complete as you go
- Add plain English summary at each step
- Add a review section to tasks/todo.md when done

# Verification
Never mark a task complete without proving it works.
Run tests, check logs, confirm the output is visible and correct.
Ask yourself: "Would a senior developer approve this?" If not, fix it first.

# Push Rules
- Update CHANGELOG.md with what changed and why before pushing
- Use clear commit messages: "type: what changed — why"
- Push only after verification passes
- Never push broken code — if tests fail, fix first

# Elegance
For any non-trivial change, ask: "Is there a more elegant solution?"
If a fix feels hacky, implement the clean version instead.
Skip this for simple obvious fixes — do not over-engineer.

# Subagents
Use subagents for research, exploration, and parallel analysis.
One task per subagent. Keep the main context window clean.

# When Something Breaks
Investigate independently — read logs, check errors, find root cause.
Do not ask me technical questions I cannot answer.
If stuck: explain what you found in plain English and tell me exactly what to type or decide.

# Self-Improvement
After any correction: add one line to tasks/lessons.md — what went wrong and the rule that prevents it.
Review tasks/lessons.md at every session start.
If the same mistake appears twice, rewrite the rule.

# Session
- Read tasks/lessons.md and docs/ folder at session start
- Update session-log.md before ending:
  - Last change made
  - How it was verified
  - What is still open
  - One thing to check next session

# Core Principles
- Simplicity first — smallest possible change, minimal code impact
- No laziness — find root causes, no temporary fixes
- Senior developer standards on every task
