# Bead: sase-133.5 — Complete remote Agents parity from real owner state

[Bead Pages](../README.md) / [sase-133](README.md) / sase-133.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-133.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-133.land.md) · **Assignee:** `sase-133.5.land`
**Created:** 2026-09-19 08:06:08 EDT · **Closed:** 2026-09-27 00:08:06 EDT
**Plan:** [202609/remote\_parity\_landing\_repairs.md](https://github.com/sase-org/sase--plans/blob/main/202609/remote_parity_landing_repairs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/remote_parity_landing_repairs.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/remote_parity_landing_repairs.md

<!-- sase:links:end -->

## Description

The production owner roster and fleet feed produce the same visible Agents nodes, family statuses, shells, tribes, and runtimes, with truthful version diagnostics and matching live apollo evidence.

## Notes

[2026-09-20T16:33:43Z · sase-12z.5.land] DISCOVERED ISSUE: the Fleet visual golden agents_fleet_remote_tribe_families_120x40 intermittently captures live neighbor and local-active-agent state that its fixtures cannot produce, and the contaminated content is rendered by code this epic owns. Filed as task sase-14b with full evidence. Found 2026-09-20 by the sase-12z.5 land agent at master 624a29ea7 (athena, sase_29): three consecutive 'just test-visual' runs under host load reported this golden as drift, three later runs on a quieter host reported it unchanged, and the drift still reproduced with epic sase-12z.5's source changes reverted, so it is not the panel-repaint work. The failing capture gains a '[neighbors: 4 (~)]' header chip, turns 'here: athena - 1 active' into '3 active', turns the footer 'cleanup (1 done)' into '(5 done)', and renders the families fully expanded instead of as 'x3'/'x2' multiplier rows. The test pins now, builds a fixed OfflineFleetFacade, and calls patch_startup_loaders(agents=[]), so those counts are unreachable from the fixture; the leading hypothesis is a late startup-loader or fleet-refresh apply landing after the capture. sase-133.5.2 (commit 263144991) rewrote src/sase/ace/tui/models/_fleet_agents_rows.py, which renders exactly this content, so this epic is the natural owner of the hermeticity fix. The golden itself is correct and was deliberately NOT refreshed.

[2026-09-27T04:08:06Z · sase-1aq.10.7.5.5] ancestor_landing land audit 2026-09-27: all 4 phases closed (.5.4 same-build parity closed by sase-1aq.10.7.5.4 with requirement-to-evidence note); no live owner; epic-symbols clean; tree clean. Note #1 (fleet golden hermeticity): tracked by open flake task sase-14b, no duplicate needed. Requirement-to-evidence: owner roster/family shells -> .1; production facts -> .2; version diagnostics (capability vs fleet schemas distinguished, no false skew) -> .3; production + live parity (owner/apollo + viewer/machine:apollo 120x40 captures 41s apart, identities/statuses/chips match modulo shell-only xN) -> .5.4. Plan remote_parity_landing_repairs.md -> done.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-133.5.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-133.5.land/README.md) | [sase-133.5](sase-133.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.46.grk][1] | Need existing remote Agents-tab parity scope, remaining fleet gaps, and resource-related beads before recommending MacBook TUI driver design | 1 |
| read-by | [agent:sase-1aq.10.5][2] | publish_memory gate check on landed contracts | 1 |
| read-by | [agent:sase-1aq.10.7.5.5][3] | ancestor_landing audit: dispose follow-ups and check blockers | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1aq.10.7.5.5/README.md

<!-- sase:referenced-by:end -->
