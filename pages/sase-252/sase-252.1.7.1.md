# Bead: sase-252.1.7.1 — Pause working agents across a reboot

[Bead Pages](../README.md) / [sase-252.1.7](sase-252.1.7.md) / sase-252.1.7.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.7.md) · **Assignee:** `sase-252.1.7.1.land`
**Created:** 2026-12-27 15:08:30 EST · **Closed:** 2026-12-28 07:46:54 EST
**Plan:** [202612/reboot\_paused\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/reboot_paused_agents.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/reboot_paused_agents.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/reboot_paused_agents.md

<!-- sase:links:end -->

## Description

Keep each interrupted agent's workspace safe and continue it exactly once when the restart policy or the user says to.

## Notes

[2026-12-28T12:46:54Z · sase-252.1.7.1.land] VERIFIED. All 10 phases are closed and I read every note, the 10 sase commits, the 5 sase-core commits and the source. The work is real and follows the plan: provenance and rules are in sase-core, custody goes through the hijack ledger, readback runs offline, continuation uses normal hijack admission, and reboot.continue_after_unplanned is false by default (unplanned_restart = ask). The pin cf2b086475de contains all core commits. No phase has a NO COMMIT note.

Tests: sase tool run check a0e39729 passed every gate and the scoped tests on 9579dbb591 plus the audit entry described below. On 296a8cf101 the focused suites passed (over 1,100 tests, including all 15 real-runner reboot scenarios). One of them, test_the_launcher_dies[created], failed once and passed on rerun. I measured it: a race in the test, see below. sase reboot, resume without a target and status -j behave as documented.

INTEGRATION. I reviewed what landed since 8759215df7: usage pacing (a continuation pins the predecessor's concrete model, so pacing does not touch it), command hand-over (1d09173311, already joined in returns.py and recovery.py), doctor, docs and project onboarding. One defect was caused by this epic: eeb8468b9c added facts.py:_finished without its marker audit entry, which kept the Master Gate red. sase-260.1.2 landed the same entry in 296a8cf101 while my check was queued, so I dropped mine. This landing has no code change.

FOLLOW-UPS from the phases:
- Stale sase-bob checkouts in Symvision (.4, .6, .7, .9, .10): +1 on sase-20b.
- Disk footprint test (.1, .5): +1 on sase-21i.
- Two flakes (.2): +1 on sase-uz and sase-1ry.
- Expired epic symbol (.7 note 2) and queued_model_alias audit (.8 note 2): already fixed in 0845e0245c and 25266b39a8.
- 11 type errors in tests/workspace_provider/test_rescue (.2, .8, .9): declined. I reproduced them, but tests are not type checked and mypy reports 16,972 errors in 2,827 test files. Path is only missing in annotations that never run.

FOUND IN CI while landing, not caused by this epic:
- sase-26g: root cause proven (+1). sase-20e, sase-25f, sase-24p and sase-24q recurred (+1 each).
- On sase-252.1: a race that records a delivered hand-over as left alone (note 2), the test_the_launcher_dies race (note 3), and why note 1 no longer applies (note 4).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.7.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.land/README.md) | [sase-252.1.7.1](sase-252.1.7.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase--plans | [`sase--plans@048e78a`](https://github.com/sase-org/sase--plans/commit/048e78a09251db13ac3e776e21d243cbe544d925) | docs(plans): mark the paused agents epic done | [sase-252.1.7.1](sase-252.1.7.1.md) | 2026-12-28 07:49:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.7.1.1][1] | Need the epic decisions and sibling phases for phase origin | 1 |
| read-by | [agent:sase-252.1.7.1.3][2] | Verify phase IDs for temporary Python adapter consumers and any epic decisions | 1 |
| read-by | [agent:sase-252.1.7.1.land][3] | Check for changes or new notes before closing | 3 |
| read-by | [agent:sase-252.1.8.1.1][4] | Check previous triage and any task ID for matching baseline mypy test_rescue failures | 1 |
| read-by | [agent:sase-252.1.8.1.3][5] | Check pre-existing project onboarding failures and any tracking task cited by the previous reboot epic | 1 |
| read-by | [agent:sase-252.1.land][6] | Need nested epic close notes for landing sase-252.1 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.1/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.3/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
