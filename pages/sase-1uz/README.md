# Bead: sase-1uz — Project metadata audit still expects the pre-split lumberjack refresh site

[Bead Pages](../README.md) / sase-1uz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1f7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1f7/README.md) · **Size:** small
**Created:** 2026-11-22 13:06:04 EST · **Closed:** 2026-11-22 20:14:45 EST

## Description

Commit 97a2f821c2 moved _run_tick into src/sase/axe/_lumberjack_tick.py, but tests/_project_display_presentation_audit_metadata.py still scans and allowlists src/sase/axe/lumberjack.py. Update both the audited file inventory and expected loader tuple to follow the real refresh_project_display_snapshot call, retaining the boundary assertion. Recorded check 213943eade02826f091c8cae17601735 and an unmodified-HEAD targeted rerun both fail with the old tuple missing and no unexpected loader calls.

---

\## CI failure

- **Node:** `tests/test_project_display_presentation_audit.py::test_project_metadata_loaders_stay_at_reviewed_tui_worker_boundaries`

The recorded check and an isolated unmodified-HEAD rerun fail identically. The missing AST location is deterministic: production moved to _lumberjack_tick.py while the audit still names lumberjack.py. Earlier tool triage labeled it FLAKY, but this independent reproduction identifies a stale source-path expectation.

## Notes

[2026-11-23T01:14:45Z · 1fd--code] Verified stale audit path fix: ./.venv/bin/pytest -q -p no:cacheprovider tests/test_project_display_presentation_audit.py passed. Repository gate  succeeded (ToolRun 96fc8bf11ae07cf8b8ec120329c45d75).

[2026-11-23T01:14:57Z · 1fd--code] Verified stale audit path fix: ./.venv/bin/pytest -q -p no:cacheprovider tests/test_project_display_presentation_audit.py passed. Repository gate sase tool run check succeeded (ToolRun 96fc8bf11ae07cf8b8ec120329c45d75).

## +1 Evidence

> **+1** by `sase-1ux.land` · 2026-11-22 15:41:31 EST
> **Observed since:** 2026-11-22 15:25:13 EST
>
> Independent reproduction by the sase-1ux land agent at HEAD 1d4f456f41 (direct pytest): test_project_metadata_loaders_stay_at_reviewed_tui_worker_boundaries fails with unexpected=[] and missing=[('src/sase/axe/lumberjack.py', '_run_tick', 'refresh_project_display_snapshot')]. Also reported by epic sase-1ux phases sase-1ux.3 (note #1), sase-1ux.4 (note #2), and sase-1ux.5 (note #1) as a clean-base failure not caused by that epic.

## References

- file:explicit:fb3b0893a0450548d6578545

## Lineage

```mermaid
flowchart TD
    n0["sase-1uz: Project metadata audit still expects the pre-split lumberjack refresh site [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ux.4][1] | Check if project-display audit failure already has an owner | 1 |
| read-by | [agent:sase-1ux.land][2] | Check follow-up bead status proposed by sase-1ux.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ux.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md

<!-- sase:referenced-by:end -->
