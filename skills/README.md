# Skills

Claude skills that encode YIV's conventions and drive the build, so any session working in these repos follows the same stack, structure, and design rules — and knows where the build is — without re-deriving it.

- **`yiv-conventions/`** — the project brief: the three repos, the stack, the roadmap data model, and the editorial design rules. Point Claude at it (or install it) when working on `yiv-app` / `yiv-server`.
- **`next-task/`** — finds the first unblocked step in `build/BUILD-ORDER.md` and starts it. Invoke with "next task" / "continue the build".
- **`end-phase/`** — verifies every step in a phase actually passes its acceptance checks before the phase is declared done. Invoke with "end phase N".

The build order itself lives in `../build/` (`BUILD-ORDER.md` + `p-NNN.md` step files). Add more skills as patterns emerge (e.g. a migration-writing or ADR-writing skill).
