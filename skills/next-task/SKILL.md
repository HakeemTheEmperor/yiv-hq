---
name: next-task
description: Find where the YIV build currently is and start the next build step. Use when the user says "next task", "continue the build", "what's next", or wants to resume YIV work across yiv-app / yiv-server.
---

# next-task

Advances the YIV build order in `yiv-hq/build/`.

## Procedure

1. Read `yiv-hq/build/BUILD-ORDER.md` for the step list and the Status convention.
2. Scan `build/p-*.md` in ascending number. Select the **first** step whose `Status:` is `todo` or `in-progress` **and** whose every "Depends on" step is `done`.
3. If no step qualifies:
   - All `done` → tell the user the build order is complete and point at what's next in `docs/overview.md`.
   - A step is `todo` but blocked by an unfinished dependency → report the blockage (which dependency, which step) and stop.
4. Open the selected step's `.md`. Also open what it references (`docs/data-model.md`, `docs/roadmap-module.md`, `docs/design-system.md`, `design/tokens.json`) and the `yiv-conventions` skill.
5. Set that step's `**Status:**` to `in-progress`. Implement it in the correct repo (`yiv-server` or `yiv-app`) following its Approach and "What it does".
6. When its "Done when" checks pass, set `**Status:**` to `done`.
7. Report what was built, show the step's **Commit** message (ready to paste), and name the "Next" step. **Do not** auto-start the next step unless the user asks.

## Rules

- Never start a step whose dependencies aren't `done`.
- Treat `yiv-hq` docs (data model, tokens, design system) as authoritative; follow `yiv-conventions`.
- Do one step per invocation.
- Leave git commits to the user (the desktop bridge can't delete git lock files on Windows) unless they ask you to handle them.
