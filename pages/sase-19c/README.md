# Bead: sase-19c — test\_inline\_caller\_group\_sigkill\_leaves\_no\_survivors flakes under the full just check lane, passes in isolation

[Bead Pages](../README.md) / sase-19c

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17m.5.1.6.5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17m.5.1.6.5.land.md) · **Size:** large
**Created:** 2026-09-25 12:08:11 EDT · **Closed:** 2026-10-26 13:58:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16b][1] | regression test for the closed inline caller-group SIGKILL orphan bug; this report is a full-lane flake of that guard, not a reopen of the product defect |
| related | [bead:sase-1p2][2] | Historical wrapper tests overlap, but closed task captured SQLite busy rather than child-alive assertion |
| related | [bead:sase-ct][3] | retired umbrella for full-parallel/pass-isolation flakes; close reason forbids +1 and routes this shape to a node-specific task |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16b/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1p2/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-17m.5.1.6.5.1 (PROPOSED FOLLOW-UP #1) while landing the retry-session visual repair. Details are in the flake report below.

---

\## Flake report

- **Test:** `tests/tool/test_wrapper_fidelity.py::test_inline_caller_group_sigkill_leaves_no_survivors`
- **Repro:** `just check`

On 2026-09-25, sase-17m.5.1.6.5.1 ran just check and the full suite reported 47365 passed with 3 load-flaky failures. This node was one of them. The same node then passed in isolation on that unchanged tree. Fail rate was not measured; no serial root-cause repro was attempted. The change under verification was a retry-session visual query/golden repair and cannot touch tool-run process groups.

This node is the regression test added for closed bug sase-16b (inline caller-group SIGKILL must take the child tree with PR_SET_PDEATHSIG). The product fix stays closed; this is a full-lane timing flake of that guard.

Do not +1 retired umbrella sase-ct. Re-measure with just test-contention.

## Notes

[2026-10-26T17:58:16Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): DUPLICATE of sase-18t. All 11 signature-captured failures (10-02..10-12) are 'RuntimeError: tool run store is busy: database is locked', the ToolRun store busy-timeout mechanism tracked by sase-18t.

## +1 Evidence

> **+1** by `1p.f0` · 2026-09-25 13:24:09 EDT
> **Observed since:** 2026-09-25 11:48:05 EDT
>
> Independently failed in a diff-scoped 'just test-scoped' run (47440 passed, 6 failed, 33 min, heavily loaded host, run on 2026-09-25 in sase_16 with an unrelated deck-picker TUI diff) and passed on isolated rerun on both a clean tree and the modified tree.

> **+1** by `sase-1jm.3.1.land` · 2026-10-11 19:09:08 EDT
> **Observed since:** 2026-10-11 18:38:32 EDT
>
> Observed by sase-1jm.3.1.6 (phase of epic sase-1jm.3.1) in sase tool run check 9c43d3572ffccbeefcc15c66b36b8aa6 on 2026-10-11 (host load1 ~30): tests/tool/test_wrapper_fidelity.py::test_inline_caller_group_sigkill_leaves_no_survivors FAILED in the scoped lane and passed on immediate re-run; the phase touched no sase tool code. Relayed by the sase-1jm.3.1 land agent.

> **+1** by `sase-1jy.land` · 2026-10-11 19:11:10 EDT
> **Observed since:** 2026-10-11 18:48:30 EDT
>
> Landing epic sase-1jy (proposed by sase-1jy.1 note #1): check ToolRun 499ceae75be0a0092bc77b4f93a5c4bb on 2026-10-11 failed this node (triaged NEW) and the sibling ::test_owner_child_shares_wrapper_group_and_group_kill_leaves_no_survivors (triaged FLAKY) under host load; tests/tool/test_wrapper_fidelity.py passed in full on master d289b664a6 in my rerun. sase-1jy does not touch tool-run process groups.

## Lineage

```mermaid
flowchart TD
    n0["sase-19c: test_inline_caller_group_sigkill_leaves_no_survivors flakes under the full just check lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jy.land][1] | Need the candidate report for wrapper fidelity flake | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md

<!-- sase:referenced-by:end -->
