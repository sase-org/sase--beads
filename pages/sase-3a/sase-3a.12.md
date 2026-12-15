# Bead: sase-3a.12 — Remediate pyvision symbol: QueryErrorWire

[Bead Pages](../README.md) / [sase-3a](README.md) / sase-3a.12

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-12 22:10:33 EDT · **Closed:** 2026-05-13 01:59:11 EDT
**Plan:** [sdd/plans/202605/pyvision\_test\_only\_public\_symbols\_cleanup.md](https://github.com/sase-org/sase--plans/blob/main/sdd/plans/202605/pyvision_test_only_public_symbols_cleanup.md)

## Description

The `QueryErrorWire` symbol is either public when it is referenced but only in the file that it is defined (make the symbol private by adding a `_` prefix--note that usage with `__all__` does not count as a reference), public because it is referenced by external repos (add a `# pyvision: ` pragma that references an external repo), or unused (remove the symbol completely--do not forget to remove test references too). Can you help me analyze this symbol and perform the appropriate action / file change?

IMPORTANT: Make sure to run the `just pyvision` command after you have removed the corresponding `--epic-symbol` line in the Justfile.

## Notes

[2026-05-13T02:10:33Z · bryanbugyi34@gmail.com] COMMIT: 89183f50d

## Dependencies

- **Blocks:** [sase-3a.15](sase-3a.15.md) ✓ · ⧖ 2026-05-12
- **Depends on:** [sase-3a.9](sase-3a.9.md) ✓ · ⧖ 2026-05-12

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cc3d6cf`](https://github.com/sase-org/sase/commit/cc3d6cf1fae5cec07d2795fb0bc1c1f61388fda7) | ref: remediate QueryErrorWire pyvision symbol (sase-3a.12) | [sase-3a.12](sase-3a.12.md) | 2026-05-13 01:59:34 EDT |
