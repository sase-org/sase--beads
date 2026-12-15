# Bead: sase-11k — Same-plan %wait on a proc unit resolves at supervisor submission, not terminal proc status

[Bead Pages](../README.md) / sase-11k

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.1z.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1z.final/README.md) · **Size:** medium
**Created:** 2026-09-15 22:04:52 EDT · **Closed:** 2026-12-12 21:47:42 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1xl][1] | Extends settlement-time waits to producers on another machine. |
| related | [bead:sase-1xm][2] | Remaining gaps in the agent settlement lookup that fix shares with external waits. |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xl/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xm/README.md

<!-- sase:links:end -->

## Description

Two spellings of "wait for this proc" have different completion semantics in the typed launch path.

A same-plan logical wait on a proc unit resolves as soon as that unit has any launch outcome: `resolved_wait_outcome` in `sase-core/crates/sase_core/src/agent_launch/admission.rs` (~line 523) returns an outcome for a `WaitTargetWire::Logical` target when `state.phase.outcome()` is `Some`, and `Launched` (set when the proc's supervisor submission succeeds) satisfies it. So `%wait` on a same-plan proc means "proc submitted", not "proc finished".

An external proc wait (`%wait(proc=<id|shell>)`) instead polls the proc record until a terminal proc status via `_resolve_proc_wait` in `src/sase/agent/launch_admission_runtime.py`.

The dependent unit in the same plan can therefore start while the proc it "waited for" is still running, which contradicts both the external-wait semantics and the natural reading of the directive.

Remediation direction (from the reverse-wait-hold-barrier research consolidation): either make same-plan proc waits resolve at terminal proc settlement, or add an explicit satisfaction mode (`Launched` vs `Terminal`) to the wait wire so the two behaviors are distinct and deliberate. Any new reverse-wait/hold feature must key off terminal settlement only and must not inherit this ambiguity.

Found while consolidating research for the proposed `%sink`/`%hold` reverse-wait directive (research repo: `202609/reverse_wait_hold_barrier/reverse_wait_hold_barrier.md`, section 3.6).

---

\## Bug

- **Location:** `sase-core/crates/sase_core/src/agent_launch/admission.rs::resolved_wait_outcome (~:523); contrast src/sase/agent/launch_admission_runtime.py::_resolve_proc_wait`

Submit one typed launch plan with a %proc unit plus an agent unit that %waits on it (logical wait). Observe the agent unit becomes eligible as soon as the proc reaches the Launched admission phase (supervisor submission), while the proc is still running; an external %wait(proc=<id>) on the same proc from another launch blocks until terminal status.

Same-plan sequencing after a proc silently races the proc instead of following it; any feature built on logical waits (e.g. the proposed %hold reverse-wait barrier) would inherit wrong completion semantics if it reused these edges.

## Notes

[2026-12-13T02:47:42Z · sase-1xe.land] Phase 3, 40490f4b33 and sase-core 10fc781f, plus gap 4 here: same-plan waits resolve at settlement and no longer deadlock with a sibling hold

## +1 Evidence

> **+1** by `research.37.final` · 2026-10-01 14:04:03 EDT
> **Observed since:** 2026-10-01 13:33:58 EDT
>
> Same root cause also affects same-plan AGENT units (research.37.final, code reading only, not reproduced end to end): plan_resolution.rs:89-98 turns %wait:X / %wait(agent=X) on a sibling agent into WaitTargetWire::Logical; admission.rs resolved_wait_outcome (~594-603) satisfies it once X is Eligible/Launched; and agent_unit_dispatch_prompt (admission.rs ~448-515) emits no %wait line, so there is no runtime parking backstop. With typed_launch_units on (it is on athena via SASE_FEATURE_FLAGS), an agent-initiated (LaunchApproval) #research_swarm would likely start its .final lead as soon as researchers launch, with empty wait.artifacts. User TUI/sase run launches of the swarm avoid it only because direct_typed_launch.py:140 keeps prompts without raw %if/%proc on the legacy path. Remediation should cover agent units too (terminal done.json settlement). Analysis: research:202610/research_swarm_improvement_roadmap/research_swarm_improvement_roadmap__final.md
>
> **References:** file:explicit:f294bdeb407fecf0e85534fa

## References

- file:explicit:f294bdeb407fecf0e85534fa

## Lineage

```mermaid
flowchart TD
    n0["sase-11k: Same-plan %wait on a proc unit resolves at supervisor submission, not terminal proc status [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.37.final][1] | Need the proc-unit same-plan wait report as analog for agent units | 2 |
| read-by | [agent:research.6j.cdx][2] | Confirm the final ten ranked bug tasks remain unfinished before publication | 2 |
| read-by | [agent:research.6j.cld][3] | Final detail check for top-ranked bug beads | 1 |
| read-by | [agent:research.9.cld][4] | Understand %proc/tool related open work for %proc->%tool research | 1 |
| read-by | [agent:research.9.final][5] | Verify whether same-plan %proc waits resolve at submit vs settlement | 1 |
| read-by | [agent:sase-1xe.3][6] | Original bug bead for phase sase-1xe.3 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.37.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9.final/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.3/README.md

<!-- sase:referenced-by:end -->
