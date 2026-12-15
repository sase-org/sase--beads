# Bead: sase-11g — Gate and pipe continuation launches may drop launch-authored %auto/%queue state (same class as the monitor follow-up gap)

[Bead Pages](../README.md) / sase-11g

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0lj](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0lj.md) · **Size:** large
**Created:** 2026-09-15 16:18:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15s][1] | Shared %auto state concern: 11g covers continuation launches dropping launch-authored %auto state, 15s covers the live runner env surviving a TUI toggle-off |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15s/README.md

<!-- sase:links:end -->

## Description

While root-causing why agent sase-116.5.land's tale plan gated despite a `%auto` launch directive (monitor follow-up launches drop the starter's auto-approve state; fix planned separately), I found the same launch-state propagation gap is plausible in the other family-continuation launch paths:

- `src/sase/gate_shell/followup.py` composes branch follow-up prompts with no re-authoring of the creator's `%auto` state and no `%queue` prefix (grep finds neither), unlike `src/sase/monitor/followup.py` which re-authors `%queue` via `queue_launch_prefix` plus `%model`/`%effort` and the frozen VCS prefix.
- `src/sase/main/pipe_handler.py` launches the pipe successor with the agent-authored prompt only; no launch-state directives are mechanically carried.

Per decision `single-turn-agents`, continuation is mechanical, so launch-authored state (`approve` / `auto_approve_plan_action` / `auto_approve_argument`, and for gates also queue admission state) arguably must survive gate and pipe handoffs the same way the monitor path is being fixed. Counterpoint to weigh during the audit: gate follow-up prompts and pipe prompts are authored by the agent per branch, so the author can state `%auto` explicitly; deliberate non-propagation may be correct for one or both paths. The audit should decide the intended semantics per path, fix where the monitor precedent applies, and add tests either way.

---

\## Bug

- **Location:** `src/sase/gate_shell/followup.py, src/sase/main/pipe_handler.py`

Launch an agent with %auto that creates a gate shell (or pipes); when the follow-up/successor shell proposes a plan it gates for manual review. Static evidence: grep '%auto\|queue_launch_prefix' in gate_shell/followup.py and main/pipe_handler.py finds no re-authoring, vs monitor/followup.py which re-authors %queue/%model/%effort.

Launch-authored auto-approval and queue admission state silently vanish across gate and pipe continuations: plans stall on manual approval the author opted out of, and %queue capacity/priority/weight constraints stop binding after the first handoff.

## Notes

[2026-10-08T20:25:48Z · sase-1id.4] In-process plan-chain slice landed under epic sase-1id phase sase-1id.4 (inherit_mode=yes): accepted-plan coder and feedback replanner seed from the predecessor live agent_meta.json, inheriting approve plus auto_approve_argument/auto_approve_plan_action (never "plan"); gate-turn, monitor, pipe, and retry successors unchanged and still E1 scope here.

[2026-10-09T14:57:37Z · sase-1ip.5] %auto half landed in sase-1ip.5 (structural inheritance via autonomy_inherit, auto_launch_prefix deleted, retry rewrites from live record, A restores last profile); %queue half remains open here.

## Lineage

```mermaid
flowchart TD
    n0["sase-11g: Gate and pipe continuation launches may drop launch-authored %auto/%queue state (same class as the monitor follow-up gap) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0ov--code][1] | Check whether dropped-auto-state report duplicates the toggle-off env limitation | 1 |
| read-by | [agent:1l5][2] | Open %auto follow-ups for status report | 1 |
| read-by | [agent:research.0m.cld][3] | Identify existing %auto task beads that the recommended autonomy epics should absorb | 1 |
| read-by | [agent:research.0m.final][4] | Check status/scope of %auto-related task beads to decide which belong in pre-epic tales vs epics | 2 |
| read-by | [agent:research.6j.cld][5] | Evaluating bug task beads for ranked fix list | 2 |
| read-by | [agent:research.6j.grk][6] | Need CI-blocking and correctness bug evidence for ranking | 1 |
| read-by | [agent:sase-1id.4][7] | Need to confirm bead exists before adding inherit_mode landing note | 1 |
| read-by | [agent:sase-1ip.5][8] | Need to note %auto half landed in inherit phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ov.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1l5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1id.4/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ip.5/README.md

<!-- sase:referenced-by:end -->
