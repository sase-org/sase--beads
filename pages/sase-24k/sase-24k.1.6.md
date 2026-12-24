# Bead: sase-24k.1.6 — Links that arrive after dispatch

[Bead Pages](../README.md) / [sase-24k.1](sase-24k.1.md) / sase-24k.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24k.plan.md) · **Assignee:** `sase-24k.1.6` · **Size:** medium
**Created:** 2026-12-24 10:22:06 EST · **Closed:** 2026-12-24 16:15:58 EST
**Plan:** [202612/bob\_task\_link\_mirroring.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_link_mirroring.md)

## Description

late-links: in sase-bob, check tracked tasks hourly for new links until three days after the run ends, and report the check in sase bob doctor.

## Notes

[2026-12-24T21:15:29Z · sase-24k.1.6] PROPOSED FOLLOW-UP: 13 sase-bob tests still fail on the clean base commit 5c82fc9, so sase tool run check stays red without this phase — 7 in test_reactions.py and 6 in test_macro_workflow.py, as already recorded in sase-24k.1.3 note #1. The 14th, test_v11_adds_mirror_digest_defaulting_to_null, is fixed here because this phase moved the schema version it pinned.

[2026-12-24T21:15:35Z · sase-24k.1.6] PROPOSED FOLLOW-UP: athena needs a newer bob before the late check can follow archived tasks — the installed bob (0.10.0+247.g8054e65) answered task_not_found for 26 of 106 dispatched agent notes, while a debug bob from bob-cli 5284715ec read all 106 (2 of them only through the new done/ retry). Until bob is updated those beads are skipped, not failed.

[2026-12-24T21:15:58Z · sase-24k.1.6] sase-bob harvest now re-reads each dispatched task once an hour, until 3 days after its run ended, whether intake is on or off. A new link to a task with a bead becomes a bead link at any time. A new link to a task without one waits while the agent runs, then goes into one 'Linked since dispatch' note with its files, written with origin bridge. Nothing already on a bead is changed. Ledger schema v13 remembers what each bead has (locators and file names, no titles); drafts, redos and claims record theirs. A linked task that is archived or moved is matched by its block ID. A tick stops after about 30 seconds and the next one goes on. sase bob doctor reports it as dispatch.late_links.

Verified: 68 new tests in test_late_links.py cover every cell of the plan's table, a second pass that writes nothing, the 3-day edge, archived source and target, a pass past the time limit, and a failed write that is retried; more run the writes against a real sase bead store. sase tool run check (9995b2ad023f4a614f21d2caa1b05349): ruff, format, mypy and 91% coverage pass; 2696 tests pass and 13 fail, the same 13 as on the clean base 5c82fc9 (see the follow-up note). All 107 e2e cases pass with a debug bob from bob-cli 5284715ec, run in parallel shards rather than one just e2e call; the 6 gateway cases ran separately. The mirror case first failed because its privacy sweep did not know the new table's locators; it now checks those rows exactly. That edit came after the check run started, so only that case, ruff and format were rerun on it.

A dry run on a copy of athena's ledger with the real vault read 58 watched beads in 22 s and would add 7 bead links, including sase-24k to bob-cli-15m, with no failures. Nothing was written, and the installed sase-bob was not changed.

For the land agent: the first tick on the new code moves the live ledger to v13, which an older sase-bob refuses to open. sase bob doctor and dispatch status migrate it too.

## Dependencies

- **Depends on:** [sase-24k.1.2](sase-24k.1.2.md) ✓ · ⧖ 2026-12-24
- **Depends on:** [sase-24k.1.5](sase-24k.1.5.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24k.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.6/README.md) | [sase-24k.1.6](sase-24k.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@7fe7966`](https://github.com/bobs-org/sase-bob/commit/7fe7966fb280278f88064f849cbb0a86b8981c9c) | feat(harvest): add links that reach a task after its dispatch | [sase-24k.1.6](sase-24k.1.6.md) | 2026-12-24 16:16:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24k.1.5][1] | Need prior phase outcome for snapshots phase | 1 |
| read-by | [agent:sase-24k.1.6][2] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.6/README.md

<!-- sase:referenced-by:end -->
