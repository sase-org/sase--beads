# Bead: sase-264.1 — Ship sase 0.20.0 from a frozen commit, then script the release train

[Bead Pages](../README.md) / [sase-264](README.md) / sase-264.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-264.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.plan.md) · **Assignee:** `sase-264.1.land`
**Created:** 2026-12-27 19:04:19 EST · **Closed:** 2026-12-29 04:32:00 EST
**Plan:** [202612/release\_train\_frozen\_commit.md](https://github.com/sase-org/sase--plans/blob/main/202612/release_train_frozen_commit.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/release_train_frozen_commit.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/release_train_frozen_commit.md

<!-- sase:links:end -->

## Description

sase 0.20.0 (or 0.20.1 if 0.20.0 burns) is on PyPI with proof attached to sase-264, and `tools/release_cut` can repeat the same frozen-commit release.

## Notes

[2026-12-29T09:32:00Z · sase-264.1.land] Verified (sase-264.1.land, 2026-12-29).

RELEASE. sase 0.20.0 is on PyPI: one wheel and one sdist, not yanked, SHA-256 equal to candidate-manifest.json, provenance names release.yml. A fresh `uv tool run` outside any checkout reports sase 0.20.0 with core 0.47.4. Tag v0.20.0 is at the frozen commit 777a4833fd, the GitHub release is published, and the proof is attached to sase-264. The steward is enabled and its first scheduled run since then passed (52480817475). The v* tag ruleset is active.

MASTER. PR 327 is open, unmerged, and proposes 0.20.1. All 47 commits in its notes are newer than the frozen base 314a642d83. The only feat/fix/perf commits missing (a6d05f3737, ad8f0cb657, c07ab403f0) landed after its last refresh.

CODE. Read all four commits (c3bc6d61d4, cb5a3708e2, 7c4c9e074f, c07ab403f0), the runbook and the decision record. Tests pass: 39 for release_cut, 40 for release.yml and the contract manifest. A live `release_cut plan` gives 0.20.1 and blocks correctly: core pin 5fecd1333b is not in a published core yet, and uv.lock on the PR branch waits for the same thing. That is also why publish.yml is red. All DECISIONS were followed, and the only memory record added is decisions:frozen-commit-releases. No NO COMMIT notes and no epic symbols.

INTEGRATION. Checked the commits since c3bc6d61d4 for changes to workflows, release tools and docs. Nothing conflicts or needed an update.

FOLLOW-UPS.
- .3 note 3 (one-shot core-suffixes read), .2 notes 7 and 18 (failed-jobs rerun, rerun_eligible) and .2 note 23 (false flaky lines): caused by the active epic sase-1n6, recorded there as three DISCOVERED ISSUE notes.
- .2 note 21: PID 12345 test filed as sase-273. The warmup test is a duplicate, +1 on sase-21j.
- .2 notes 16 to 18, live refresh thread: +1 on sase-1vg, which reopened it.
- .4 note 2 (stale sase-bob for symvision): duplicate, +1 on sase-20b.
- .2 note 11 (queued_model_alias audit): declined, already fixed on master by 25266b39a8 and the audit passes.
- .5 note 2 (picked repairs repeat in the next notes): no task. It is expected, the runbook says so, and sase-274 lists it.
- Second release: filed as sase-274.

OLD BEADS. Closed sase-1n6.11.4 as decided, noting that the steward did not ship this release and that decisions:exact-release-pair was not written. Added the evidence to sase-1q2.9.4 and sase-1oe.4 and left both open.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-264.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-264.1.land/README.md) | [sase-264.1](sase-264.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase--plans | [`sase--plans@961b0fd`](https://github.com/sase-org/sase--plans/commit/961b0fde99bf36c0afaf8d8b5c17da96f29afe36) | chore(plans): mark the frozen-commit release plan done | [sase-264.1](sase-264.1.md) | 2026-12-29 04:33:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26h.cld][1] | Release recurring task depends on the train | 1 |
| read-by | [agent:sase-26h.final][2] | Context for the standing-task consolidated report | 1 |
| read-by | [agent:sase-26h.gem][3] | Check current phase statuses of sase-264.1 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.gem/README.md

<!-- sase:referenced-by:end -->
