# Bead: sase-3a.11 — Remediate pyvision symbol: PhaseAssignment

[Bead Pages](../README.md) / [sase-3a](README.md) / sase-3a.11

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-12 22:10:28 EDT · **Closed:** 2026-05-13 01:40:05 EDT
**Plan:** [sdd/plans/202605/pyvision\_test\_only\_public\_symbols\_cleanup.md](https://github.com/sase-org/sase--plans/blob/main/sdd/plans/202605/pyvision_test_only_public_symbols_cleanup.md)

## Description

The `PhaseAssignment` symbol is either public when it is referenced but only in the file that it is defined (make the symbol private by adding a `_` prefix--note that usage with `__all__` does not count as a reference), public because it is referenced by external repos (add a `# pyvision: ` pragma that references an external repo), or unused (remove the symbol completely--do not forget to remove test references too). Can you help me analyze this symbol and perform the appropriate action / file change?

IMPORTANT: Make sure to run the `just pyvision` command after you have removed the corresponding `--epic-symbol` line in the Justfile.

## Notes

[2026-05-13T02:10:28Z · bryanbugyi34@gmail.com] COMMIT: ad22960d2

## Dependencies

- **Blocks:** [sase-3a.14](sase-3a.14.md) ✓ · ⧖ 2026-05-12
- **Depends on:** [sase-3a.8](sase-3a.8.md) ✓ · ⧖ 2026-05-12

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ed245d7`](https://github.com/sase-org/sase/commit/ed245d73f3d2f6879712c8e869446cbcd88a6ebf) | ref: make PhaseAssignment symbol private (sase-3a.11) | [sase-3a.11](sase-3a.11.md) | 2026-05-13 01:40:42 EDT |
