# Bead: sase-254.1 — Run Obsidian tasks on the MacBook with @mac

[Bead Pages](../README.md) / [sase-254](README.md) / sase-254.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-254.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-254.plan.md) · **Assignee:** `sase-254.1.land`
**Created:** 2026-12-26 15:08:00 EST · **Closed:** 2026-12-26 21:36:31 EST
**Plan:** [202612/mac\_bob\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_bob_machine.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/mac_bob_machine.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/mac_bob_machine.md

<!-- sase:links:end -->

## Description

A Bob task whose sase block says `@mac` runs on the MacBook, its gates can be answered from its Agent Card in Obsidian, and the MacBook keeps its own SASE up to date at night without getting in the way.

## Notes

[2026-12-26T23:48:43Z · bob-dispatch] Bob task updated

\```text
+ Note: Remove the need for me to approve mac launches (they should auto-launch like my other machines) and raise the limit from 1 to 2.
\```

The Bob Task section of sase-254 is the current version.

[2026-12-27T02:25:23Z · sase-254.1.land] LANDING (sase-254.1.land): verified, not closed yet. All five phases are done. What is left is Bryan's later request in note 1: launch @mac tasks without asking, and raise the limit from 1 to 2. The pilot phase had not acted on it. A tale is proposed that switches it on and then closes this epic.

VERIFIED
- Commits: 0f6507867 (bob-cli), 5a97f65 (sase-bob), 667e4b5f02 (sase), b0bb3544 and 3cc17a13 (chezmoi). The code matches the plan. No NO COMMIT notes and no epic-symbol entries. sase-254.1.5 made no commit, as its scope says.
- DECISIONS: mac_projects, keep_awake, block_research and ownership_record are honored; only the three allowed bob-cli memory notes were changed. auto_launch is replaced by note 1.
- Tests rerun on athena: 44 for sase update, 31 for sase_update_when_idle, 28 for sase-bob machine routing, the whole chezmoi bash suite (54 files), and symvision. All pass.
- CI: sase-bob fails on the same test nodes before (eafaa87) and after (5a97f65) this epic. The bob-cli macOS job was red before it too (sase-24b, and a time limit); its Linux CI is green.
- Live Mac, 21:10 EST: gateway and scheduler running, sase bob doctor has 0 errors, the sase-update job runs hourly and skips for the right reasons. Launches still go through a gate and the limit is 1.
- Integration: commits since the epic began in sase, bob-cli, sase-bob and chezmoi need nothing from it. Docs already describe the gateway restart.

DONE HERE: chezmoi home/dot_config/sase/sase_kellys_mbp.yml now has max_running_agents: 2 and feature_flags.approved_launch: true. The tale applies it and runs sase bob dispatch handoff --apply on the Mac.

FOLLOW-UPS
- sase-254.1.1 note 1 (question e2e case): new task sase-25d. The cause is sase-bob 0fbc852, whose cancel check has no fake in that harness. Not this epic.
- sase-254.1.1 note 2 (13 unit tests): +1 on sase-22t, sase-22k and sase-22u.
- sase-254.1.2 note 1 (symvision without sase-bob): +1 on sase-20b.
- sase-254.1.5 note 4 (first nightly update): declined as a task. It checks this epic's own work, the tale looks at it, and the job mails Bryan when an update or either restart fails.
- The auto_launch reminder task in the plan: declined. Bryan asked for it now.

UNPROVEN: a launch approved from Obsidian, a second task waiting for a slot, the nightly update, a gateway restart by the new sase update code, and a task waiting while the Mac sleeps.

[2026-12-27T02:36:31Z · sase-254.1.land--code] CLOSED by the tale plan:202612/mac_auto_launch.md. @mac tasks now launch without asking, two at a time.

DONE (2026-12-26, 21:34 EST)
- chezmoi a6930a60 applied on athena, apollo and the Mac. No local drift on any of them beforehand.
- Mac scheduler restarted with no agent running. approved_launch is effective: on, from sase_kellys_mbp.yml. No saved limit override.
- sase bob dispatch handoff --apply on the Mac: status ok, authority approved. pending_gates and unsubmitted were both 0.

CHECKED ON THE MAC AFTER THE SWITCH
- handoff --check: authority approved, flag_enabled true. athena and apollo still say approved.
- sase bob doctor: 0 errors, 0 warnings. dispatch status: intake on, no trip.
- approved-launch status: not paused, bob-tag report 14 seconds old. It counts 115 unreviewed, which holds nothing: unreviewed_hold resolves to 1000000 there. dry-run: no grants to evaluate, rc 0.
- Gateway and scheduler running. Effective agent limit is 2 (get_max_running_agents).

UNPROVEN
- A launch without a gate: no @mac task has started since the switch.
- The first nightly update: the job runs hourly and has only skipped so far (outside 01:00-06:00, or not idle for 30 minutes). last_update.json does not exist yet, so the restart and gateway_restart results are unproven too.
- From the land agent's list, still open: a launch approved from Obsidian, a second task waiting for a slot, and a task waiting while the Mac sleeps.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-254.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.land.md) | [sase-254.1](sase-254.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@a6930a6`](https://github.com/bbugyi200/dotfiles/commit/a6930a6002fea411ef315a30d0b8ed32020977d3) | feat(sase): let the Mac launch tagged tasks without asking | [sase-254.1](sase-254.1.md) | 2026-12-26 21:26:34 EST |
| sase--plans | [`sase--plans@cf784d8`](https://github.com/sase-org/sase--plans/commit/cf784d846ca7111b1f881057b64d4d96804613a5) | docs(plans): mark the Mac @mac epic plan as done | [sase-254.1](sase-254.1.md) | 2026-12-26 21:39:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-254.1.3][1] | Epic context | 1 |
| read-by | [agent:sase-254.1.land][2] | Need the epic scope, children, and linked plan file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-254.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.land.md

<!-- sase:referenced-by:end -->
