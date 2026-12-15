# Bead: sase-1el — Bead-assigned phase agents cannot hand off: gate-turn creation fails with missing\_gate\_turn\_row and sase monitor start fails with NameCollisionError

[Bead Pages](../README.md) / sase-1el

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1e3.land` · **Size:** large
**Created:** 2026-10-01 19:30:04 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-12v][1] | Same NameCollisionError class on a successor launch for a reserved agent name |
| related | [bead:sase-161][2] | Scope of the missing_gate_turn_row guard that refused the agent's gate-turn creation |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-12v/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-161/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1e3.11 (release phase, PROPOSED FOLLOW-UP #6, plus note #5); triaged by the sase-1e3 land agent on 2026-10-01. Not caused by sase-1e3, which made no sase changes.

On 2026-10-01 around 18:18 EDT, agent sase-1e3.11 was a bead-assigned phase agent launched by `sase bead work sase-1e3`, running from a sase workspace on apollo. It needed a merge gate followed by a continuation. Both handoff mechanisms failed:

1. Gate-turn creation (a `/sase_gate` with a continuation turn) failed with `missing_gate_turn_row`. The agent fell back to a durable non-turn custom gate (custom-fbaf45ea-6d5d-414e-8841-143538e37a39, panel `releases`), so no continuation agent was attached.
2. `sase monitor start` (the gate-wait monitor follow-up) failed with `NameCollisionError` for the bead-assigned agent lane. The agent name `sase-1e3.11` appears to collide with the monitor's successor name.

Result: the phase could not hand off. Nothing verified the publish runs or PyPI after the merge, and the gap surfaced only in the next phase. The root cause is undiagnosed: the agent's transcript summary records only the error class names.

Related, possibly the same root cause:
- sase-12v: a waiter fails with NameCollisionError at wake.
- sase-161: the missing_gate_turn_row guard scope.

Investigate the following:
- Whether `create_gate_turn` or the gate-turn transaction refuses agent-originated turn blocks for bead-assigned agents.
- Whether monitor/gate successor naming reuses the reserved bead-assigned agent name.

Reproduce with a phase agent launched through `sase bead work <epic>` that runs `/sase_gate` with a turn block, then `/sase_monitor`.

---

\## Bug

- **Location:** `gate-turn creation path (sase.gate_turn.transaction.create_gate_turn / notification_gates validation missing_gate_turn_row) and sase monitor start successor naming for bead-assigned agent names`

From a phase agent launched by 'sase bead work <epic>' (agent name = phase bead id), run /sase_gate with a continuation turn -> missing_gate_turn_row; then /sase_monitor start -> NameCollisionError (observed by sase-1e3.11 on apollo 2026-10-01 ~18:18 EDT)

Epic phase agents that need a human gate or a long wait cannot continue mechanically; follow-up verification is dropped and the phase closes with unverified work

## Notes

[2026-10-25T18:01:03Z · 148--code] Root cause is _handle_gate_create in src/sase/main/gate_handler.py dispatching only on a dict shell block, so canonical turn blocks and --turn/--next* flags fell through to create_gate and hit missing_gate_turn_row; fixed to normalize via normalize_gate_spec_block and dispatch on any non-None turn with CLI regression tests in tests/gate_turn/test_gate_create_cli_turn.py (lands with this commit), using the legacy shell key as the workaround on older installs. The sase monitor start NameCollisionError half remains open and undiagnosed.

## +1 Evidence

> **+1** by `bob-cli-an.6.6.6.5.6.5.5.6.6.6.land` · 2026-10-26 08:19:31 EDT
> **Observed since:** 2026-10-26 08:02:27 EDT
>
> Corroboration from bob-cli phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.1 (PROPOSED FOLLOW-UP note #3, 2026-10-25 12:03 EDT), routed by the batch-11 lander: on athena with sase 0.18.0+135.gabe1bd456 every 'sase gate create --turn' failed with missing_gate_turn_row, including a minimal two-option probe, while non-turn gates succeeded. Impact: the phase fell back to a non-turn gate whose approval had no follow-up agent; the later legacy 'shell'-block workaround from this bead's note #1 created a working gate turn (continuation_mode=gate_turn) on 2026-10-26.

## Lineage

```mermaid
flowchart TD
    n0["sase-1el: Bead-assigned phase agents cannot hand off: gate-turn creation fails with missing_gate_turn_row and sase monitor start fails with NameCollisionError [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:148--code][1] | Need root-cause note context for gate_handler fix per approved plan | 2 |
| read-by | [agent:research.3a.gem][2] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:research.3a.grk][3] | Need remaining candidate details, umbrella j0 state, leftover 1i5.9 release phase, and 1qu leftover from j7 | 2 |
| read-by | [agent:research.4a.gem][4] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:research.6j.cdx][5] | Check high-impact bug evidence, current status, and reproduction before ranking | 1 |
| read-by | [agent:research.6j.cld][6] | Final detail check for top-ranked bug beads | 2 |
| read-by | [agent:research.6j.grk][7] | Need lifecycle, install, and recovery bug evidence for ranking | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.148.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md

<!-- sase:referenced-by:end -->
