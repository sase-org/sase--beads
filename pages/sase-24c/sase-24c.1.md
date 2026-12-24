# Bead: sase-24c.1 — Add a bead note from the Agents tab

[Bead Pages](../README.md) / [sase-24c](README.md) / sase-24c.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24c.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24c.plan.md) · **Assignee:** `sase-24c.1.land`
**Created:** 2026-12-23 19:43:07 EST · **Closed:** 2026-12-24 06:10:34 EST
**Plan:** [202612/agents\_tab\_bead\_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_bead_notes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/agents_tab_bead_notes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_bead_notes.md

<!-- sase:links:end -->

## Description

On the Agents tab, a person selects a row, presses one short key, and adds a note to the bead that row's agent is working on. The dialog says who will see the note and when, and can stop the monitor that agent is waiting on. No typed note is ever lost, and no other monitor is ever stopped.

## Notes

[2026-12-24T09:42:19Z · sase-24c.1.land] Landing audit at 23ab0a3f652497e898387b63288ce3a3b0156a77. All four phases closed done. Read every note and all four SASE commits (4927c68f45, f36370b4f3, eabd224b01, 23ab0a3f65) plus pinned core 1f8ebdab. No NO COMMIT entries. Shared open_bead_note reaches both tabs, ordered writes and separate drafts protect text, and the chosen monitor ID is rechecked before stopping. Loader, dialog, help, screenshots and real monitor tests honor leader_n, keep_draft=yes, archived_rows=no and remote_rows=no. Reported the held-save race fix SHA to sase-23j per .4 notes #1–2. Reviewed intervening master changes, including d81b3cf652 and f13ceb0560. launch_bead_id includes unassigned swarm members, so it must stay separate from note targeting. Existing monitor follow-ups use admission. Followable sections, CI and test splits need no wiring. No epic symbols at audit. Do not close yet. I reproduced a monitor resolving to beta-42 instead of its own alpha-1 after a parent timestamp collision. The palette also hides a valid local bead in mixed clans with a single remote alias and offers the command in an empty Beads pane. A landing tale will correct note routing and palette parity, rerun verification and finish this epic and its delegated parent sase-24c.

[2026-12-24T09:42:27Z · sase-24c.1.land] Follow-up triage complete. sase-24c.1.1 #2 and sase-24c.1.4 #3 are the same pre-existing primary-store claim lag that hides the stop choice until sync. Filed one medium bug sase-24f. sase-24c.1.2 #2 is a separate search snapshot freezing resolving lanes before the first search key. Filed small flake sase-24g, distinct from the fixed phase snapshot sase-pu. sase-24c.1.2 #3 and sase-24c.1.3 #2 match the five previously reported Symvision pragmas when no local sase-bob clone is open. Recorded one +1 on sase-20b covering both, no duplicate. The missing checkout triggers the stale fallback. Separately filed medium bug sase-24h for the older tree ordering problem that attaches children across projects even without Add note. The tale owns safe routing independent of that work. No causal link found to other active epics. PROPOSED FOLLOW-UP: Show Saved / Shown / Read beside notes in Agents detail, as the Beads pane does with BeadDelivery. The approved plan leaves this out of scope. The project task-type catalog disallows agent-created feature tasks, so this remains an owner proposal here, not a bug or a duplicate of guide sase-23z.

[2026-12-24T09:52:45Z · sase-24c.1.land] Landing verification supplement at 23ab0a3f65. Rechecked with the workspace extension refreshed from d40e5658 to pinned 1f8ebdab. The combined pytest process received SIGTERM before a summary. Smaller runs passed 82 row/key/flow/modal/compact tests, 22 real monitor/Beads pane/session worker tests and 19 outlook and monitor identity cases. Both end-to-end cases started exactly one follow-up. The separate timestamp reproducer reached the dialog boundary with the wrong arguments in both directions. With the bead recorded on the monitor and none on the unrelated row, selecting that unrelated row opens alpha-1. Include this inverse case in the repair. No actual note was written in this reproducer.

[2026-12-24T11:10:34Z · sase-24c.1.land--code] Landed. The repair commits with this turn, on top of 23ab0a3f65 with core pinned at 1f8ebdab.
ROUTING: a row belongs to an agent only when both record the same project and session, or the same project and workflow. Loader links and list order no longer decide. A missing or ambiguous parent is refused with a reason. Reproduced both collision directions first: 18 new row cases and 6 new app cases failed on the old source and pass now, in every input order. On 1,269 real loaded rows the old and new answers were identical, and a lookup took at most 3.8 ms.
PALETTE: Add note now uses can_add_bead_note on both tabs. A clan with a local bead is offered whether its remote agents share one machine or not; remote rows and all-remote clans stay refused. The Beads pane offers it only with a bead selected. N and ,n are unchanged.
DRAFTS AND MONITOR: unchanged and retested in the flow, dialog and interrupt suites. Both end-to-end cases passed with isolated data: the ticked note stopped only the offered monitor, the unticked note left it running, and each started one follow-up that read the note.
TESTS: sase tool run check succeeded (run d3a7365b67ea4c69466efee22e65b294); selection escalated to the full non-visual suite. 13 targeted screenshots matched with no pixel changes. No epic symbols.
FOLLOW-UPS (landing note 2): stale claim reports are sase-24f; metadata search snapshot is sase-24g; both Symvision reports corroborated sase-20b; general tree ordering is sase-24h. Saved / Shown / Read beside Agents-tab notes stays an owner proposal here, because the project disallows agent-created feature tasks.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24c.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-24c.1.land.md) | [sase-24c.1](sase-24c.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8168a06`](https://github.com/sase-org/sase/commit/8168a066050df36eb9c625801e23812f8aac8eae) | fix(ace): send an Agents-tab note only to the row's own bead | [sase-24c.1](sase-24c.1.md) | 2026-12-24 06:14:23 EST |
| sase--plans | [`sase--plans@2db0438`](https://github.com/sase-org/sase--plans/commit/2db0438ee36846bebbfb34d7f318f0f4f451849f) | chore(plans): mark the Agents-tab bead note epic done | [sase-24c.1](sase-24c.1.md) | 2026-12-24 06:15:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--e][1] | Find the owner of test_agents_bead_note_key for the 0.20.0 release | 1 |
| read-by | [agent:sase-24c.1.2][2] | Epic notes | 1 |
| read-by | [agent:sase-24c.1.3][3] | Need parent epic notes and sibling status | 1 |
| read-by | [agent:sase-24c.1.4][4] | Context for phase proof sase-24c.1.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.4/README.md

<!-- sase:referenced-by:end -->
