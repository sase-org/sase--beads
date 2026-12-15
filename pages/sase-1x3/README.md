# Bead: sase-1x3 — Hijack Escalate downgrades unknown-provenance runs (opus@max, Fable) to the first ladder rung

[Bead Pages](../README.md) / sase-1x3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6f.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6f.final/README.md) · **Size:** medium
**Created:** 2026-12-11 20:07:39 EST · **Closed:** 2026-12-12 03:42:51 EST

## Description

Hijack recovery's "Escalate" action can silently downgrade a run whose model has unknown provenance.

`current_rung_index` in sase-core `crates/sase_core/src/agent_hijack/escalation.rs` resolves a run's rung by (1) successor lineage, (2) alias/alias-trail membership in the ladder, (3) highest ladder rung whose candidate set contains the stalled concrete model. A run that matches none of the three returns `None`, and `agent_hijack_escalation_target` maps `None` to `ladder[0]` with kind `escalate` (the `unknown_provenance_goes_to_first_rung` test pins this).

With the shipped ladder `["@large", "@xlarge"]` and shipped alias candidates (`src/sase/llm_provider/models.yml`: large/xlarge list only `claude/opus@high|@xhigh`, `codex/gpt-6.1-sol@xhigh`, `grok/grok-4.7@xhigh`), a run launched as `%model:claude/opus@max` or on `claude/claude-fable-5` is in no candidate list, so it is classified as unknown and "Escalate" targets the first rung — `claude/opus@high`. That is a capability/effort downgrade presented to the user as an escalation.

Root cause: rung lookup is membership-only. It has no effort-dominance rule (same provider/model at equal-or-higher effort should rank at least at that rung) and no way to declare above-ladder models (e.g. Fable) as top-rung.

Found while consolidating research for `~/bob/sase.md#^escalate-stranded-and-qs` (report: research:202612/escalation_floors/escalation_floors__final.md); independently reported by researcher cld and confirmed by direct code reading. Not reproduced live in the TUI. The planned escalation-floors work generalizes this module, so the fix may land there — but the defect affects today's hijack recovery regardless.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/agent_hijack/escalation.rs (current_rung_index -> agent_hijack_escalation_target None branch)`

Build AgentHijackEscalationRequestWire with ladder ["@large","@xlarge"], shipped alias candidates from models.yml, no lineage/alias, and stalled concrete claude/opus@max (or claude/claude-fable-5@xhigh): agent_hijack_escalation_target returns kind=escalate, to_rung=@large, concrete=claude/opus@high — a downgrade. See test unknown_provenance_goes_to_first_rung for the pinned behavior.

Anyone using hijack recovery on a run pinned to an above-ladder model (opus@max, Fable): pressing Escalate silently replaces it with a weaker configuration. Also misclassifies such runs for any future capability-floor checks built on this lookup.

## Notes

[2026-12-12T08:42:51Z · sase-1x4.land] Fixed by epic sase-1x4 phase sase-1x4.1 (rung-policy-core): sase-core 605d28a9 adds the shared capability_rung ranking (max of lineage, alias/trail, same-provider effort dominance, configured top_models) and moves hijack onto it; the unknown_provenance_goes_to_first_rung expectation was replaced by opus_max_effort_dominance_ranks_top_rung and fable_top_model_ranks_top_rung. sase 3d128d1af4 (sase-1x4.3) pins sase-core fae916ff and passes escalation.top_models from src/sase/agent/hijack/_preview_recovery.py. Verified by the sase-1x4 land agent: against the real binding, opus@max and Fable runs now get Switch instead of a first-rung downgrade; a truly unknown model may still target the first rung by design.

## Lineage

```mermaid
flowchart TD
    n0["sase-1x3: Hijack Escalate downgrades unknown-provenance runs (opus@max, Fable) to the first ladder rung [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1x4.1][1] | Check defect this phase fixes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.1/README.md

<!-- sase:referenced-by:end -->
