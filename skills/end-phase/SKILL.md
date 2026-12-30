---
name: end-phase
description: Verify a YIV build phase is actually complete — every step done and its acceptance checks passing against the real repos. Use when the user says "end phase", "close out phase N", or wants to confirm a phase is finished.
---

# end-phase

Checks a whole phase of the YIV build order (`yiv-hq/build/`) before it's declared done.

## Procedure

1. Determine the phase: the user names it, otherwise the **current** phase = the lowest phase number with any step not `done`.
2. Read every `build/p-<phase>xx.md` in that phase.
3. For each step, **verify — don't trust the Status line**:
   - Confirm `Status:` is `done`.
   - Re-run its "Done when" acceptance checks against the actual repos: files/dirs exist, `go build ./...` / `npm run build` succeed, migrations run, the named endpoints/components are present and behave.
4. Outcome:
   - **All pass** → record the phase as complete in `BUILD-ORDER.md`'s progress log (with the date), report a short phase summary, and name the next phase's first step.
   - **Any fail** → list exactly what's missing or broken, set those steps back to `todo` or `in-progress`, and stop. Do not mark the phase complete.

## Rules

- Verify by inspection and by actually building/running, never by the Status line alone.
- Follow `yiv-conventions`; keep `yiv-hq` docs authoritative.
- Don't start the next phase — just report readiness.
