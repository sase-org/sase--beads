# Bead: sase-1zd — Triage owner-candidate lookup times out under check load, so known flakes are labeled NEW with no owner

[Bead Pages](../README.md) / sase-1zd

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6x.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6x.cld/README.md) · **Size:** medium
**Created:** 2026-12-16 09:00:54 EST

## Description

Found while ranking task beads by impact for a research swarm (research.6x.cld, 2026-12-16).

`sase tool run` failure triage gathers four optional inputs in sequence inside
`_TRIAGE_BUDGET_SECONDS = 5.0`, each capped at `_TRIAGE_GATHERER_SECONDS = 1.0`
(`src/sase/tool/executor_triage.py:36-37`, `_gather_triage`). The owner-candidate
gatherer (`gather_owner_candidates` -> Rust `bead_triage_owner_candidates`) runs last.
On a quiet athena host it takes 0.47-0.63 s (3 timed calls, 346 candidates). Under the
loaded check lanes where flakes actually fire (load avg 20-119 in recent bead
evidence), it overruns the 1.0 s cap. Triage then records `DIAG triage owner
candidates timed out`, and every failure in the run is classified NEW with no owner,
even when an exact-node flake bead exists.

Measured: 13 of the last 60 failed `check` ToolRuns on athena carried the
`triage owner candidates timed out` diagnostic, and 42 of those 60 ended with
`VERDICT new_failures`. Example: ToolRun 4bbbe28ee1789d326740b5e522071d58 lists
sase-1v2's node (`test_refresh_warmup_gc`) and sase-1vm's node
(`test_service_host_registry`) as `NEW ... no owner`. `sase tool failures -d 10`
shows both groups as `new` with empty owners, although both beads name the exact node.

This multiplies the cost of every known flake: each agent that hits one must stop,
search beads, and decide ownership by hand (sase-1v2 alone has ~26 audited "is this
mine?" reads). It also defeats the KNOWN/FLAKY continue-past behavior.

Fix direction (pick one, or combine): give the owner-candidate gatherer its own
reserved slice instead of the leftover of a serial budget; run the gatherers
concurrently; or prefetch or cache the candidate projection before the test stage, when
the host is quieter (the projection changes only when beads change). Keep triage
bounded, and add a test that a slow earlier gatherer cannot starve owner matching.

---

\## Bug

- **Location:** `src/sase/tool/executor_triage.py (_TRIAGE_BUDGET_SECONDS, _TRIAGE_GATHERER_SECONDS, _gather_triage 'owner candidates')`

Run `sase tool run check` on a loaded host until a known flake (e.g. sase-1v2's node) fails, then `sase tool show <run>`: the triage table shows `NEW ... no owner` plus `DIAG triage owner candidates timed out`. Directly: time `sase.tool.triage_inputs.gather_owner_candidates(<repo root>)` (0.47-0.63 s idle) against the 1.0 s `_TRIAGE_GATHERER_SECONDS` cap under load.


Known flakes (sase-1v2, sase-1vm, ...) surface as NEW/unowned in about 22% of failed checks, forcing manual ownership triage and defeating KNOWN/FLAKY continue-past.

## Lineage

```mermaid
flowchart TD
    n0["sase-1zd: Triage owner-candidate lookup times out under check load, so known flakes are labeled NEW with no owner [open]"]
```
