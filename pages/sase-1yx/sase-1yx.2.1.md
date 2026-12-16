# Bead: sase-1yx.2.1 — Rails · survive reboots and failed gates for a multi-week run

[Bead Pages](../README.md) / [sase-1yx.2](sase-1yx.2.md) / sase-1yx.2.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) · **Assignee:** `sase-1yx.2.1.land`
**Created:** 2026-12-15 16:01:34 EST · **Closed:** 2026-12-16 10:25:08 EST
**Plan:** [202612/rails\_reboot\_and\_gate\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/rails_reboot_and_gate_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md

<!-- sase:links:end -->

## Description

A reboot or a failed gate can no longer stall a multi-week unattended epic run silently, and the fixes reach the live host only through one install gate

## Notes

[2026-12-16T15:25:08Z · sase-1yx.2.1.land] LANDED. Verified all 8 phases closed done and read every child note, plus both nested child epics (sase-1yx.2.1.1.1 and sase-1yx.2.1.4.1, each audited and closed by its own lander, whose plans are marked done) and the gate_kill_guard_finish tale. Checked the epic commits against the plan: 5d35c39032 failed branch; 04155e757d plugin sources; d579004b2c bead-wait docs; 93b59ce877, 62abb2c00a, fa5ebf84b5 and 3d92f8a70f epic_rearm; 157dfd2a52, 0263557d84, a7bc52cf64 and b55fc94ea8 gate kill guard; d98be1fec1 core freshness; 9e7f0e4305 lost monitors. I re-read the lost-monitors source, because that phase's full check lane (145aee19) was stopped before its tests ran. I also confirmed a gate-protected kill returns before writing user-kill intent, so epic_rearm cannot misread it. Exit tests rerun: ToolRun c2af164c83ec38b727abca8b497447f3, 1596 passed. It covered tests/monitor/, gate_turn/ (failed branch and kill_guard_exit), gate conformance, the epic_rearm suites, the kill-guard and row-guard tests, ensure_sase_core_checkout and the justfile core-freshness tests, sase_install, and commit-expectation gate settlement. Live checks: the install gate was approved and installed sase 0.19.0+600.gb55fc94ea on athena. 'sase axe job run epic_rearm -n' printed counts with would_submit=0. sase-1yx.2 has DEV-CLOSE notes for dev-6, dev-e and dev-f, the ROLLOUT MANIFEST, and an addendum adding b55fc94ea8. The NO COMMIT note on .8 (the approve follow-up's read-only verification) is valid. No epic-symbol entries for sase-1yx.2.1 or sase-1yx.2. DECISIONS honored: the re-arm reducer is in sase-core; the only global install went through the human gate; the gate was staged last. INTEGRATION: the non-epic commits 7de14e31af, 38fca4606f and c7df77c420 need no edit. 38fca4606f's gate commit-expectation settlement already skips the stale revalidation that the failed-branch hook added, and monitor re-arm settles through settle_monitor_followup, which settles commit expectation. The stalled duplicate epic sase-1ra.11.1 (boot recovery, no commits) now overlaps epic_rearm. I recorded a superseded and conflict-risk note on it and a fix note on its task sase-1qj, without force-closing another chain's epic. FOLLOW-UPS: .3#3 skill redeploy became sase-1zg (memory, small). .5#2 one-worker escalated check lane became sase-1zh (bug, large). .6#2 install --with drops git/URL/path sources became sase-1zi (bug, medium). .7#2 TUI wait-row cross-project status became sase-1zj (bug, medium, related to sase-116). Flakes .6#3 (sase-1vw, sase-1xu) and .7#1 (sase-1v2) were already tracked: I added the run evidence as notes, not +1s, because I did not reproduce them. Nested follow-ups were already triaged by their landers: sase-1z9, sase-1za, sase-1zb, sase-1zc and the sase-12w report.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md) | [sase-1yx.2.1](sase-1yx.2.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase--plans | [`sase--plans@ba02d6e`](https://github.com/sase-org/sase--plans/commit/ba02d6eeaa98155f84cf8043824b71dc7e676c66) | docs(plan): mark rails reboot and gate fixes plan complete | [sase-1yx.2.1](sase-1yx.2.1.md) | 2026-12-16 10:27:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6x.cld][1] | Check active Rails epic scope for overlap with candidate beads | 1 |
| read-by | [agent:research.6y.cdx][2] | Check other high-impact alternatives and existing epic ownership to avoid duplicate work | 2 |
| read-by | [agent:sase-1yx.2.1.1.1.land][3] | Confirm the containing epic stayed open after the phase cascade | 1 |
| read-by | [agent:sase-1yx.2.1.2][4] | Need epic scope decisions and plan | 1 |
| read-by | [agent:sase-1yx.2.1.5][5] | See sibling phase statuses | 1 |
| read-by | [agent:sase-1yx.2.1.land][6] | Need the epic scope, children, and linked plan file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6x.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6y.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.2/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md

<!-- sase:referenced-by:end -->
