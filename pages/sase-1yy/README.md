# Bead: sase-1yy — test\_finalizing\_latch\_suppresses\_staged\_pipe\_then\_continues\_same\_workspace flakes with unresolvable\_successor under full-lane load

[Bead Pages](../README.md) / sase-1yy

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yu.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.4/README.md) · **Size:** large
**Created:** 2026-12-15 17:12:36 EST

## Description

\## Flake report

- **Test:** `tests/fakey/test_agent_hijack_canary.py::test_finalizing_latch_suppresses_staged_pipe_then_continues_same_workspace`
- **Repro:** `sase tool run check (full-lane escalation, 14 xdist workers)`

Observed during a conflict-repair verification run of `sase tool run check` on sase master
@ 3ab60d6086 (the sase-1yu.4 commit-expectation TUI chip rebased onto 8e5c96d5c6). The
scoped lane escalated to the full suite: 66283 passed, 1 failed, 17 skipped (14 xdist
workers, host load1 ~15-24). Tool run `c503a148ca128e5fdcfe3a36ab8c906e` has the full
output (`sase tool show c503a148ca128e5fdcfe3a36ab8c906e -l`).

Failure: the final `recover continue` step returned exit 2 with
`error.code = unresolvable_successor`: "Could not reserve the recovery successor
identity: Agent original session member '0--0' already exists. Use %i(@, session=0) to
allocate the next free suffix." Earlier assertions in the test passed: latch recorded,
done.json outcome `hijacked`, finalizer success, held record at boundary
`staged_adoption` with the suppressed follow-up retained, workspace still pinned.

Rerun of the same node, serially and in isolation on the unchanged tree: 3/3 passed
(about 22-25s each). Fail rate so far: 1 of 4 runs, seen only under full-lane parallel
load. Root cause unknown. The refusal suggests the recovery path's successor-identity
reservation races with, or sees leftover state from, the original session member
`0--0` (for example, the original member's registration still being visible when
recovery allocates the successor). The changes under test touched only the ACE TUI and
the Justfile, so this commit did not cause it.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yy: test_finalizing_latch_suppresses_staged_pipe_then_continues_same_workspace flakes with unresolvable_successor under full-lane load [open]"]
```
