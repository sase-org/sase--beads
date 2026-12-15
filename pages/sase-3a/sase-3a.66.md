# Bead: sase-3a.66 — Remediate pyvision symbol: persist\_plan\_auto\_approval

[Bead Pages](../README.md) / [sase-3a](README.md) / sase-3a.66

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-12 22:16:19 EDT
**Plan:** [sdd/plans/202605/pyvision\_test\_only\_public\_symbols\_cleanup.md](https://github.com/sase-org/sase--plans/blob/main/sdd/plans/202605/pyvision_test_only_public_symbols_cleanup.md)

## Description

The `persist_plan_auto_approval` symbol is either public when it is referenced but only in the file that it is defined (make the symbol private by adding a `_` prefix--note that usage with `__all__` does not count as a reference), public because it is referenced by external repos (add a `# pyvision: ` pragma that references an external repo), or unused (remove the symbol completely--do not forget to remove test references too). Can you help me analyze this symbol and perform the appropriate action / file change?

IMPORTANT: Make sure to run the `just pyvision` command after you have removed the corresponding `--epic-symbol` line in the Justfile.

## Notes

[2026-05-13T02:16:19Z · bryanbugyi34@gmail.com] Private symbol migration completed: renamed _persist_plan_auto_approval and updated call site/tests; removed epic-symbol from Justfile.

## Dependencies

- **Depends on:** [sase-3a.63](sase-3a.63.md) ✓ · ⧖ 2026-05-12
- **Blocks:** [sase-3a.69](sase-3a.69.md) ✓ · ⧖ 2026-05-12
