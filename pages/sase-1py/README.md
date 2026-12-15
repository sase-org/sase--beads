# Bead: sase-1py — Agent sync help test assumes the Python 3.13 argparse option format on Python 3.12

[Bead Pages](../README.md) / sase-1py

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ou.6.land--3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md) · **Size:** small
**Created:** 2026-10-30 03:50:08 EDT · **Closed:** 2026-10-31 05:15:06 EDT

## Description

Found by sase-1ou.6.land--3 while auditing the post-repair scheduled Full CI runs 40976564464 (f94ad24a4a) and 41011050293 (20dc76bd09). Both contain the Files repair but this failure is independent. Exact excerpts: file:explicit:26a0e166c4b017177f87eabb. All-status exact/semantic searches and past-week task sweep found no duplicate; reviewed active epics and found no demonstrated causal owner. Verify both option aliases and the intended help semantics without depending on a particular supported Python argparse rendering. Preserve retry-key validation behavior. This test predates the active published-state repair epic; do not conflate it with that repair.

---

\## CI failure

- **Node:** `tests/agents_sync/test_cli.py::test_sync_help_distinguishes_full_cached_and_refresh_modes`

Both scheduled Python 3.12 legs fail the literal assertion "-k, --retry-key" in help_text; Python 3.12 repeats the metavar for the short option, unlike newer argparse. The test remains unchanged in relevant assertion on master.

## Notes

[2026-10-31T09:15:06Z · sase-1q2.land] Resolved by sase-1q2.3 commit 3f9fe9c107: the retry-key help assertion no longer depends on Python-version argparse rendering. Master Gate (Python 3.12) 41185361724 at eec20f6ad5 passes tests/agents_sync. Full CI 41174188852 (3.12, 3.13, 3.14) no longer reports it. Closed by the sase-1q2 lander.

## References

- file:explicit:26a0e166c4b017177f87eabb

## Lineage

```mermaid
flowchart TD
    n0["sase-1py: Agent sync help test assumes the Python 3.13 argparse option format on Python 3.12 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Refresh successor ownership and parent notes after long verification wait | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
