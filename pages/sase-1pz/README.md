# Bead: sase-1pz — Pager navigation teardown fails with pytest 9.2 when undoing forwarded notify patches

[Bead Pages](../README.md) / sase-1pz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ou.6.land--3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md) · **Size:** medium
**Created:** 2026-10-30 03:50:20 EDT · **Closed:** 2026-10-31 05:15:24 EDT

## Description

Found by sase-1ou.6.land--3 while auditing the post-repair scheduled Full CI runs 40976564464 (f94ad24a4a) and 41011050293 (20dc76bd09). Both contain the Files repair but this failure is independent. Exact excerpts: file:explicit:26a0e166c4b017177f87eabb. All-status exact/semantic searches and past-week task sweep found no duplicate; reviewed active epics and found no demonstrated causal owner. Reproduce with pytest9.2.0 and repair the patch target or proxy undo semantics while preserving toast assertions. Do not treat the older pytest focused pass as evidence CI is fixed. Root location: src/sase/pager/_screen_host.py and tests/pager/test_app_navigation.py. This differs from view-release timeout task sase-1ps.

---

\## CI failure

- **Node:** `tests/pager/test_app_navigation.py::test_past_eof_line_clamps_with_information_toast`

Both schedules error on teardown for this node and test_past_eof_end_line_clamps_silently in all three Python jobs: AttributeError: PagerScreen has no attribute notify. CI installs pytest9.2.0; local pytest9.1.1/Textual8.0.1 passes both. The test and PagerScreen source are byte-identical to CI. PagerScreen forwards notify writes to the focused view through __setattr__ but has no matching deletion forwarding; inspect pytest9.2 monkeypatch undo against this proxy.

## Notes

[2026-10-31T09:15:24Z · sase-1q2.land] Resolved by sase-1q2.4 commit e28334c45a (pager notify teardown). Full CI 41146914575 and 41115270935 errored on test_past_eof_* teardown on every Python. Full CI 41174188852 at dd72e6d78a, which contains the fix, reports neither node, and Master Gate 41185361724 at eec20f6ad5 passes them. Closed by the sase-1q2 lander.

## References

- file:explicit:26a0e166c4b017177f87eabb

## Lineage

```mermaid
flowchart TD
    n0["sase-1pz: Pager navigation teardown fails with pytest 9.2 when undoing forwarded notify patches [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Verify current scope and evidence of the five highest-impact unowned recurring CI failures for the required successor plan | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
