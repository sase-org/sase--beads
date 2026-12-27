# Bead: sase-23j.1.3 — Keep the window quiet and confirm the publication

[Bead Pages](../README.md) / [sase-23j.1](sase-23j.1.md) / sase-23j.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23j--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.md) · **Assignee:** `sase-23j.1.3` · **Size:** medium
**Created:** 2026-12-22 20:28:24 EST
**Plan:** [202612/ship\_sase\_0\_20\_0.md](https://github.com/sase-org/sase--plans/blob/main/202612/ship_sase_0_20_0.md)

## Description

carry-release: coordinate the chosen pause across qualification and publication, undo it and record independent PyPI proof on sase-23j. No commit is expected because this phase only coordinates and verifies.

## Notes

[2026-12-23T05:06:10Z · sase-23j.1.3] Started 04:59 UTC Dec 23. Deadline 16:59 UTC Dec 24.

STATE at 05:05 UTC: sase 0.20.0 is not on PyPI (404). PR 327 is open at fac830fa86, 4 commits behind master 047d72602f. The core cut has not happened (PyPI latest sase-core-rs 0.46.14). Qualify (sase-1zz.6.4.2) is live, waiting on Full CI 51249046847 and two sase-core CI runs. Publish waits for qualify.

HOLDS: none armed, per natural_gap. sase agent hold list is empty.

WATCH: one zero-weight monitor polls every 10 minutes. It exits on train start, PR 327 closed unmerged, a release bead closed without success, a BLOCKER note on sase-23j, any other new note there after 4 hours, no live release owner for an hour, a merge with no train after 6 hours, or the deadline. Script: /home/bryan/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202612/22/20261222203114/release_window_watch.py

LEFT: after train start, watch again with --until published. Then do the independent PyPI proof in step 3 of the plan's carry-release section, record it on sase-23j, and close this bead.

[2026-12-23T10:49:21Z · sase-23j.1.3--1] PROPOSED FOLLOW-UP: Two test flakes seen in ToolRun 68ad1e6f0573500ffbc550b34f370d0b, neither caused by the startup import repair. (1) tests/ace/tui/test_statistics_view_number_select_late_workers.py::test_picker_commit_ignores_late_footprint_card_after_tab_change compares a Range label with minute precision and failed when the clock rolled from 05:37 to 05:38 mid-test. It passed 3 of 3 alone. No bead tracks it; freezing the clock should fix it. (2) test_refresh_warmup_gc.py retains one DetailHeaderSummary in 5 of 16 single-test runs on clean f62ea16264, a different signature from sase-21j and sase-1zq. Evidence is on sase-21j.

[2026-12-23T10:49:54Z · sase-23j.1.3--1] STATE at 10:50 UTC Dec 23: the first watch ended on qualify's BLOCKER (sase-23j note 5), the startup import budget. Nobody owned the repair, so this phase made it, one commit with the subject "fix(bead): keep commit-message code off the TUI startup path". sase 0.20.0 is not on PyPI. PR 327 is open at 5beca636f7. Core 0.47.0 is not published. No holds. WATCH: same script and deadline (16:59 UTC Dec 24), now with --repair, so it also exits when Master Gate finishes on a commit containing the repair. LEFT: post the repair SHA and gate result on sase-23j, watch for the train, then for publication, then do the step 3 PyPI proof.

[2026-12-23T11:27:53Z · sase-23j.1.3--2] STATE at 11:26 UTC Dec 23: the startup import repair landed as 1c129621e7 and its Master Gate passed, https://github.com/sase-org/sase/actions/runs/51313951148. Posted on sase-23j for qualify. PR 327 is open at 5beca636f7 and behind master. sase 0.20.0 and sase-core-rs 0.47.0 are not on PyPI. No holds. WATCH: same script and deadline (16:59 UTC Dec 24), --until train, now without --repair. LEFT: watch for the train, then for publication, then do the step 3 PyPI proof, record it on sase-23j and close this bead.

[2026-12-23T13:31:01Z · sase-23j.1.3--3] PROPOSED FOLLOW-UP: tests/pager/test_rendered_link_contract.py::test_screenshot_plan_and_capture_paths_follow_through_real_labels failed once at line 153 (screen.document is not document) in a full fast suite of 8 concurrent shards with 24 workers on 6e1d134fc6, then passed 5 of 5 alone. Not caused by the timezone repair. Closed bead sase-zr.7.1.1.5.2 mentions the same flake. sase-19l (closed) and sase-1sf (open) cover neighbouring tests in the pager link area. Check those before filing.

[2026-12-23T13:31:02Z · sase-23j.1.3--3] STATE at 13:35 UTC Dec 23: the second watch ended on qualify's note 16 on sase-23j, a test from sase-23l.8 that fails on UTC runners. Nobody owned it, so this phase repaired it, test only, with the subject "test(bead): give the change hook subprocess the pinned timezone". sase 0.20.0 and sase-core-rs 0.47.0 are not on PyPI. PR 327 is open at 5beca636f7 and behind master. No holds. WATCH: same script and deadline (16:59 UTC Dec 24), --until train, with --repair for the new subject. LEFT: post the repair SHA and gate result on sase-23j, watch for the train, then for publication, then do the step 3 PyPI proof.

[2026-12-23T14:04:19Z · sase-23j.1.3--4] STATE at 14:05 UTC Dec 23: the timezone test repair landed as d73f65f24dcb18671fec47ff97a0d0029108ceb6 and its Master Gate passed, https://github.com/sase-org/sase/actions/runs/51344798092. Posted on sase-23j for qualify. PR 327 is open at 5beca636f7 and behind master. sase 0.20.0 and sase-core-rs 0.47.0 are not on PyPI, and today's core daily cut has not appeared. Recent cuts arrived between 13:44 and 17:09 UTC. No holds. WATCH: same script and deadline (16:59 UTC Dec 24), --until train, now without --repair. LEFT: watch for the train, then for publication, then do the step 3 PyPI proof, record it on sase-23j and close this bead.

[2026-12-23T17:06:21Z · sase-23j.1.3--5] STATE at 17:10 UTC Dec 23: the watch ended on notes 27 and 29 on sase-23j. (1) The two bead-change e2e tests belong to sase-23l.land, which has the fix in its workspace. (2) The daily core cut merged core PR 363 at 15:52 UTC and tagged v0.47.0 at 0c86fb878e, but publication failed. maturin 1.17.0 makes the sdist job hang every time (PyO3/maturin#3439). Nobody owned it, so this phase repaired it in sase-core with the subject "ci(release): pin maturin so a tagged release can be published". The push should publish 0.47.0 and give core master a new CI run. sase 0.20.0 and sase-core-rs 0.47.0 are not on PyPI. PR 327 is open at 5beca636f7, 11 behind. No holds. WATCH: same script and deadline (16:59 UTC Dec 24), --until train, now with a new --core-repair option for that subject. LEFT: post the core repair result on sase-23j, watch for the train, then for publication, then do the step 3 PyPI proof, record it on sase-23j and close this bead.

[2026-12-23T18:05:39Z · sase-23j.1.3--6] Dec 23 18:10 UTC, sase-23j.1.3--6. The core repair 7d6e2daffbfafda23f0396afb8f7765ede0a8290 landed. Its sdist built in 21 s with maturin 1.16.0. Core CI 51390204605 is red after 2 attempts because no macOS runner arrived. Bryan was asked to approve one rerun through gate custom-ca29edd6-004b-4c9b-884c-876703ea8009. Release-plz 51390204483 attempt 2 is building the macOS wheel, and 0.47.0 is not on PyPI yet. The watcher has a new option, --core-ci-known '<run url> attempt <n>', which skips one reviewed failure and still reports a later attempt. It is staged again with the same deadline, 2026-12-24T16:59:00+00:00.

[2026-12-23T18:10:17Z · sase-23j.1.3--6] Update, Dec 23 18:11 UTC, sase-23j.1.3--6. Bryan approved the gate at 18:06 UTC, so it is no longer an open question. Core CI 51390204605 is on attempt 3. If macOS starves again, a new gate is needed. The staged watcher command carries doubled quotes on its two core arguments. The script now strips them, and the exact staged command was run once with --once and read the core state correctly. When staging it again, quote each argument once.
PROPOSED FOLLOW-UP: sase monitor stop on a staged monitor exits 0 with changed=false and leaves it staged, so an agent cannot withdraw a wrong start. In the same turn sase monitor show took over 25 s, and show plus list ran past 2 minutes.

[2026-12-23T18:48:29Z · sase-23j.1.3--7] Dec 23 18:55 UTC, sase-23j.1.3--7. sase-core-rs 0.47.0 is on PyPI with all five files. Core CI 51390204605 attempt 3 starved: the macOS job never got a runner. Gate custom-3db56965-989f-4705-9cf3-d47918564227 asks Bryan to choose series, once or decline, and expires about 16:35 UTC Dec 24. "series" writes core_ci_rerun_approval.json next to the watcher script. While that file is valid, the watcher reruns starved core CI itself, at most 12 times and until 16:59 UTC Dec 24, and it still exits on a real test failure. The logic is in core_ci_rerun.py in the same directory. The watcher is staged again with the same deadline, 2026-12-24T16:59:00+00:00, and --core-ci-known set to attempt 3.
PROPOSED FOLLOW-UP: the runner starvation retry in sase-core stops at MAX_ATTEMPTS=2 and reruns within a minute, so a macOS shortage longer than 30 minutes leaves core master CI red until someone acts. Nothing scheduled reruns ci.yml. A higher cap with a delay, or a scheduled heal for CI, would fix it.

[2026-12-23T18:49:37Z · sase-23j.1.3--7] Dec 23 18:50 UTC, sase-23j.1.3--7. Bryan answered gate custom-3db56965-989f-4705-9cf3-d47918564227 with series, so it is no longer an open question. Attempt 4 is queued and counts as rerun 1 of 12. core_ci_rerun_approval.json exists and the watcher reads it as usable.

[2026-12-23T21:45:47Z · sase-23j.1.3--8] Dec 23 21:55 UTC, sase-23j.1.3--8. DONE: core CI is green at 7d6e2daffb (51390204605 attempt 4) and sase-core-rs 0.47.0 is complete on PyPI, so the core repair is finished and --core-repair and --core-ci-known are dropped. Gate custom-3db56965-989f-4705-9cf3-d47918564227 was answered (series) and needs nothing more. One of the 12 reruns was used.
The watch ended on sase-23j #45, a lost monitor interrupt that nobody owned. This phase repaired it in src/sase/monitor with the subject "fix(monitor): answer an interrupt that arrives after settlement". Evidence is on sase-23j.
STATE: Master Gate is green at c75fce7073. Full CI 51413838857 on 0fb1fca409 failed on this race (3.13) and on sase-1z9 (3.12). PR 327 is open at 09429aa3c1, two commits behind. No holds. sase 0.20.0 is not released.
WATCH: same script and deadline (16:59 UTC Dec 24), --until train, now with --repair for that subject. LEFT: post the landed SHA and its Gate on sase-23j, watch for the train, then for publication, then do the step 3 PyPI proof, record it on sase-23j and close this bead.

[2026-12-23T22:12:56Z · sase-23j.1.3--9] Dec 23 22:15 UTC, sase-23j.1.3--9. DONE: the monitor interrupt repair landed as 0da578002c337086473591c5820c01777904f0d5, the current master tip, and Master Gate https://github.com/sase-org/sase/actions/runs/51446013754 passed all 11 jobs on it. Posted on sase-23j

… and 37468 more characters

## Dependencies

- **Depends on:** [sase-23j.1.2](sase-23j.1.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23j.1.4](sase-23j.1.4.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23j.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md) | [sase-23j.1.3](sase-23j.1.3.md) | 19 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1c12962`](https://github.com/sase-org/sase/commit/1c129621e71d927cd86454feaa69bee67cf160b5) | fix(bead): keep commit-message code off the TUI startup path | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-23 05:51:21 EST |
| sase | [`d73f65f`](https://github.com/sase-org/sase/commit/d73f65f24dcb18671fec47ff97a0d0029108ceb6) | test(bead): give the change hook subprocess the pinned timezone | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-23 08:32:40 EST |
| sase-core | [`sase-core@7d6e2da`](https://github.com/sase-org/sase-core/commit/7d6e2daffbfafda23f0396afb8f7765ede0a8290) | ci(release): pin maturin so a tagged release can be published | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-23 12:07:30 EST |
| sase | [`0da5780`](https://github.com/sase-org/sase/commit/0da578002c337086473591c5820c01777904f0d5) | fix(monitor): answer an interrupt that arrives after settlement | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-23 16:48:10 EST |
| sase | [`9c31608`](https://github.com/sase-org/sase/commit/9c316084a6ca58395954c5b4ee17e7b6a0605d1b) | ci(master-gate): build the core wheel with the dev-update profile | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-24 00:33:24 EST |
| sase | [`4f1f90a`](https://github.com/sase-org/sase/commit/4f1f90a2c75256062cebf24c40f76fea94a89ff0) | test(ace): wait for bead rows before following a link | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-24 04:17:39 EST |
| sase-core | [`sase-core@022cbcd`](https://github.com/sase-org/sase-core/commit/022cbcdc89714230a4ffc2554401427cbf5d49c6) | refactor: clear the Clippy errors that Rust 1.101 adds | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-24 14:06:09 EST |
| sase | [`f36653c`](https://github.com/sase-org/sase/commit/f36653c33ee42cc00cf4af409995b1f8135af961) | fix(llm-provider): keep agent invocation out of TUI startup | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-24 14:06:44 EST |
| sase | [`b3c5a94`](https://github.com/sase-org/sase/commit/b3c5a940274e33f669dd68cf36a7bd2c9f1f2922) | test: point staged custody consumers at the renamed helper | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-25 09:08:50 EST |
| sase | [`191388f`](https://github.com/sase-org/sase/commit/191388f33f80419d1c198f8fe5d3374a568235d4) | fix(commit): keep agent metadata readable while a commit updates it | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-25 10:47:42 EST |
| sase | [`f9e5d30`](https://github.com/sase-org/sase/commit/f9e5d30496036dd7091a8c963fbb729119af6ce8) | test(mobile): stop patched helpers from leaking into other tests | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-25 14:41:07 EST |
| sase | [`033ee5e`](https://github.com/sase-org/sase/commit/033ee5e0109aa41886e87c6ea80c88a32fefa37f) | test(tui): pin the range clock in the late Statistics worker tests | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-25 16:21:27 EST |
| sase | [`dd52ad9`](https://github.com/sase-org/sase/commit/dd52ad9cb39a6d9613433153e0faf476b04eb6a5) | test(tui): keep the refresh panel usage worker waiting under load | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-26 10:01:03 EST |
| sase | [`6c25a9a`](https://github.com/sase-org/sase/commit/6c25a9a6befe4997b69e0ce8afb6317a517b923e) | test: stop the footprint flush thread between tests | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-26 12:28:37 EST |
| sase | [`3ffc167`](https://github.com/sase-org/sase/commit/3ffc167ab4810b9548340e2258ca1765540357b2) | test: give command substitution tests a fresh command cache | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-26 13:13:37 EST |
| sase | [`bfc3ac4`](https://github.com/sase-org/sase/commit/bfc3ac45f41f0541f09c1870cd6332a0b2d9185b) | test: wait for the definition finder to finish mounting | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-26 14:37:40 EST |
| sase | [`246d864`](https://github.com/sase-org/sase/commit/246d864c2f501692e799d35db377d2e91ac2a401) | fix(tui): probe the Files deck again once it has a size | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-26 23:29:16 EST |
| sase | [`5b4c011`](https://github.com/sase-org/sase/commit/5b4c0114f553a7da5d61330528375879261bbb8a) | test(tui): refresh the Statistics help screenshot | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-27 03:29:12 EST |
| sase | [`35a400b`](https://github.com/sase-org/sase/commit/35a400bf55befc71f2b938f748bc88a543b350bb) | test: stop two tests from failing Master Gate | [sase-23j.1.3](sase-23j.1.3.md) | 2026-12-27 09:14:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--1][1] | Read the carry phase's latest notes | 2 |
| read-by | [agent:sase-23j.1.3--2][1] | Continue this phase from its latest note | 1 |
| read-by | [agent:sase-23j.1.3--3][1] | Resume carry-release from its latest note | 1 |
| read-by | [agent:sase-23j.1.3--5][1] | Continue the carry-release phase from its latest note | 1 |
| read-by | [agent:sase-23j.1.3--6][1] | Check carry-release phase state | 1 |
| read-by | [agent:sase-23j.1.3--7][1] | Continue the carry-release phase from its latest note | 1 |
| read-by | [agent:sase-23j.1.3--8][1] | Continue carry-release from its latest note | 4 |
| read-by | [agent:sase-23j.1.3--d][1] | Check this phase's own latest notes before taking ownership of the Gate timeout | 2 |
| read-by | [agent:sase-23j.1.3--e][1] | Confirm the state note | 2 |
| read-by | [agent:sase-23j.1.3--g][1] | Resume carry-release from its latest note | 3 |
| read-by | [agent:sase-23k.1.land][2] | Find the owner of the startup import budget failure before filing anything | 1 |
| read-by | [agent:sase-23l.land][3] | Find who owns the test_bead_change_e2e gate failure before landing a fix | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.land/README.md

<!-- sase:referenced-by:end -->
