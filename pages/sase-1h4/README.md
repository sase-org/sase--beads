# Bead: sase-1h4 — Retire instruction\_shadow\_render

[Bead Pages](../README.md) / sase-1h4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `instruction_shadow_render`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1h3.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1h3.5.md) · **Size:** small
**Created:** 2026-10-06 15:45:11 EDT · **Closed:** 2026-10-10 15:18:05 EDT

## Flag

- **Key:** `instruction_shadow_render`
- **Remove by date:** `2027-01-04`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hp][1] | Retiring instruction_shadow_render (sase-1h4) removes instruction_shadow_render_enabled, one of the listed symbols |

_Plus 12 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hp/README.md

<!-- sase:links:end -->

## Description

every root provider invocation shadow-renders its instruction bundle and manifest into <artifacts>/instructions/, updates the agent_meta instructions summary, and exports SASE_INSTRUCTIONS_FILE during the call

---

\## Feature flag `instruction_shadow_render` · sunset

- **On:** every root provider invocation shadow-renders its instruction bundle and manifest into <artifacts>/instructions/, updates the agent_meta instructions summary, and exports SASE_INSTRUCTIONS_FILE during the call
- **Off:** invocations do exactly what they do today: no instructions files, no agent_meta summary, and no SASE_INSTRUCTIONS_FILE

**Remove when:** E3 makes the rendered bundle the delivered instructions, or the E2 readout shows zero shadow failures and warm p95 within budget for 7 days

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T19:18:05Z · sase-1jc.10] Retired by epic sase-1jc phase sase-1jc.10 (approved plan plan:202610/retire_all_feature_flags.md): instruction_shadow_render definition removed; root invocations unconditionally shadow-render bundle/manifest/meta + SASE_INSTRUCTIONS_FILE when an artifacts dir exists (fail-open preserved; still shadow-only, no E3 delivery cutover). Verified: tests/instructions/test_invoke_boundary.py passes (ordinary/finalizer routes, fail-open error record, env restore).

## Lineage

```mermaid
flowchart TD
    n0["sase-1h4: Retire instruction_shadow_render [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:6h--1][1] | Diagnose closed flag beads that failed check_feature_flags rule 7 after live-handoff just check | 1 |
| read-by | [agent:research.13.cdx][2] | Check how prerequisite instruction feature flags were retired and whether soak evidence was retained | 1 |
| read-by | [agent:research.13.cld][3] | Check whether E1/E2 flag retirement recorded a soak readout before E3 | 1 |
| read-by | [agent:research.13.gem][4] | Check flag bead sase-1h4 | 1 |
| read-by | [agent:research.13.grk][5] | Need shadow-render flag retirement notes and whether E3 cutover was deferred | 1 |
| read-by | [agent:research.13.mus][6] | E3 readiness research | 1 |
| read-by | [agent:research.3y.cdx][7] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][8] | Audit of task beads created in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][9] | Audit recently created task beads for 48h impact ranking | 1 |
| read-by | [agent:sase-1h3.land][10] | Verify flag bead for instruction_shadow_render exists | 1 |
| read-by | [agent:sase-1jc.10][11] | need dossier scope for instruction_shadow_render | 1 |
| read-by | [agent:sase-1jc.12][12] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.6h.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.13.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.13.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.13.gem/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.13.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.13.mus/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h3.land/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.10/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
