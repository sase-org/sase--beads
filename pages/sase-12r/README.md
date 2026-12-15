# Bead: sase-12r — sase monitor start handoff is silently lost when the provider turn ends mid-start

[Bead Pages](../README.md) / sase-12r

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.5.final` · **Size:** large
**Created:** 2026-09-18 08:23:46 EDT · **Closed:** 2026-10-26 13:48:17 EDT

## Description

On a host where 'sase monitor start' takes >20s (athena: 23-68s measured on ~40 overnight starts), codex hands control back while the command is in flight, the model ends its turn per the sase_monitor skill wording, and the provider exit kills the start before the supervisor acknowledges. No monitor record or pending marker exists (intent is persisted only after ack via persist_monitor_start_intent_after_ack), the sase-11t gate-intent guard is not used by the monitor module, and the codex turn-integrity check (_CodexTurnIntegrityState.integrity_error) passes any non-empty final message. The declaration-recovery turn then records the run as a clean success. Observed twice overnight 2026-09-17: sase-11y.2.1.5.land (23:26 EDT) and sase-11l.5.1.land--1 (03:19 EDT), both land continuations whose job was to close parent epics; both needed manual intervention (03:16, 06:18). Fix direction: write a .sase_handoff_intent.monitor file with full argv as the first action; runner replays an unconsumed intent or fails the run HandoffLost; treat any pending handoff command at turn end as an integrity failure; reword the skill to forbid ending the turn mid-start.

---

\## Bug

- **Location:** `src/sase/monitor/start.py (persist_monitor_start_intent_after_ack); src/sase/llm_provider/_subprocess_codex.py integrity_error`

Run a codex agent that invokes 'sase monitor start' on a slow-start host (athena) and ends its turn within ~20s of the call yielding; the start dies pre-ack, no monitor exists, and the run is reported completed

Land continuations that close parent epics vanish silently; epics stall for hours until a human notices (2 of ~40 athena monitor starts lost in one night, ~7h of combined epic delay)

## Notes

[2026-10-26T17:48:17Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Epic sase-18e (2026-09-24) implemented this fix direction. 6a9bac885f recovers stranded handoff commands in codex and rewords the sase_monitor skill. c9da1f1647 makes in-agent monitor start fast and prints a line before slow work. db337969b9 adds src/sase/agent/handoff_inflight.py: an in-flight marker written before slow work, after which the runner either adopts the handoff or records handoff_aborted and notifies.

## References

- file:explicit:1eb45f0014c7519cc6731e74

## Lineage

```mermaid
flowchart TD
    n0["sase-12r: sase monitor start handoff is silently lost when the provider turn ends mid-start [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0q8][1] | Muse background-wait research: check status of related wait/monitor beads | 1 |
| read-by | [agent:research.0m.cld][2] | Check whether the monitor follow-up %auto gap bead is still open for absorption into the truthful-%auto epic | 1 |
| read-by | [agent:research.0m.final][3] | Check status of precedent/related epics and beads that collide with %auto epic sequencing | 1 |
| read-by | [agent:sase-17p.land][4] | Land sase-17p: check status of bead related to the epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0q8/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17p.land/README.md

<!-- sase:referenced-by:end -->
