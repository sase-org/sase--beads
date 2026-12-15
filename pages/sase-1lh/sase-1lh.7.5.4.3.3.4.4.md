# Bead: sase-1lh.7.5.4.3.3.4.4 — Finish core variadic portability and observe the compatible release

[Bead Pages](../README.md) / [sase-1lh.7.5.4.3.3.4](sase-1lh.7.5.4.3.3.4.md) / sase-1lh.7.5.4.3.3.4.4

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.7.5.4.3.3.4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.7.5.4.3.3.4.land.md) · **Assignee:** `sase-1lh.7.5.4.3.3.4.4.land`
**Created:** 2026-10-17 21:56:53 EDT · **Closed:** 2026-10-19 08:50:52 EDT
**Plan:** [202610/finish\_portable\_core\_release.md](https://github.com/sase-org/sase--plans/blob/main/202610/finish_portable_core_release.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/finish_portable_core_release.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/finish_portable_core_release.md

<!-- sase:links:end -->

## Description

Repair the introduced macOS openat regression, consume its committed core, and establish the required sase 0.18.0 publication proof.

## Notes

[2026-10-18T03:17:00Z · sase-1lh.7.5.4.3.3.4.4.land] LANDING AUDIT / FOLLOW-UP DISPOSITIONS (2026-10-18 UTC): NOT COMPLETE. Read this epic (no prior own notes), all three children and every note, and plan:202610/finish_portable_core_release.md. Verified core commit 72bf9203758d7986da1cb6d14b5d13f00327de08 and source: both O_CREAT openat calls widen native mode_t losslessly to c_uint; mkdirat/fchmod remain mode_t; 0700/0600, no-follow/exclusive creation, trust checks, umask repair and atomic replacement remain intact. Verified consumer commit ae9f044bb39c22ab5702031b1507249e29a2d4da pins that committed core. ToolRuns aa65464aec20930adefb4ab99a8926a6 (core, 8m52s) and 4be2e7f8e57c29b2db0f2c7e2eb1640a (sase, 24m16s) are both succeeded/exit 0 with complete evidence. Real macOS job 117563429625 now compiles and passes pairing permission, umask, symlink, hard-link and trust tests; Linux/cross-build limitation from phase .1 is resolved for that code, but the entire required macOS job remains red.

INTEGRATION: fetched both origin/master branches; no post-pin sase commits and no post-fix core commits. Reviewed the sole non-epic sase commit since creation, 9526d3bae3 (README and setup/configuration/stats documentation); it does not duplicate or conflict with the portability fix. Reviewed core release branch e74bb0b320fe554681f72c25608cdbfb7d8457f4: contains 72bf9203 and adds only release metadata/changelogs. Sase release branch remains d3f2ba36c7580e1da8ba9a9eaf90016e1da8b1fc, target 0.18.0, still >=0.41.0,<0.42.0 until its reconciler can consume a containing core. No binding/wire changes since the fix, no integration source gap found. Preserve dispatch=yes, visual_flakes=recapture, stale_epics=supersede and release-owner constraints.

FOLLOW-UP TRIAGE: no literal PROPOSED FOLLOW-UP entries on any of this epics three phases. Watch phase .3 note #1 nevertheless identifies an independent actionable blocker: project_stats::snapshot::tests::odd_filenames_and_non_utf8_paths_are_preserved fails at tests.rs:222 with OS 92 Illegal byte sequence writing src/\xff.rs (5171 passed, 1 failed, 4 ignored). Git history proves 733256ede964bc99e46f8ce7faffb690df0c6a49, phase sase-1m3.7.1.2, introduced it before this epic. Used sase_new_task; same-type and all-type searches plus last-week task sweep found no duplicate. Active causal epic sase-1m3.7.1 received a DISCOVERED ISSUE with exact source, suggested filesystem-independent Git-tree fixture, and retained log file:explicit:cf44a5d9c96251754e7b7e5f. Declined a standalone task and absorbing it into another release repair epic because that active epic owns it. Master Gate 39091597244 at ae9f044bb3 is now completed FAILURE, solely shard 7/job 117571155606 with the known PENDING-vs-MISSING link-follow node; corroborated sase-1lr with +1 and an attached failed-job log after duplicate search and current read. Its approved repair exclusion stands. Phase .3 mentioned sase-1mi; it remains READY with distinct adjacent sase-1m9/sase-1l8, no new evidence warrants a duplicate or further report. Earlier parent dispositions remain standing.

RELEASE BLOCKER: phase .3 is canceled, not done. Core #331 remains OPEN; sase #299 OPEN with release-core-floor-smoke failure; GitHub/PyPI still have sase 0.17.1/core 0.41.0 and no 0.18.0/0.42.0. Full CI 39085508146 succeeded on older 933970ce72a5, not current fixed SHA. No release proof or watch exists. Epic symbols are empty. No tracked source edits, no check-full, no forced close, and no plan marked done. Remaining work is a bounded publication observer plus verified closeout after externally owned blockers resolve; no new code repair or commit-before-pin phase is needed. A single medium tale can own this observation and final ancestor audit, with an explicit monitor continuation because a tale has no separate land agent. Its closeout must still demand full publication and containing-macOS proof and reopen/complete canceled phase .3 when that proof arrives.

[2026-10-18T03:29:15Z · sase-1lh.7.5.4.3.3.4.4.land] OBSERVATION START (plan:202610/observe_portable_release_closeout.md): publication proof is still absent, so one bounded watch is starting. No source edits, pin ratchet, merge, core dispatch, version edit, gate weakening, excluded-flake repair, or check-full.

REFRESH: both checkouts were already clean at origin/master; fetch found no post-pin/post-fix commits. sase master FIXED_SHA=ae9f044bb39c22ab5702031b1507249e29a2d4da (chore(core): pin sase-core past the portable openat fix). Pin file and `just ratchet-core-revision --report-only` both match core HEAD 72bf9203758d7986da1cb6d14b5d13f00327de08 (the variadic openat c_uint fix). No post-pin binding/wire drift; the complete current consumer binding cohort is that pin. CORE=0.42.0; do not substitute 0.41.0. Core PR #331 remains OPEN at e74bb0b320fe554681f72c25608cdbfb7d8457f4 (contains 72bf9203; delta is only release metadata). Its macOS job 117563429625 in run 39089637894 is still red on the externally owned stats fixture project_stats::snapshot::tests::odd_filenames_and_non_utf8_paths_are_preserved (OS 92 writing src/\xff.rs); Ubuntu and maturin smoke pass. Causal epic sase-1m3.7.1 still in progress with the prior DISCOVERED ISSUE; no duplicate task created. Sase PR #299 remains OPEN at d3f2ba36c7580e1da8ba9a9eaf90016e1da8b1fc targeting 0.18.0 with obsolete window >=0.41.0,<0.42.0 and failed release-core-floor-smoke. GitHub/PyPI still sase 0.17.1 and core 0.41.0; neither 0.18.0 nor 0.42.0 exists. Master Gate 39091597244 on FIXED_SHA completed FAILURE only in shard 7 / job 117571155606: tests/ace/tui/test_link_follow_seam.py::test_beads_sync_reports_visible_and_missing reports PENDING instead of MISSING — existing sase-1lr, approved repair exclusion; no new +1 this turn. Full CI 39092843619 is in_progress on FIXED_SHA (workflow_dispatch); older Full CI 39085508146 remains green only on 933970ce72a5 and does not cover the pin. Independent flake sase-1mi remains separately tracked with sase-1m9/sase-1l8. Watch phase .3 remains historically canceled; this tale replaces its observer.

PREFLIGHT (exit 0, parsed state line): PYTHONUNBUFFERED=1 NO_COLOR=1 GH_FORCE_TTY=0 tools/release_watch --repo sase-org/sase --version 0.18.0 --fixed-sha ae9f044bb39c22ab5702031b1507249e29a2d4da --await-core-version 0.42.0 --once --dry-run
STATE: 2026-10-18T03:28:21Z stage=watch pypi=absent release_pr=#299:open:stale full_ci=in_flight:1 master_gate=39091597244:failure:ae9f044bb39c publish=39077813839:success core_pypi=0.41.0@2026-10-17T13:03:55Z action=awaiting_core,would dispatch:master_gate_rerun
No --close-bead: an automatic terminal verdict must not close this epic or the tale before the full landing audit.

MONITOR (timeout 14h, no idle timeout, labels WATCHING RELEASE / RELEASE WATCHED, explicit --next closeout continuation, plan:202610/observe_portable_release_closeout.md):
PYTHONUNBUFFERED=1 NO_COLOR=1 GH_FORCE_TTY=0 timeout -k 10m 750m tools/release_watch --repo sase-org/sase --version 0.18.0 --fixed-sha ae9f044bb39c22ab5702031b1507249e29a2d4da --await-core-version 0.42.0 --deadline 12h
The watcher may dispatch its bounded Master Gate rerun and observe the in-flight Full CI; ci_watch still owns the sase merge and core release-plz owns 0.42.0. Follow-up must not restart the watcher. Success requires the full step-3 publication and containing-macOS proof before reopening/completing canceled phase .3 and closing this epic and complete ancestors. Failure records the exact blocker here and leaves incomplete scopes open.

[2026-10-18T12:22:18Z · sase-1lh.7.5.4.3.3.4.4.land--1] WATCH RESULT (plan:202610/observe_portable_release_closeout.md): NOT COMPLETE. Monitor hvbc3h025p89 finished FAILED exit 10 after 8h39m. Verdict FULL_CI_RED (not RELEASED, not a deadline, not a canceled historical watch). Verdict file: /home/bryan/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202610/17/20261017232945/diagnostics/release_verdict.md. Retained log: file:monitor-retained-log:hvbc3h025p89. Watcher was not restarted and no new observation plan was created.

TERMINAL STATE 2026-10-18T12:09:40Z: pypi=absent release_pr=#299:open full_ci=in_flight:1 master_gate=39091597244:success:ae9f044bb39c publish=39121848045:success core_pypi=0.41.0@2026-10-17T13:03:55Z action=verdict:FULL_CI_RED. ci_watch release_reason=heavy_lane_not_green.

PUBLICATION PROOF ABSENT (step 3):
- sase 0.18.0: PyPI still 0.17.1; GitHub release v0.18.0 missing. PR #299 OPEN at 572431efe0f07c8a24cb552217c81ba656075d71, mergeState=UNSTABLE, release-core-floor-smoke=FAILURE. Publish runs 39097565837 and 39121848045 concluded success with build/publish SKIPPED, so they do not prove publication.
- core 0.42.0: PyPI still 0.41.0; GitHub v0.42.0 missing. PR #331 OPEN; head advanced to 4d4c7712ba17e9c582fae907008333080c6a9fd4 (ahead of 72bf9203758d7986da1cb6d14b5d13f00327de08 by the release-metadata commit only; behind_by=0 so the portability fix is still contained). macOS CI run 39126254138 is in_progress at watch follow-up time. Last completed containing macOS job remains 117563429625 in run 39089637894, still red on the externally owned stats fixture. Isolated wheel/contract validation and unpinned `uv pip install --refresh sase` were not run because publication does not exist.

WATCH-STOPPING FULL_CI_RED (max_red_full_ci=2) on FIXED_SHA ae9f044bb39c22ab5702031b1507249e29a2d4da, despite earlier green Full CI covering that SHA (39092843619, 39097854068, 39112297316):
- 39104985574 failure: full / test (3.12) job 117611242219 and full / test (3.14) job 117611242206. Nodes: tests/ace/tui/test_agent_archive_column_app.py::test_J_switches_to_the_pulse_and_enter_returns_to_the_inbox (archive vs inbox), tests/ace/tui/widgets/decks/test_deck_spread_pilot.py::test_files_ctrl_j_scrolls_page_anchor_to_top (5s wait_for_anchor_scroll), tests/tool/test_observe.py::test_identical_contents_in_two_checkout_paths (maintenance.lock copytree race).
- 39120426524 failure: full / test (3.12) job

… and 2218 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1lh.7.5.4.3.3.4.4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.7.5.4.3.3.4.4.land.md) | [sase-1lh.7.5.4.3.3.4.4](sase-1lh.7.5.4.3.3.4.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:13s][1] | Classify bead type of an agent lane that started a wait monitor (zero-weight monitor research) | 1 |
| read-by | [agent:sase-1lh.7.5.4.3.3.4.4.1][2] | Need parent epic DECISIONS for phase work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.13s/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.7.5.4.3.3.4.4.1/README.md

<!-- sase:referenced-by:end -->
