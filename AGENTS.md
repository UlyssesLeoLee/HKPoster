# HK Poster Heavy — Agent entrypoint

This is the always-loaded project router. Keep detailed historical lessons and batch instructions out of this file.

## Before changing anything

1. Check the current branch, worktree, and `git status`. Preserve dirty, untracked, ignored, and other-lane files.
2. Read `font-src/CONTRACT.md` before editing recipes, UFO masters, shared tooling, or parallel lanes. Its file-ownership table and frozen interfaces are authoritative for lane work.
3. Read `font-src/data/design-params.json` for canonical numeric parameters. Read only the relevant `docs/01`–`docs/11` sections for the current task; `docs/08_授权与发布.md` governs licensing and release claims.
4. The previous expanded agent guide is preserved at `docs/AGENTS-archive-2026-12-11.md`. Treat it as historical task-specific reference, not an always-current policy; verify every old lesson against current code, data, and contract before applying it.

## Stable engineering rules

- **Recipes are the design source.** Edit `font-src/src/*.py`, then regenerate the corresponding `.ufo`; never hand-edit generated UFO data. Run `check_recipes.py`.
- **Respect lane ownership.** One lane edits only its claimed files. Do not cross-edit another lane's recipe or master; report out-of-scope defects to the integrator.
- **Separate font design from poster effects.** Neon, outline, metallic, and distressed treatments belong in specimens/poster artwork, not glyph outlines.
- **Measure, render, and inspect.** Use the relevant geometry/codepoint gates and render specimens. A passing script is evidence only for the conditions it actually checks; visual quality still needs image review.
- **Evidence must be real.** Report exact commands and outputs. Keep unrun checks as `NOT_RUN`; never infer test, coverage, or release success.
- **Release claims are fail-closed.** Check the actual tracked license/notice assets and `docs/08_授权与发布.md`. The recorded OFL/APL compatibility issue and any missing APL closure artifacts block distribution claims until resolved.

## Main verification commands

```powershell
python font-src/scripts/verify_all.py
python font-src/scripts/selftest.py
python font-src/tests/run_tests.py
```

`verify_all.py` also enforces the 8 KiB budget for this entrypoint. Put task-specific procedures in the contract, design docs, or the archived guide—not back into this root file.
