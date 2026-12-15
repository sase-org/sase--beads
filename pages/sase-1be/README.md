# Bead: sase-1be — Retire agent\_tabs

[Bead Pages](../README.md) / sase-1be

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agent_tabs` · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1bc.6.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bc.6.1.1/README.md) · **Size:** small
**Created:** 2026-09-27 13:50:10 EDT · **Closed:** 2026-09-29 12:28:02 EDT

## Flag

- **Key:** `agent_tabs`
- **Remove by date:** `2026-12-26`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Previously Closed

> ↺ Closed 2026-09-28T20:31:24Z · done
>
> (none)
>
> Reopened 2026-09-28T21:59:38Z by `sase bead open`

## Description

The Agents tab shows one agent tab at a time with a tab strip, [/] tab cycling, and cross-tab navigation.

---

\## Feature flag `agent_tabs` · beta

- **On:** The Agents tab shows one agent tab at a time with a tab strip, [/] tab cycling, and cross-tab navigation.
- **Off:** The Agents tab shows every agent in one roster with no tab strip, exactly as before agent tabs.

**Remove when:** The finish phase of epic sase-1bc deletes the Off branch.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-28T20:31:24Z · sase-1bc.12] agent_tabs beta removed by finish phase sase-1bc.12: Off branches deleted, On branch unconditional, registry entry removed; behavior tests kept, flag-off tests deleted

[2026-09-28T21:59:53Z · 0tq--4] Reopened by tribe-panel-flicker verification (0tq follow-up): bead was closed by sase-1bc.12 at 2026-09-28T20:31:24Z with removal claimed, but the agent_tabs registry definition plus ~46 referencing files are still present in this tree and on origin/master, so rule 7 (closed bead + surviving definition) fails just check. Reopening restores integrity until the sase-1bc.12 removal actually lands; please re-close the bead in the same change that removes the registry entry.

[2026-09-29T16:28:02Z · 0ty--1] Verified agent_tabs removal landed (f379c64179): FeatureFlag.agent_tabs enum, registry definition, feature_flags schema entry, and src/sase/ace/tui/agent_tabs_flag.py are all gone with zero FeatureFlag.agent_tabs references; remaining agent_tabs strings are ACE tab-settings config, not the flag. Re-closing per the 2026-09-28 reopen note.

## Lineage

```mermaid
flowchart TD
    n0["sase-1be: Retire agent_tabs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0ts--1][1] | check lint failure on closed flag bead | 1 |
| read-by | [agent:0ty--1][2] | lint failure names this flag bead as missing definition | 2 |
| read-by | [agent:2y--2][3] | diagnose feature-flag lint failure blocking image preview verification | 1 |
| read-by | [agent:sase-1bu.8.land][4] | Check causal ownership for agent tab completion coverage proposal | 1 |
| read-by | [agent:sase-1ca.5--1][5] | check if flag failure is mine | 1 |
| read-by | [agent:sase-1cj.2][6] | Confirm flag-bead failure is pre-existing tracker state unrelated to prompt-origin | 1 |
| read-by | [agent:sase-1cj.4--1][7] | lint flag failure triage for sase-1cj.4 close | 1 |
| read-by | [agent:sase-1cj.6--1][8] | triaging feature-flag lint failure blocking phase close | 1 |
| read-by | [agent:toobig-69.test_proc_actions_session_workers.0][9] | Confirming the check feature-flags failure is a pre-existing unrelated bead, not caused by the test split | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ts.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ty.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.2y.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bu.8.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ca.5.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cj.2/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1cj.4.md
[8]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1cj.6.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-69.test_proc_actions_session_workers.0/README.md

<!-- sase:referenced-by:end -->
