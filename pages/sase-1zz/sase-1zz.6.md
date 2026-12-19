# Bead: sase-1zz.6 — Finish release.yml gaps, cut sase-core, and publish sase 0.19.1 to PyPI

[Bead Pages](../README.md) / [sase-1zz](README.md) / sase-1zz.6

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zz.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.land.md) · **Assignee:** `sase-1zz.6.land`
**Created:** 2026-12-18 20:56:34 EST
**Plan:** [202612/finish\_sase\_0\_19\_1\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/finish_sase_0_19_1_release.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/finish_sase_0_19_1_release.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:73cf1614a5fa1760f3e1fc5f | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/finish_sase_0_19_1_release.md

<!-- sase:links:end -->

## Description

The omitted release.yml publish empty-upload guard, explicit stash wheel/sdist check, and Python steward abandonment E2E test are landed on master, a complete sase-core-rs release covering sase-core-revision.txt is published to PyPI, release PR #327 (0.19.1) passes a fresh release.yml rehearsal and merges through a human-approved gate, the live steward train publishes and confirms sase 0.19.1 on PyPI, and independent PyPI and clean-install evidence artifacts are registered.

## Notes

[2026-12-19T05:19:03Z · sase-1zz.6.land] Landing review, 2026-12-19. No prior epic notes, ten notes across all three phase beads, five PROPOSED FOLLOW-UP entries, no NO COMMIT entries. The two orchestration phases expected no source edits, but both closed canceled, so the release remains incomplete. No --epic-symbol entries. All five follow-up outcomes under /sase_new_task policy follow.

* sase-1zz.6.1 #2. Corroborated stale external clones with +1 on sase-20b and recorded DISCOVERED ISSUE on active sase-1yx.8.1. The phase recovered locally, but the described Justfile fallback is absent on cf62396637.
* sase-1zz.6.2 #1. Filed ready small CI task sase-20n for both reproducible lint violations (1100 and 1430 lines). Both originating epics are closed. Filed separate ready large bug sase-20m for the live toobig-bg waiter. Its predecessor appears DONE (dismissed) in a direct lookup. No process was stopped.
* sase-1zz.6.2 #2. Recorded DISCOVERED ISSUE on active dev-q.3.1, whose phase .4 introduced the unlisted _submit_apply_retry in cf62396637. Reproduced the AST failure. The site belongs in src/sase/ace/tui/_proc_producer_sites_actions.py, with the explicit count in test_proc_producer_inventory.py updated too. No duplicate task.
* sase-1zz.6.2 #3. Filed ready small flake sase-20o for the missing waiting header (0.4s holder race, different assertion from sase-1xh) and ready large flake sase-20p for one Macro and five InputArg objects (different from sase-1v2's worker result and sase-1zq's pending task). Both passed serially on the same SHA. CI excerpts and local findings are file:explicit:73cf1614a5fa1760f3e1fc5f.
* sase-1zz.6.3 #1. Declined a standalone retry task. Refreshing, rehearsing, gate-merging, publishing and proving 0.19.1 are outstanding work on this epic, including the canceled .2 and .3 obligations. Keep both release plans open pending that evidence. Include these outcomes in the eventual close note.

[2026-12-19T05:24:24Z · sase-1zz.6.land] Verification and integration handoff at 05:24 UTC, 2026-12-19. Read the linked plan, six governing decisions and the parent choices core_cut=dispatch and merge_approval=gate. Confirmed 6342cebaf4 on origin/master, both workflow guards and Python decide() cases through Rust. All 35 focused tests passed. Ran the exact stash and copy shell steps on local fixtures with gh stubbed, passing 9 distribution combinations and 4 upload subsets. The phase just check 9f909b183427a1173ed80ba3f590e69e exited 1 with nine KNOWN failures. After 1016dc08c4 split relaunch_hold and fixed deferred kill/prefill, all 38 tests in those modules passed. The 46 tests across the oversized modules and snippet actions passed, plus both flake reruns. The inventory node and just toobig still fail.
Reviewed both intervening master commits, earlier 6e096579ad from after epic creation, and master vs the release branch. No duplicate or conflicting release logic. The Snipstop pin advanced from 941b4303 to c362cb16. Core CI 50375179228 and 50440665744, authorized dispatch 50436901193, merge #358 and publication 50440665650 succeeded. Verified v0.46.10 contains c362cb16 and all five unyanked PyPI files. Master ratchet exit 2 indicated pending dependency metadata. During review publish.yml 50447622038 regenerated #327 over cf62396637 and synced pyproject, lock and announcement at 747498ce94. PR ratchet exits 0. Title, prepare and release-core-floor-smoke are green. Fresh release_watch now reports gate_red on Master Gate 50441916346. A rerun cannot clear deterministic lint or inventory errors. No new rehearsal covers 6342cebaf4, PR open, v0.19.1 missing, version JSON HTTP 404, no clean-install proof. No merge, dispatch or release attempted by this lander.
Remaining work requires a repair commit before hosted checks can qualify that SHA, followed by an exact-head approval and the live train. Proposing child epic qualify_and_ship_sase_0_19_1. During resumed landing verify the completed child evidence for the canceled .6.2 and .6.3 scopes and reconcile phase completion normally if required before resuming sase-1zz. Do not force-close or mark either plan done without independent release proof.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.6.land.md) | [sase-1zz.6](sase-1zz.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.land--code][1] | Check whether the active release epic owns the current-master toobig findings and needs evidence recorded. | 2 |
| read-by | [agent:sase-1zz.6.1--3][2] | Need parent epic plan to confirm this phase's close criteria | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.6.1.md

<!-- sase:referenced-by:end -->
