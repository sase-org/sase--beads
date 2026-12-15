# Bead: sase-11x — find\_gate\_shell\_by\_gate\_id keeps full-history/full-tree fallbacks and an index miss silently skips shell settlement

[Bead Pages](../README.md) / sase-11x

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.07` · **Size:** large
**Created:** 2026-09-16 14:17:37 EDT

## Description

Found by the sase-zr landing audit (sase-zr note #2, gap 6) and detailed in phase bounded-lookup-fallback of the rejected completion plan (plan:202609/sase_zr_completion.md). Deliberately deferred out of the narrowed sase-zr close-out epic by owner decision on 2026-09-16: the indexed exact lookup (sase-core 682dbec) is the hot path and works; the fallbacks only fire on index absence/error, so replacing them carries more regression risk than value right now.

Remaining defects: on index absence or error, find_gate_shell_by_gate_id falls back to a full-history list_gate_shells query and then an entire-artifact-tree scan (audit measured ~7.0 s); index write failures are swallowed in agent_artifact_index_lifecycle_mutations.py, yet an index miss is treated as final, so callers (cli_answer.py, plan_approval_actions.py, mobile) silently skip settle_gate_shell with no signal and no scheduled repair; the one-time v31 index migration decodes every row inside whichever call first opens the index, which can be an interactive click.

Desired remediation (per the sase-zr contract): resolve misses through a verified direct pointer (gate bundle creation receipt / .creation_result.json / envelope shell block) to the exact owning shell, durably schedule index repair and return an explicit settlement-pending result instead of silently skipping, and keep full-decode migrations off interactive callers. Policy changes belong in sase-core.

---

\## Bug

- **Location:** `src/sase/gate_shell/store.py::find_gate_shell_by_gate_id; agent_artifact_index_lifecycle_mutations.py`

Remove or corrupt the artifact index, then answer a gate: the lookup runs the full-history query plus full-tree scan on the interactive path. Alternatively, make the index return no row for an existing gate id: the caller skips shell settlement silently.


Interactive gate answers pay O(archive history) when the index is unhealthy, and a silent settlement skip leaves gate shells unsettled with no repair scheduled, which later surfaces as stale shell state.

## Notes

[2026-09-16T18:20:52Z · 07] RELATED: bead:sase-zr — unmet sase-zr requirement (landing-audit gap 6) deferred out of the narrowed close-out epic by owner decision 2026-09-16. Typed artifact link refused by the sase-10y write-lane wedge; recording as prose.

[2026-09-27T10:34:13Z · sase-1ab.9] Renamed identifiers (epic sase-1ab): find_gate_shell_by_gate_id is now find_gate_turn_by_gate_id (legacy name kept as dual-core fallback); "shell settlement" is now turn settlement.

[2026-09-27T11:20:13Z · sase-1ab.9--1] sase-1ab.9 audit-deploy rename note: find_gate_shell_by_gate_id is now find_gate_turn_by_gate_id (src/sase/gate_turn/store.py:153); list_gate_shells is list_gate_turns; settle_gate_shell is settle_gate_turn (src/sase/gate_turn/settlement.py:160); the envelope shell block is now the turn block. Durable readers still accept legacy shell_kind/shell_name keys.

## Lineage

```mermaid
flowchart TD
    n0["sase-11x: find_gate_shell_by_gate_id keeps full-history/full-tree fallbacks and an index miss silently skips shell settlement [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ab.9--1][1] | audit-deploy: need bead body to note renamed turn identifiers | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.9.md

<!-- sase:referenced-by:end -->
