# Bead: sase-19a — Retire tool\_failure\_triage

[Bead Pages](../README.md) / sase-19a

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `tool_failure_triage`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-18j.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-18j.6.md) · **Size:** small
**Created:** 2026-09-25 10:40:58 EDT · **Closed:** 2026-09-25 18:54:43 EDT

## Flag

- **Key:** `tool_failure_triage`
- **Remove by date:** `2026-12-24`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Agent-visible failure triage: the sase tool run footer shows labeled items and a verdict line, agent runs of stages: run_silent tools continue past all-KNOWN/FLAKY stages, and verify-monitor follow-ups include the triage section

---

\## Feature flag `tool_failure_triage` · beta

- **On:** Agent-visible failure triage: the sase tool run footer shows labeled items and a verdict line, agent runs of stages: run_silent tools continue past all-KNOWN/FLAKY stages, and verify-monitor follow-ups include the triage section
- **Off:** The footer, the default continuation mode (never), and follow-up prompts are unchanged; triage is still recorded and visible through sase tool show and sase tool failures

**Remove when:** The E3 epic lands with the precision backtest passing and the triage smoke group green

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-25T22:54:43Z · sase-18j.land] Closed by sase-18j.land: tool_failure_triage was removed in 49c32e19ec (sase-18j.9) — registry member and definition, sase.schema.json entry, and every Off branch deleted; On branches (footer triage block + verdict, agent-default known continuation, follow-up Failure triage section) are unconditional. Verified at master 7512f4e9a1: no tool_failure_triage reference remains in src/, tests/, tools/, or docs/, and the lint (feature flags) stage passed in live run f1c9ad8815926dac689f98882dc4c192. The removal commit did not close this bead because sase-18j.9 was only authorized to close its own phase.

## Lineage

```mermaid
flowchart TD
    n0["sase-19a: Retire tool_failure_triage [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-19p.2--6][1] | Need flag bead status for lint rule 7 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-19p.2.md

<!-- sase:referenced-by:end -->
