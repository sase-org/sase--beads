# Bead: sase-1ls — test\_mounted\_arrival\_then\_clear\_name\_keeps\_selection loses the selection to message:status in a Master Gate shard, passes on the next SHA and in isolation

[Bead Pages](../README.md) / sase-1ls

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.land.md) · **Size:** large
**Created:** 2026-10-16 16:37:44 EDT · **Closed:** 2026-10-29 01:35:05 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_agent_archive_remaining_proof.py::test_mounted_arrival_then_clear_name_keeps_selection`
- **Repro:** `Master Gate test shard (xdist)`

Master Gate run 38953378752 at docs-only commit 4bd2252f07 (2026-10-16) failed 1 of 7140 in its shard: AssertionError: assert 'u.m@t00' in ('message:status',). The next master SHA ae7f9dc91a went green with no Archive change in between, and the node passed serially on master 97825eee1d. 1 observed failure; root cause unproven.

## +1 Evidence

> **+1** by `sase-1lh.7.5.4.land` · 2026-10-17 00:16:47 EDT
> **Observed since:** 2026-10-17 00:06:42 EDT
>
> Landing sase-1lh.7.5.4 observed the same message:status selection failure in Master Gate 39000343130 test(5), SHA 5ea5fa5452. The exact node passed in the 47-node serial integration batch at 28ced2a125 (test and Archive implementation unchanged since the CI SHA); failure/passing environments differ (CI 3.12, local 3.14). No new task or claim of root-cause resolution.

## References

- file:explicit:5bc92da2e11b343f55822d95

## Lineage

```mermaid
flowchart TD
    n0["sase-1ls: test_mounted_arrival_then_clear_name_keeps_selection loses the selection to message:status in a Master Gate shard, passes on the next SHA and in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1lh.7.5.4.3.1][1] | Need existing archive selection task evidence before choosing the correction | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.7.5.4.3.1/README.md

<!-- sase:referenced-by:end -->
