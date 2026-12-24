# Bead: sase-24o — test\_an\_interrupt\_starts\_one\_follow\_up\[when noted\] fails when the monitor settles before the note is pushed

[Bead Pages](../README.md) / sase-24o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.land/README.md) · **Size:** medium
**Created:** 2026-12-24 13:18:45 EST

## Description

Found by phase sase-249.1.3.1.4 (note 4) in its conflict gate, and seen again in the Master Gate. Not caused by epic sase-249.1.3.1: it is reproducible on code the epic does not touch.

**Cause:** the test lets the command finish as soon as `note_is_saved` finds the note in the person's own clone. That is before the note is pushed. If the monitor settles first, the follow-up reads the shared store without the note, and its prompt has no BEAD CHANGED block.

**Suggested fix:** wait until the shared store has the note, then release the command. Also decide whether a real follow-up that starts in that window should lead with the note. Today it does not, so an agent can start without seeing the note that was meant for it.

---

\## Flake report

- **Test:** `tests/fakey/test_bead_change_e2e.py::test_an_interrupt_starts_one_follow_up_however_the_command_ends[when noted]
`
- **Repro:** ``

`prompt.index(HEADING)` raises "ValueError: substring not found" at line 249.

- Failed in tool run 6dfbfec924ed5e9fbfe7c63151df420e and in Master Gate run 51623293809, shard 1, on 37a0cc6092.
- Passed 40 of 40 reruns by the phase without a delay, and again on 7ea9854cdf.
- Forced: a 10 s sleep before the push that carries the note, in src/sase/bead/_sync_worker_run.py, fails 2 of 2 times on clean fca90e5a91.

## Lineage

```mermaid
flowchart TD
    n0["sase-24o: test_an_interrupt_starts_one_follow_up[when noted] fails when the monitor settles before the note is pushed [open]"]
```
