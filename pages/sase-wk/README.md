# Bead: sase-wk — Abort a gated typed-admission launch bundle so ,X can stop un-admitted %if/%proc units

[Bead Pages](../README.md) / sase-wk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.kellys_mbp.sase-w8.land` · **Size:** large
**Created:** 2026-09-04 10:22:14 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-s6][1] | sase-s6 phase 3 built the durable launch admission coordinator whose detached lifetime creates the un-abortable gated-unit window this task closes |
| related | [bead:sase-w8.3][2] | phase bead that proposed this follow-up while implementing the in-flight deferred kill; its code is the first consumer of the abort operation |
| related | [bead:sase-wo][3] | Adjacent kill-UX work: sase-wk hardens ,X kill of un-admitted launch bundles while sase-wo fixes uppercase kill/other mnemonics being unreachable under CSI-u key reporting; both touch how users stop work from the TUI |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-s6/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-w8/sase-w8.3.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wo/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-w8.3 (PROPOSED FOLLOW-UP note #1) while implementing the in-flight deferred kill for epic sase-w8, and filed by that epic's land agent.

`,X` on an in-flight launch records kill intent and, at launch-proc completion, kills every returned `AgentLaunchResult`. When the completion payload carries `admission_complete: false` (a `%if`/`%proc` typed-admission bundle whose coordinator outlives the launch proc), the remaining gated units are still being launched by the detached coordinator; ACE can only warn about them. See `_execute_deferred_kill_for_results` / `apply_deferred_launch_kill_on_completion` in `src/sase/ace/tui/actions/agent_workflow/_kill_last_launch.py` and the `admission_complete` plumbing in `src/sase/ace/tui/actions/agent_workflow/_launch_procs.py`.

Wanted: a sase-core abort-bundle operation plus the binding and ACE wiring that lets the deferred kill cancel un-admitted units instead of warning about them.

---

\## Feature proposal

Add a sase-core operation that aborts an in-flight gated typed-admission launch bundle: given a bundle/admission-coordinator handle, cancel the units that have not been admitted yet and tear the coordinator down, so callers can stop a launch gesture as a unit instead of only killing the agents whose `AgentLaunchResult`s already came back.

Concrete consumer: ACE's `,X` (kill & edit last launched agent, epic sase-w8). When a `%if`/`%proc` prompt goes through typed admission, the launch proc can exit with `admission_complete: false` while a detached coordinator keeps launching the remaining units. `apply_deferred_launch_kill_on_completion` in `src/sase/ace/tui/actions/agent_workflow/_kill_last_launch.py` therefore kills only the returned results and toasts that gated units continue in the background - the undo is incomplete for exactly the prompts that fan out the most.


This is core-backend surface, not TUI presentation: the admission coordinator is durable sase-core state (built by epic sase-s6, phase sase-s6.3), and any frontend - ACE, CLI, a future web UI - would need the same abort semantics. Per the rust_core_backend_boundary rule it must not be reimplemented in this repo, so epic sase-w8's plan explicitly scoped it out of v1 and told phase sase-w8.3 to record it as a proposed follow-up instead. Nothing is currently broken: sase-s6 delivered admission as designed and `,X` behaves as documented within its stated v1 limit.

## Lineage

```mermaid
flowchart TD
    n0["sase-wk: Abort a gated typed-admission launch bundle so ,X can stop un-admitted %if/%proc units [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.9.cld][1] | Understand %proc/tool related open work for %proc->%tool research | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9.cld/README.md

<!-- sase:referenced-by:end -->
