# Bead: sase-1l7 — test\_ctrl\_t\_before\_reveal\_reveals\_without\_inserting inserts the peeked word under Full CI

[Bead Pages](../README.md) / sase-1l7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1kx.5.3.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.5.3.3.land.md) · **Size:** large
**Created:** 2026-10-15 05:43:16 EDT · **Closed:** 2026-10-19 08:39:34 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1g8][1] | Both cover next-word peek timing, but this is premature insertion before reveal rather than failed midword visibility; root equivalence is unproved. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g8/README.md

<!-- sase:links:end -->

## Description

Discovered independently by the lander for sase-1kx.5.3.3 while reviewing publication phase sase-1kx.5.3.3.2 note #2. Both observed CI runs used be73b6021ac29d8fcad2cb897192bc6455a47e2b, with no source change between fail and pass. The epic changes nine other visual fixture files, not this node or its implementation.

Full CI 38683274240, Python 3.14 job 116275103637 failed at line 198: after pending=True and ctrl+t, text became Can you help me review the plan instead of staying Can you help me the plan. The later same-SHA Python 3.14 job 116305071922 in Full CI 38698824253 succeeded. This node is distinct from sase-1g8 midword completion; the same root is not established.

Observed pair: 1 failure / 1 pass in full parallel CI. No isolated serial reproduction is claimed. Root cause unproven, so size large is intentional.

Preserve reveal-before-insert semantics. Reproduce the boundary between the delayed reveal timer and dispatch of ctrl+t using controlled scheduling, then fix the proven test or product race without sleeps, longer waits, skip/xfail, or weakening the text assertion.

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_next_word_peek.py::test_ctrl_t_before_reveal_reveals_without_inserting`
- **Repro:** `Full CI full.yml on master (parallel lane)`

Discovered independently by the lander for sase-1kx.5.3.3 while reviewing publication phase sase-1kx.5.3.3.2 note #2. Both observed CI runs used be73b6021ac29d8fcad2cb897192bc6455a47e2b, with no source change between fail and pass. The epic changes nine other visual fixture files, not this node or its implementation.

Full CI 38683274240, Python 3.14 job 116275103637 failed at line 198: after pending=True and ctrl+t, text became Can you help me review the plan instead of staying Can you help me the plan. The later same-SHA Python 3.14 job 116305071922 in Full CI 38698824253 succeeded. This node is distinct from sase-1g8 midword completion; the same root is not established.

Observed pair: 1 failure / 1 pass in full parallel CI. No isolated serial reproduction is claimed. Root cause unproven, so size large is intentional.

Preserve reveal-before-insert semantics. Reproduce the boundary between the delayed reveal timer and dispatch of ctrl+t using controlled scheduling, then fix the proven test or product race without sleeps, longer waits, skip/xfail, or weakening the text assertion.

## Notes

[2026-10-19T12:39:34Z · sase-1mk.9.7.land] Fixed by phase sase-1mk.7; 25 -n 8 stress runs were stable with 106 tests per iteration. Release Full CI 39229885153 and Master Gate 39237716543 passed. Evidence: file:explicit:588c932adae1aadce88ef449.

## +1 Evidence

> **+1** by `sase-1lh.land` · 2026-10-16 16:26:43 EDT
> **Observed since:** 2026-10-16 16:00:47 EDT
>
> Reported by phase sase-1lh.3 (epic sase-1lh), triaged by the sase-1lh lander: tests/ace/tui/widgets/test_next_word_peek.py::test_ctrl_t_before_reveal_reveals_without_inserting failed (assert False is True) in local ToolRun ba2799f197dadd82605f4c5078f1f35b (sase tool run check, scoped lane, 2026-10-16) on a tree whose diff only touched the visual-maintenance harness; independent of the Full CI observations already recorded.

## References

- file:explicit:9dbb8a7a761400203c1c56f0

## Lineage

```mermaid
flowchart TD
    n0["sase-1l7: test_ctrl_t_before_reveal_reveals_without_inserting inserts the peeked word under Full CI [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1kx.5.3.3.3.1--2][1] | Check whether timeband_many-versions missing-chrome drift is already tracked | 1 |
| read-by | [agent:sase-1mk.7][2] | Need flake evidence and prior attempts for gate-pilots phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.5.3.3.3.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.7/README.md

<!-- sase:referenced-by:end -->
