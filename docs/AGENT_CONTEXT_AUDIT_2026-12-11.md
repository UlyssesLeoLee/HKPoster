# Agent context audit — 2026-12-11

## Root context

- Previous root `AGENTS.md`: 16,970 characters, 360 lines, 30,675 UTF-8 bytes.
- It combined a changing coverage/progress snapshot, 28 detailed engineering lessons, the full command catalog, Wave 1 batch-production procedures, and environment notes in the always-loaded entrypoint.
- The detailed material remains available in `docs/AGENTS-archive-2026-12-11.md`; it was not discarded. The root file is now a short task router with stable invariants and canonical references.
- The local integrated gate `font-src/scripts/verify_all.py` now enforces an 8 KiB root-entrypoint budget. This repository currently has no tracked `.github/workflows/`, so this is a local merge/release gate rather than a claim of hosted CI enforcement.

## Canonical-source and release audit

- `font-src/CONTRACT.md` and `font-src/data/design-params.json` remain the sources for lane ownership and numeric parameters.
- `docs/08_授权与发布.md` now records the tracked-file state. The root guide previously said 8,445 APL-derived codepoints; the release design doc said 7,246. The reproducible authority is `font-src/scripts/hk_apl_list.py`, but its generated `release/APL-derived-codepoints.txt` is not present in the tracked tree.
- `OFL.txt` and root `LICENSE` are tracked. `ARPHICPL.TXT` and `NOTICE.md` are not present in the current tracked tree. The OFL/APL compatibility tension remains unresolved.
- Therefore the release package's APL closure is **not verified** and distribution must remain blocked until the original APL text, notice, generated codepoint list, and count are reconciled. This is an evidence/inventory finding, not a legal opinion.

## Evaluation status

- The A/B/C blind ablation has not been run. No claim is made that the shorter entrypoint improves task quality.
- The measurable change is reduced default context plus an executable size gate. A future blind evaluation should compare the old guide, task-relevant archived sections, and the new router across representative glyph repair, batch production, and release-audit tasks.
