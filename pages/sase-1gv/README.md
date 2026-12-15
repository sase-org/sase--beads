# Bead: sase-1gv — Retire grok\_rules\_delivery

[Bead Pages](../README.md) / sase-1gv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `grok_rules_delivery`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1gu.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1gu.3/README.md) · **Size:** small
**Created:** 2026-10-05 15:57:02 EDT · **Closed:** 2026-10-10 15:17:52 EDT

## Flag

- **Key:** `grok_rules_delivery`
- **Remove by date:** `2027-01-03`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Grok root runs receive the SASE single-turn directive plus the project root AGENTS.md through --rules.

---

\## Feature flag `grok_rules_delivery` · sunset

- **On:** Grok root runs receive the SASE single-turn directive plus the project root AGENTS.md through --rules.
- **Off:** Grok argv is today's argv with no --rules.

**Remove when:** The E1 watch readout (at least 3 days) shows no regression attributable to the channel, or E3's delivery cutover supersedes the channel.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T19:17:52Z · sase-1jc.10] Retired by epic sase-1jc phase sase-1jc.10 (approved plan plan:202610/retire_all_feature_flags.md): grok_rules_delivery definition removed; Grok invocations always carry --rules (directive + project AGENTS.md). Verified: tests/llm_provider/test_grok_provider_rules.py passes (rules on every cycle incl. continuations, over-limit error actionable).

## Lineage

```mermaid
flowchart TD
    n0["sase-1gv: Retire grok_rules_delivery [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:6h--1][1] | Diagnose closed flag beads that failed check_feature_flags rule 7 after live-handoff just check | 1 |
| read-by | [agent:research.13.cdx][2] | Check how prerequisite instruction feature flags were retired and whether soak evidence was retained | 1 |
| read-by | [agent:research.13.cld][3] | Check whether E1/E2 flag retirement recorded a soak readout before E3 | 1 |
| read-by | [agent:research.3y.cdx][4] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][5] | Audit of task beads created in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][6] | Audit recently created task beads for 48h impact ranking | 1 |
| read-by | [agent:sase-1g4.6][7] | Check whether it tracks the clean-base feature-flag schema drift | 1 |
| read-by | [agent:sase-1jc.10][8] | need dossier scope for grok_rules_delivery | 1 |
| read-by | [agent:sase-1jc.12][9] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.6h.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.13.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.13.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1g4.6/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.10/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
