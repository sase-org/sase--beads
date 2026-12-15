# Bead: sase-1vx — test\_countdown\_tick\_repaint\_leaves\_no\_strip\_or\_fifocache\_garbage finds 74 Strip / 518 FIFOCache garbage under the loaded full lane, passes isolated

[Bead Pages](../README.md) / sase-1vx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1vn.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vn.4.1.land/README.md) · **Size:** large
**Created:** 2026-11-28 02:20:37 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1v2][1] | sase-1v2 evidence suggests the Textual thread-worker active_worker context pin may also explain this node's SAVEALL Strip/FIFOCache residue (unproven) |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1v2/README.md

<!-- sase:links:end -->

## Description

Countdown-tick GC flake found by the sase-1vn.4.1 land agent. See the flake report below.

---

\## Flake report

- **Test:** `tests/ace/tui/test_countdown_tick_gc.py::test_countdown_tick_repaint_leaves_no_strip_or_fifocache_garbage`
- **Repro:** `sase tool run check (scoped lane escalated to full suite under load); serial: .venv/bin/python -m pytest tests/ace/tui/test_countdown_tick_gc.py::test_countdown_tick_repaint_leaves_no_strip_or_fifocache_garbage`

Found by the sase-1vn.4.1 land agent during `sase tool run check` abc537ee968537f8f05a7176a3b27344 (2026-11-28). The scoped lane escalated to the full suite: 63,959 passed, 1 failed. The tree was master a5fde6cd11 plus the landing's recovery-submission symbol cleanup and epic_liveness test additions, and that diff touches no TUI code. The test file is unchanged since cdad9024a9 (2026-11-21).

Failure at tests/ace/tui/test_countdown_tick_gc.py:90:

    assert counts.get(_STRIP, 0) == 0
    AssertionError: assert 74 == 0
    Counter({'rich.segment.Segment': 522, 'textual.cache.FIFOCache': 518, 'builtins.dict': 518, 'builtins.list': 148, 'builtins.tuple': 74, 'textual.strip.Strip': 74})

Three serial isolated reruns on the same tree passed (about 4.4 s each). Observed fail rate: 1 of 4 runs, only in the loaded full parallel lane; it did not reproduce serially.

Possibly related (unproven): the sase-1v2 evidence notes that the Textual thread-worker `active_worker` context var can pin finished-worker cycles in a pooled asyncio executor thread until a later worker overwrites it. That would let cross-test garbage appear under SAVEALL, and the note names this test's Strip/FIFOCache failures as a possible case of the same mechanism.

## Notes

[2026-12-04T13:10:54Z · sase-1wi.land] FOLLOW-UP TRIAGE from sase-1wi.2 note #1: the phase reported tests/ace/tui/test_countdown_tick_gc.py failing under the loaded just check lane (64299 passed, 2 GC failures), then passing in isolation on the unchanged tree. This is the existing exact-node countdown GC flake. No duplicate task or +1: this lander is recording the proposing phase evidence, not claiming an independent reproduction.

[2026-12-12T08:46:00Z · sase-1x4.land] FOLLOW-UP TRIAGE from sase-1x4.6 note #1: the phase's first full xdist run hit 74 Strip / 518 FIFOCache garbage on this exact node; an isolated rerun and the final full check passed. Existing exact-node flake; no new task and no +1 because the sase-1x4 land agent has not independently reproduced it.

[2026-12-12T08:46:18Z · sase-1x4.land] FOLLOW-UP TRIAGE from sase-1x4.6 note #1: the phase's first full xdist run hit 74 Strip / 518 FIFOCache garbage on this exact node; an isolated rerun and the final full check passed. Existing exact-node flake; no new task and no +1 because the sase-1x4 land agent has not independently reproduced it.

[2026-12-12T13:39:24Z · sase-1x4.11.land] FOLLOW-UP TRIAGE from sase-1x4.11.4 note #1: the phase's full check hit this exact countdown GC node once under xdist; the isolated rerun passed. Existing exact-node flake, so no new task, and no +1 because the sase-1x4.11 land agent did not reproduce it.

## Lineage

```mermaid
flowchart TD
    n0["sase-1vx: test_countdown_tick_repaint_leaves_no_strip_or_fifocache_garbage finds 74 Strip / 518 FIFOCache garbage under the loaded full lane, passes isolated [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1x4.11.4][1] | Check whether the full-check countdown test failure is already tracked before recording follow-up | 1 |
| read-by | [agent:sase-1x4.6][2] | Check whether an existing task tracks the unrelated countdown GC failure reported by the full check | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.11.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.6/README.md

<!-- sase:referenced-by:end -->
