# Bead: sase-1zz.4 — Publish sase-core, abandon burned v0.19.0, refresh PR

[Bead Pages](../README.md) / [sase-1zz](README.md) / sase-1zz.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.4` · **Size:** medium
**Created:** 2026-12-17 16:41:36 EST · **Closed:** 2026-12-18 02:10:35 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

## Description

core-release-and-rehearse: orchestration and verification only (no repo commits expected); verify Master Gate and sase-core CI are green, cut or wait for the sase-core-rs PyPI release covering sase-core-revision.txt, confirm the live steward abandons burned v0.19.0, verify install-smoke, refresh PR #327 via publish.yml, and pass a full rehearse-mode release.yml run on the release branch.

## Notes

[2026-12-18T04:42:33Z · sase-1zz.4--6] PROPOSED FOLLOW-UP: Fix sase run / sase agent wait -a startup race. sase run spawns detached run_agent_runner and prints 'Agent started (PID ...)' ~0.8-1s before the child finishes Python startup (_BOOT_CODE_IDENTITY, imports) and writes agent_meta.json / submitted_prompt.md. Calling 'sase agent wait -a' immediately after 'sase run' therefore scans zero artifacts and exits 0 with 'nothing to wait for: no matching agents are currently running' while the child is still starting. Observed deterministically across all 4 exercise-legs in release.yml rehearse run 50210213481 (https://github.com/sase-org/sase/actions/runs/50210213481) and reproduced locally. Consider seeding bootstrap agent_meta.json in the spawner before returning or making sase agent wait account for in-flight spawns.

[2026-12-18T04:42:41Z · sase-1zz.4--6] PROPOSED FOLLOW-UP: Refresh 29 drifted TUI/pager PNG visual snapshots reported by advisory qualify-ci / visual-test job 154857774229 in release.yml rehearse run 50210213481 (https://github.com/sase-org/sase/actions/runs/50210213481/job/154857774229, report artifact 17189713984): 1475 passed, 1 skipped, 29 drifted (agents_deck_*, agents_jump_panel_*, agents_runner_slot_waits*, agents_tribe_panel_*, agents_waiting_session_child_120x40, models_panel_*, prompt_model_*, question_copy_panel_*, history_past-frame_dark_60x30). Advisory only; did not block qualify.

[2026-12-18T07:10:28Z · sase-1zz.4--c] PROPOSED FOLLOW-UP: Fix flaky test tests/ace/tui/test_link_follow_entry_points.py::test_matrix_closed_epic_via_links_panel. Failed in Master Gate run 50235626949 attempt 1 (https://github.com/sase-org/sase/actions/runs/50235626949, test (3) job 154936099001 on aa98cadc0ab5e6e724a4d1a9e2a8775493bb16ad) at line 357 with AssertionError: assert 'id:alpha-open' == 'id:alpha-1 id:alpha-1.*' (selected_entry_target updated before host_limit_query settled under xdist worker load), then passed cleanly on unchanged commit in attempt 2 (test (3) job 154962105089, 8587 passed).

[2026-12-18T07:10:35Z · sase-1zz.4--c] Completed core-release-and-rehearse verification (no repo commits; sase bead epic-symbols sase-1zz.4 confirmed empty).

Verified runs and state:
- sase-core master (8203e7cd424b04031803f9305e06fecda59fe317): CI run https://github.com/sase-org/sase-core/actions/runs/50197889628 (success); Release-plz cut https://github.com/sase-org/sase-core/actions/runs/50187174258 and publish https://github.com/sase-org/sase-core/actions/runs/50197889626 -> published sase-core-rs==0.46.9 (all 5 unyanked dists on PyPI covering sase-core-revision.txt).
- Live release-steward runs https://github.com/sase-org/sase/actions/runs/50198187582 and https://github.com/sase-org/sase/actions/runs/50207862164 abandoned burned v0.19.0 ([ABANDONED] v0.19.0 draft + abandoned observation asset; sase==0.19.0 PyPI HTTP 404).
- install-smoke run https://github.com/sase-org/sase/actions/runs/50191931977 passed on ubuntu-latest and macos-latest and closed #335.
- sase master: prior Master Gate https://github.com/sase-org/sase/actions/runs/50227939850 on 5854e7dcd15db87c1a32792be1e80658375fcefc (11/11 success); current origin/master HEAD aa98cadc0ab5e6e724a4d1a9e2a8775493bb16ad Master Gate https://github.com/sase-org/sase/actions/runs/50235626949 attempt 2 (11/11 success, including rerun test (3) job 154962105089 after attempt 1 single-test flake recorded in PROPOSED FOLLOW-UP #3).
- Full rehearse-mode release.yml run https://github.com/sase-org/sase/actions/runs/50231485257 on release-please--branches--master (head 7fe6ea84455c30d2e3275e857974fd576b7ca86e via publish.yml https://github.com/sase-org/sase/actions/runs/50230127794, candidate-340a7fa6a5ce07eebfed4da1fa48a149, sase-core-rs==0.46.9):
  - Blocking jobs + verify-only publish ALL success: identity (154922322400), build (154922892723), 4/4 exercise-legs (ubuntu sdist 154923231351, ubuntu wheel 154923231480, macos sdist 154923231434, macos wheel 154923231376), exercise (154924118411, 4/4 legs green), qualify-prepare (154923231284), qualify-ci / prepare (154923437202), qualify-ci / build-core (154923598171), qualify-ci / lint (154926723378), qualify-ci / test (3.12) (154926723339), qualify-ci / test (3.13) (154926723418), qualify-ci / test (3.14) (154926723324), qualify (154958677068, verdict=pass), publish (154958925017, verify-only upload plan for sase-0.19.1-py3-none-any.whl & sase-0.19.1.tar.gz).
  - Advisory jobs: ace-page-group-isolation (154926723343) success, perf-floors (154926723554) success, tutorial-tests (154926723367) success, visual-test (154926723287) failure (1477 passed, 1 skipped, 29 drifted PNGs — already in PROPOSED FOLLOW-UP #2; overall run conclusion reflects advisory visual-test only).
- Refreshed PR #327 (https://github.com/sase-org/sase/pull/327, chore(master): release 0.19.1): publish.yml https://github.com/sase-org/sase/actions/runs/50243695996 (success: release 154962111259, sync-release-metadata 154963355421) refreshed release-please--branches--master to head SHA 0207c2468e1958cddcb50bd32cf3a4ad755aba36 (ahead=2, behind=0 vs aa98cadc0ab5e6e724a4d1a9e2a8775493bb16ad, mergeStateStatus=CLEAN). All 3 merge-gate checks green on 0207c2468e1958cddcb50bd32cf3a4ad755aba36: PR Title https://github.com/sase-org/sase/actions/runs/50244159911 (Conventional PR title 154963641996: success) and CI https://github.com/sase-org/sase/actions/runs/50244159976 (prepare 154963643182: success, release-core-floor-smoke 154963643319: success).
- Note for sase-1zz.5: scheduled install-smoke runs at 07:26 UTC; before the 09:00 UTC daily merge window, stale scheduled install_broken outranks waiting in release_watch, whereas after 09:00 UTC releasable outranks secondary install_broken (and a green 07:26 UTC scheduled run will clear install_broken entirely).

## Dependencies

- **Depends on:** [sase-1zz.2](sase-1zz.2.md) ✓ · ⧖ 2026-12-17
- **Depends on:** [sase-1zz.3](sase-1zz.3.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1zz.5](sase-1zz.5.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.4.md) | [sase-1zz.4](sase-1zz.4.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1b0e21d`](https://github.com/sase-org/sase/commit/1b0e21d8c842dde9b377d33490559a32451fcc69) | fix(tests): mock launch\_selection target availability in agy effort tests | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 19:36:07 EST |
| sase | [`473691b`](https://github.com/sase-org/sase/commit/473691b10aba4234f62a323d787efb8f86cfcb00) | fix(release): accept refs/tags/ prefix in sealed manifest abandonment check | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 20:02:51 EST |
| sase | [`27fb454`](https://github.com/sase-org/sase/commit/27fb4546e337836fad4257441ae5f3c32baf915f) | fix(release): skip release-run attempt check for abandoned and veto observations | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 21:14:27 EST |
| sase | [`5854e7d`](https://github.com/sase-org/sase/commit/5854e7dcd15db87c1a32792be1e80658375fcefc) | fix(release): wait for prompt artifacts before agent wait and list in exercise\_release | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 23:52:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zz.2][1] | Verify sase-1zz.4 depends on sase-1zz.2 without modification | 1 |
| read-by | [agent:sase-1zz.4--1][2] | Need phase scope, design file, and decisions for continuation | 1 |
| read-by | [agent:sase-1zz.4--3][2] | Check phase instructions, notes, and status for sase-1zz.4 | 1 |
| read-by | [agent:sase-1zz.4--6][2] | Inspect Done When criteria, prior notes, and failure policy for sase-1zz.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.4.md

<!-- sase:referenced-by:end -->
