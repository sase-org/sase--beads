# Bead: sase-d3 — Update write\_sdd\_files tests for required plan metadata

[Bead Pages](../README.md) / sase-d3

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-cc](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-cc/README.md)
**Created:** 2026-08-01 08:13:02 EDT · **Closed:** 2026-08-01 08:18:25 EDT

## Description

While verifying sase-cc, just test failed deterministically in tests/test_sdd_file_writes.py::test_write_sdd_files_supports_flat_sidecar_plans_root and ::test_write_sdd_files_rebases_seeded_parent_section. Both fixtures seed plans without required title and goal frontmatter, so validate_plan_for_commit raises required-missing before the path/rebasing behavior under test. Both failures reproduce serially. Update the fixtures or setup to satisfy the current committed-plan contract while preserving the intended sidecar-path assertions.

## Lineage

```mermaid
flowchart TD
    n0["sase-d3: Update write_sdd_files tests for required plan metadata [closed]"]
```
