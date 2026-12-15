# Bead: sase-zz — Remote stop rejected for a missing lifecycle.stop capability is journaled as acceptance\_uncertain and never settles

[Bead Pages](../README.md) / sase-zz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.claude-code-interactive](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.claude-code-interactive/README.md) · **Size:** large
**Created:** 2026-09-12 14:41:26 EDT

## Previously Closed

> ↺ Closed 2026-09-20T19:58:44Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-09-27T08:58:58Z by a +1 from @sase-1aq.10.7.5.7.land

## Description

Athena's `~/.sase/fleet/dispatch_mutation_intents.json` held 69 remote `stop`
intents against apollo, created 2026-09-09 through 2026-09-11. Every one has
`status: acceptance_uncertain` and `error: "missing lifecycle capability
lifecycle.stop"`.

A missing capability is a definitive rejection, not an uncertain acceptance.
The mutation submit path in `src/sase/dispatch/mutations.py` marks the intent
`acceptance_uncertain` before calling `mutate_sync` and keeps that status when
the call raises `FederationWorkerResponseError`, so the rejection is journaled
as uncertain and never settles.

The targeted rows were remote agents the owner no longer treated as running:
dead or presentation-terminal rows that the gateway serves without lifecycle
capabilities. About 50 of the intents were created within four seconds on
2026-09-10 17:09Z, which points at a batch stop path that submits without
checking the row's advertised capabilities (compare
`remote_capability_enabled` in
`src/sase/ace/tui/actions/agents/_remote_lifecycle.py`). Confirm which path
submitted them before fixing.

---

\## Bug

- **Location:** `src/sase/dispatch/mutations.py remote mutation submit (acceptance_uncertain kept on FederationWorkerResponseError)`

1. On a controller with an enrolled remote, pick a remote Agents-tab row that
   does not advertise `lifecycle.stop`, for example a dead agent the owner still
   serves as a recent-terminal row, and submit a remote stop from ACE.
2. Inspect `~/.sase/fleet/dispatch_mutation_intents.json`: the new record has
   `status: acceptance_uncertain` with `error: "missing lifecycle capability
   lifecycle.stop"` instead of a settled rejection.
3. Evidence on athena (2026-09-12):
   `jq -r '.records[] | "\(.status)\t\(.error)"' ~/.sase/fleet/dispatch_mutation_intents.json | sort | uniq -c`
   prints `69 acceptance_uncertain	missing lifecycle capability lifecycle.stop`.


A user trying to stop a remote row that cannot be stopped gets no definitive
"not running, cannot stop" outcome. The intent stays uncertain forever, the row
stays visible, and repeated attempts pile up stale journal records: 69 on athena
while trying to clear two phantom Apollo agents.

## +1 Evidence

> **+1** by `sase-1aq.10.7.5.7.land` · 2026-09-27 04:58:58 EDT
> **Observed since:** 2026-09-27 04:54:03 EDT
>
> Reproduced live 2026-09-27 on matched build sase 48c3e0ddc + sase-core b57cd21 by phase sase-1aq.10.7.5.7.3 (receipt_live_proof, its PROPOSED FOLLOW-UP #2): gateway precondition refusals — stale row_revision ('fleet resource is stale') and a duplicate stop on a killed row (403 missing lifecycle.stop) — surface on the Athena controller as outcome uncertain after the full acceptance-window retry instead of a terminal refusal. Safe (journaled under the same key, never replayed under a new key) but slow and never settles. Evidence §2/§5.
>
> **References:** file:explicit:1b071b131efc527dce16b7a1

## References

- file:explicit:1b071b131efc527dce16b7a1

## Lineage

```mermaid
flowchart TD
    n0["sase-zz: Remote stop rejected for a missing lifecycle.stop capability is journaled as acceptance_uncertain and never settles [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.46.final][1] | Check fleet reliability bead status for research.46 consolidation | 1 |
| read-by | [agent:research.46.grk][2] | Need existing remote Agents-tab parity scope, remaining fleet gaps, and resource-related beads before recommending MacBook TUI driver design | 1 |
| read-by | [agent:research.6j.grk][3] | Need remaining candidate details after stale-CI filtering | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md

<!-- sase:referenced-by:end -->
