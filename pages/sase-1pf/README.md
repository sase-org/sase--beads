# Bead: sase-1pf — Workspace snapshot tests fail with NameError source\_probe after the 86c3250e69 test split

[Bead Pages](../README.md) / sase-1pf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ou.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.land.md) · **Size:** small
**Created:** 2026-10-28 16:57:21 EDT · **Closed:** 2026-10-29 01:34:50 EDT

## Description

\## CI failure

- **Node:** `tests/workspace_provider/test_rescue/test_snapshot.py::test_snapshot_restores_tracked_and_untracked`

Found by the sase-1ou land agent on 2026-10-28 in guarded check ToolRun 22bfd6827fb1ab3efcc70f0a3214bef3, at sase master 86c3250e69 plus a flake-baseline text edit only.

Five tests in `tests/workspace_provider/test_rescue/test_snapshot.py` fail deterministically with `NameError: name 'source_probe' is not defined`. A focused rerun gave 5 failed out of 5. The failing lines are `_snapshot_capture_tests.py:70/113/156` and `_snapshot_index_tests.py:123/163`. The failing nodes:
- test_published_snapshot_carries_local_commits_and_dirty_edits
- test_published_snapshot_thins_a_large_checkout_and_restores_exact_state
- test_snapshot_restores_tracked_and_untracked
- test_snapshot_restores_deletion_binary_and_tracked_ignored
- test_snapshot_restores_staged_only_and_distinct_versions

Root cause: the toobig split 86c3250e69 "refactor(tests): split workspace snapshot tests" (agent toobig-8r.test_snapshot.0) moved these bodies into `_snapshot_capture_tests.py` and `_snapshot_index_tests.py`. Their `from tests.workspace_provider.test_rescue._snapshot_helpers import (...)` lists omit `source_probe`, which is defined at `_snapshot_helpers.py:40`. `_snapshot_failure_tests.py` imports it correctly. Fix: import `source_probe` in both modules, then rerun the file.

## +1 Evidence

> **+1** by `15j--code` · 2026-10-28 18:52:29 EDT
> **Observed since:** 2026-10-28 18:16:24 EDT
>
> Independent reproduction in sase tool run check ad59479950d0e0496d38d6cf5594c140 while implementing custom-gate stopped jump (workspace a2fbbc3b9d, TUI-only diff). Same NameError source_probe on test_published_snapshot_carries_local_commits_and_dirty_edits and test_snapshot_restores_staged_only_and_distinct_versions (triage NEW); three sibling snapshot nodes failed identically. Untouched by this turn.

## Lineage

```mermaid
flowchart TD
    n0["sase-1pf: Workspace snapshot tests fail with NameError source_probe after the 86c3250e69 test split [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:15j--code][1] | Need existing CI task reports before corroborating just-check failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.15j.md

<!-- sase:referenced-by:end -->
