# Bead: sase-z6 — Retire ace\_unified\_agents

[Bead Pages](../README.md) / sase-z6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `ace_unified_agents`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-xe.16.11.7.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-xe.16.11.7.6/README.md) · **Size:** small
**Created:** 2026-09-10 01:53:35 EDT · **Closed:** 2026-09-11 12:26:52 EDT

## Flag

- **Key:** `ace_unified_agents`
- **Remove by date:** `2026-12-09`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Show one unified Agents list across local and enrolled machines.

---

\## Feature flag `ace_unified_agents` · beta

- **On:** ACE shows one Agents list that includes local and enrolled-machine rows through the shared projection, with machine identity shown as row context.
- **Off:** ACE keeps the existing Focus and Fleet sub-tab experience unchanged.

**Remove when:** Remove this flag after the unified list, attention inbox, actions, launch experience, Machines pane, and live acceptance phases land with both-state coverage.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-11T13:39:10Z · 0j8.f0--code] DISCOVERED ISSUE: just check is currently blocked at tools/check_feature_flags because live flag bead sase-z6 (key ace_unified_agents) has no registry definition. Reproduced 2026-09-11 in workspace verification for unrelated zero-usage top-bar presentation work after fmt, keep-sorted, ruff, and mypy passed: rule 8 reports 'live flag bead '\''sase-z6'\'' has no definition (key '\''ace_unified_agents'\'')'. The local diff touches usage indicator rendering, docs, and tests, not the feature flag registry or unified Agents implementation, so this belongs to the existing flag-retirement bead rather than a new CI task.

[2026-09-11T16:26:52Z · sase-xe.16.11.7.14.6.7.3] Retired ace_unified_agents under the flag workflow: Off-branch Focus/Fleet commands are gone, the registry and generated feature_flags schema have no ace_unified_agents key, and no source consumers remain. Closed the orphan live flag bead so check_feature_flags rule 8 no longer reports sase-z6.

## Lineage

```mermaid
flowchart TD
    n0["sase-z6: Retire ace_unified_agents [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1aq.10.7.5.5][1] | ancestor_landing audit: check flag bead state | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.7.5.5/README.md

<!-- sase:referenced-by:end -->
