# Bead: sase-1kg — test\_proc\_producer\_inventory fails: New Project apply split moved \_submit\_project\_add/\_create out of new\_project\_apply.py

[Bead Pages](../README.md) / sase-1kg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jm.9.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.9.land/README.md) · **Size:** small
**Created:** 2026-10-13 07:10:22 EDT · **Closed:** 2026-10-26 13:56:11 EDT

## Description

\## CI failure

- **Node:** `tests/ace/tui/test_proc_producer_inventory.py::test_inventory_matches_live_production_source`

Reproduces deterministically on a clean master checkout: tests/ace/tui/test_proc_producer_inventory.py::test_inventory_matches_live_production_source failed in sase tool run check 340199e56682f532ca76bf69e2775b08 (full lane, master 3c08c4676f) and again standalone (`.venv/bin/python -m pytest tests/ace/tui/test_proc_producer_inventory.py`, 1 failed / 3 passed). It is a static source-vs-inventory comparison, so it cannot pass intermittently. Root cause: 35e9768444 (refactor(ace): split new project apply flow, toobig-7v.new_project_apply.0) moved `_submit_project_add` and `_submit_project_create` from src/sase/ace/tui/modals/new_project_apply.py into src/sase/ace/tui/modals/_new_project_apply_flow.py (lines 126 and 152), but the proc-producer inventory in src/sase/ace/tui/_proc_producer_sites_actions.py (about lines 463 and 495) still names new_project_apply.py, so the test reports both 'direct_submit_durable' sites (project.add, project.create) as stale. Fix: re-point those two inventory entries at _new_project_apply_flow.py (and check the facade split left no other moved producer sites). Not caused by the Agents Archive epic, whose landing does not touch either file.

## Notes

[2026-10-26T17:56:11Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/ace/tui/test_proc_producer_inventory.py passes in full on HEAD (run with the 1ki node, 5 passed), so the inventory entries now point at the moved _submit_project_add/_create sites.

## Lineage

```mermaid
flowchart TD
    n0["sase-1kg: test_proc_producer_inventory fails: New Project apply split moved _submit_project_add/_create out of new_project_apply.py [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1kl.1][1] | Need current task scope to identify which fixes this phase resolves | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kl.1/README.md

<!-- sase:referenced-by:end -->
