# Bead: sase-3a.45 — Remediate pyvision symbol: git\_query\_wire\_to\_json\_dict

[Bead Pages](../README.md) / [sase-3a](README.md) / sase-3a.45

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-12 22:14:01 EDT
**Plan:** [sdd/plans/202605/pyvision\_test\_only\_public\_symbols\_cleanup.md](https://github.com/sase-org/sase--plans/blob/main/sdd/plans/202605/pyvision_test_only_public_symbols_cleanup.md)

## Description

The `git_query_wire_to_json_dict` symbol is either public when it is referenced but only in the file that it is defined (make the symbol private by adding a `_` prefix--note that usage with `__all__` does not count as a reference), public because it is referenced by external repos (add a `# pyvision: ` pragma that references an external repo), or unused (remove the symbol completely--do not forget to remove test references too). Can you help me analyze this symbol and perform the appropriate action / file change?

IMPORTANT: Make sure to run the `just pyvision` command after you have removed the corresponding `--epic-symbol` line in the Justfile.

## Notes

[2026-05-13T02:14:01Z · bryanbugyi34@gmail.com] Privatized git_query_wire_to_json_dict in src/sase/core/git_query_wire.py; removed public __all__ export and legacy wire-helper tests; removed Justfile suppression entry.

## Dependencies

- **Depends on:** [sase-3a.42](sase-3a.42.md) ✓ · ⧖ 2026-05-12
- **Blocks:** [sase-3a.48](sase-3a.48.md) ✓ · ⧖ 2026-05-12
