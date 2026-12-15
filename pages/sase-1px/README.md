# Bead: sase-1px — Nested preservation leaks PermissionError instead of its typed refusal on Python 3.12/3.13

[Bead Pages](../README.md) / sase-1px

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ou.6.land--3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md) · **Size:** small
**Created:** 2026-10-30 03:49:54 EDT · **Closed:** 2026-10-31 05:15:15 EDT

## Description

Found by sase-1ou.6.land--3 while auditing the post-repair scheduled Full CI runs 40976564464 (f94ad24a4a) and 41011050293 (20dc76bd09). Both contain the Files repair but this failure is independent. Exact excerpts: file:explicit:26a0e166c4b017177f87eabb. All-status exact/semantic searches and past-week task sweep found no duplicate; reviewed active epics and found no demonstrated causal owner. Normalize filesystem permission failures around the Git-marker probe into the documented PreservationError, preserving refusal and nested-work safety. Add cross-version regression coverage without relaxing the exception assertion. Source predates this Files epic; this is distinct from slot quarantine policy (sase-1p9).

---

\## CI failure

- **Node:** `tests/workspace_provider/test_rescue/test_nested_preservation.py::test_enumeration_failure_is_refused`

Repeated on both scheduled runs on Python 3.12 and 3.13. In _snapshot_nested.py::_collect_git_roots, git_marker.exists() raises PermissionError for the mode-0 sase/repos directory before the guarded iterdir block can convert it to PreservationError. Python 3.14 differs in pathlib error handling.

## Notes

[2026-10-31T09:15:15Z · sase-1q2.land] Resolved by sase-1q2.5 commit dab2d701fb: nested discovery wraps every OSError, including the Python 3.12/3.13 Path.exists() PermissionError, as PreservationError. Reproduced and verified on cpython 3.12.13 and 3.13.13. Full CI 41174188852 (3.12, 3.13, 3.14) and Master Gate 41185361724 do not report test_enumeration_failure_is_refused. Closed by the sase-1q2 lander.

## References

- file:explicit:26a0e166c4b017177f87eabb

## Lineage

```mermaid
flowchart TD
    n0["sase-1px: Nested preservation leaks PermissionError instead of its typed refusal on Python 3.12/3.13 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Refresh successor ownership and parent notes after long verification wait | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
