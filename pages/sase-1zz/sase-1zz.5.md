# Bead: sase-1zz.5 — Merge release PR, publish through the steward train, and verify sase on PyPI

[Bead Pages](../README.md) / [sase-1zz](README.md) / sase-1zz.5

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.5` · **Size:** medium
**Created:** 2026-12-17 16:41:36 EST · **Closed:** 2026-12-18 20:36:11 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

## Description

publish-and-verify: release execution, verification, and artifact registration only (no repo commits expected); confirm the steward reports PR #327 releasable (waiting for the 09:00 UTC daily cadence window if needed), merge via the approved path, monitor release_watch --until-released to PyPI confirmation, verify digests, provenance, GitHub release state, and clean isolated install, and register evidence artifacts.

## Notes

[2026-12-18T07:21:20Z · sase-1zz.5] Phase 5 turn 1: master moved aa98cad->c3379ac after phase-4 refresh, so steward reports waiting (stale head, pin unchanged 1185cad). Dispatched bare publish.yml run 50247328155 to refresh PR #327; watching via monitor.

[2026-12-18T07:32:35Z · sase-1zz.5] Phase 5 turn 2: publish run 50247328155 succeeded; PR #327 refreshed 0207c246->e7db93a1 (master c3379ac). All 3 merge-gate checks green on e7db93a1 (title, prepare, release-core-floor-smoke 2m49s). Steward now primary=install_broken (pre-09:00-UTC, expected per phase-4 note); after 09:02 UTC expect releasable. Awaiting bvyk18 follow-up to sleep to cadence window then gate the merge.

[2026-12-18T07:37:51Z · sase-1zz.5] Phase 5 turn 3: gate links ready. Master Gate on c3379ac run 50246709363 success; sase-core-rs 0.46.9 complete on PyPI (5 dists); PR #327 OPEN CLEAN at e7db93a1; rehearse run 50231485257. NOTE: monitor bvyk18 stuck in staged state (never launched, pid null) and blocks lane sase-1zz.5, so no new monitor can start; remaining waits must ride reminder wake-ups or lane must clear. Next: after 09:02 UTC confirm release_watch releasable, then raise merge gate per plan.

[2026-12-18T08:45:31Z · sase-1zz.5] Phase 5: master moved c3379ac->0e7365c36c; steward flipped to waiting/stale-head. Dispatched publish run 50259598266 to refresh PR #327 again.

[2026-12-18T08:58:11Z · sase-1zz.5] Phase 5: Master Gate run 50259021868 on 0e7365c failed only test_link_follow_entry_points::test_matrix_closed_epic (same xdist flake triaged in sase-1zz.4 note #3, 8587 passed). Ran steward exact rerun argv (gh run rerun 50259021868 --failed), one attempt per qualification policy.

[2026-12-18T09:17:28Z · sase-1zz.5] Phase 5: cleared own stale staged handoff for bvyk18 (staged 07:21 UTC, never launched, payload fully realized inline: publish 50247328155 watched to success, checks verified green). Backup at /tmp/bvyk18-handoff-staged-backup.json. sase monitor stop refuses staged monitors and the pending handoff blocked sase gate create --turn for the merge_approval gate.

[2026-12-18T09:18:01Z · sase-1zz.5] Phase 5: steward releasable for PR #327 (head 105ee465, secondary install_broken non-blocking). Master Gate attempt-2 green after one steward-proposed rerun of known flake. Merge_approval gate staged (custom-5e15854f): approve runs gh pr merge 327 -R sase-org/sase --merge --match-head-commit 105ee465bf817876111561d1f1e94e0afb1a214a.

[2026-12-19T01:35:37Z · sase-1zz.5] PROPOSED FOLLOW-UP: Restore the core release and refresh #327 before retrying publication — the last merge-capable cut https://github.com/sase-org/sase-core/actions/runs/50314169496 failed on the known sase-1vv timing flake (agent_scan::index::tests::query_cache::identical_revalidate_is_cheaper_than_cold_decode, warm 36.218347 ms vs cold 17.65454 ms, 6720 passed and 1 failed, https://github.com/sase-org/sase-core/actions/runs/50326999420/job/155244459478). Later run 50399386334 skipped merge. Core PR https://github.com/sase-org/sase-core/pull/358 now has green checks, but ratchet_core_pin --check --ref origin/master still reports CORE_LAG for 941b4303bfc8be9024dc718bb85fd62d9da17192 (newest complete 0.46.9). Metadata sync https://github.com/sase-org/sase/actions/runs/50397052047/job/155492823441 failed, leaving #327 at e9c82da5 with 0.44.2 missing 95/1023 bindings (https://github.com/sase-org/sase/actions/runs/50397993741/job/155492830189). After a successful cut, refresh metadata, recheck eligibility and require approval for the new SHA. Exact local tools/release_watch --once --json on 2026-12-19 UTC matches scheduled steward run 50421537213: {"blocker_duration_uncertain":true,"details":"core-cut failed (CORE_CUT_RED check=cargo_fmt_+_clippy_+_test_(ubuntu-latest) run=https://github.com/sase-org/sase-core/actions/runs/50326999420 attempt=1); steward does not multiply its retry","evidence":[],"primary":{"check":"CORE_CUT_RED check=cargo_fmt_+_clippy_+_test_(ubuntu-latest) run=https://github.com/sase-org/sase-core/actions/runs/50326999420 attempt=1","kind":"core_cut_red"},"process_exit":0,"schema_version":2,"secondary":[]}

[2026-12-19T01:35:54Z · sase-1zz.5] PROPOSED FOLLOW-UP: Split src/sase/bead/relaunch_hold.py to restore Master Gate lint — on clean origin/master 85f9a315996ef906c9306fd1c99120d664dff548, just toobig reproduces the only line-limit violation from https://github.com/sase-org/sase/actions/runs/50425379773/job/155585771502 (1192 lines, limit 1000). Related work is in active epic sase-209. No matching task found. Recheck this before attempting a release approval.

[2026-12-19T01:36:11Z · sase-1zz.5] Verified 2026-12-19 UTC that tools/release_watch --once --json and https://github.com/sase-org/sase/actions/runs/50421537213 agree on core_cut_red (sase-1vv). PR https://github.com/sase-org/sase/pull/327 remains open on e9c82da5dbc2c8c1b167fc460ac79e37b7066695, different from the prior gate SHA 105ee465. No v0.19.1 GitHub release, PyPI 0.19.1 JSON returned HTTP 404. No merge, publication, install or release evidence registration. Recorded two proposed follow-ups with the full steward verdict and clean-base lint reproduction. No phase epic symbols remain.

## Dependencies

- **Depends on:** [sase-1zz.4](sase-1zz.4.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.5/README.md) | [sase-1zz.5](sase-1zz.5.md) | 0 |
