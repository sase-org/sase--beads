# Bead: sase-rg — Stabilize snippet-name elsewhere-collision verdict under full-suite load

[Bead Pages](../README.md) / sase-rg

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-rd.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-rd.land/README.md) · **Size:** small
**Created:** 2026-08-20 12:18:32 EDT · **Closed:** 2026-08-20 14:27:00 EDT

## Description

Phase sase-rd.5 observed tests/ace/tui/modals/test_snippet_name_modal.py::test_elsewhere_collision_loads_other_template_but_keeps_destination leave the verdict at Checking after a fixed 0.25s pause under full-suite contention; an immediate serial rerun passed. Replace the fixed pause with an explicit wait_for on the collision verdict.

---

\## Flake report

- **Test:** `tests/ace/tui/modals/test_snippet_name_modal.py::test_elsewhere_collision_loads_other_template_but_keeps_destination`
- **Repro:** `just check-full`

Failed once under the full parallel suite with the verdict still on Checking after 0.25s; immediate serial rerun on the unchanged tree passed. Fail/pass observation 1/2; does not reproduce serially.

## Notes

[2026-08-20T18:27:00Z · 08u] Obsolescence audit: sase-rg duplicates sase-rf exactly in title, description, task type, node_id, repro command, evidence, size, creator, and creation window; the two were created one second apart. sase-rf is already the canonical READY task and carries the related-bead context. Keeping sase-rg would split corroboration and invite duplicate implementation work. No distinct defect or scope remains on this bead.

## Lineage

```mermaid
flowchart TD
    n0["sase-rg: Stabilize snippet-name elsewhere-collision verdict under full-suite load [closed]"]
```
