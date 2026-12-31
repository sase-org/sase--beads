# Bead: sase-26h.1.13 — Refuse scheduled agents without a standing task

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.13

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.13` · **Size:** small
**Created:** 2026-12-27 23:42:14 EST · **Closed:** 2026-12-31 11:08:21 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

require: refuse agents proposed by a scheduled job that names no standing task, behind a sunset flag that keeps the old behavior reachable.

## Notes

[2026-12-31T12:42:10Z · sase-26h.1.13] PROPOSED FOLLOW-UP: Corroborate sase-1up (test_run_configured_chop_once_records_unresolved_secret_as_check_error) — failed once during targeted pytest (assert "skipped" == "check_error") because patch.dict("os.environ", {}, clear=True) drops SASE_HOME so probe_writer observes the host ~/.sase/locks/code-swap-v2.lock during a live code swap; passed immediately on rerun.

[2026-12-31T12:44:16Z · sase-26h.1.13] Phase require (sase-26h.1.13) summary: (1) Audited all enabled scheduled jobs across athena, apollo, and hypnos (chezmoi origin/master 74e9f8dd sase*.yml, live ~/.config/sase/, default_config.yml, sase-bob, sase-telegram, bugyi-chops, sase axe job doctor): only run_every/toobig_split (standing: file-size), run_every/release_watch[bob-cli] (standing: release, runs.review: each), and refresh_docs/refresh_docs (standing: docs) emit proposed_launches, all three already have standing: and no runs.observe; zero enabled jobs on any machine would be refused. (2) Created sunset flag scheduled_agents_require_standing_task via sase flag new (flag bead sase-29v, remove_by 2027-03-31 / 0.22.0) and synced sase.schema.json. (3) Scheduled proposed_launches without standing: now refuse with action_failed, clear error naming standing: and sase standing new, once_per release, and one standing notification per job (standing:no-standing-task:<routine>/<base_job>); flag off restores prior warn-and-launch; non-scheduled runs (sase axe job run, TUI manual), no-proposal runs, dry runs, observe mode, mentors, hooks, Bob dispatch, and recovery agents are unchanged. Updated sase axe job doctor for both flag states. (4) Updated scheduler docs and added the final sentence to glossary:standing-task (authorized by glossary_entries=yes; republished via sase memory init). (5) Confirmed zero --epic-symbol entries for sase-26h.1.13; targeted pytest + static/docs/flag/validate checks passed; final just check staged via prepared-completion monitor.

[2026-12-31T12:44:36Z · sase-26h.1.13] PROPOSED FOLLOW-UP: Corroborate sase-200 (git rebase --continue fails under GIT_EDITOR=false) — managed bead sync during sase bead note resolved semantic conflicts in events/manifest.json and events/streams/sase-26h.1.jsonl cleanly, then aborted on git rebase --continue with "error: there was a problem with the editor 'false'" (log: ~/.sase/bead_push_logs/sync-261231_074320-2889460-8221d6e6.log).

[2026-12-31T14:59:10Z · sase-26h.1.13--2] PROPOSED FOLLOW-UP: Bump sase-core-revision.txt past c8457d30 (dev-4s.1.6 bumped BEAD_TOUCH_INDEX_WIRE_SCHEMA_VERSION from 4 to 5 in sase-core c8457d30 and landed 9cd36d0159 in sase without updating sase-core-revision.txt past db0d2c65; sase-26h.1.13 updated the 3 touch-index test files that hardcoded schema_version 4 to query sase_core_rs.bead_touch_index_wire_schema_version() so both pinned CI and local sase-core pass, while sase-core-revision.txt remains at db0d2c65).

[2026-12-31T16:08:21Z · sase-26h.1.13--mon-1] Closed by explicit `sase stitch create -B close` after create_commit landed 308499974a ("feat(axe): refuse scheduled agent launches without a standing task"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-26h.1.13` if more work remains.

## Dependencies

- **Depends on:** [sase-26h.1.11](sase-26h.1.11.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.13](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.13.md) | [sase-26h.1.13](sase-26h.1.13.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3084999`](https://github.com/sase-org/sase/commit/308499974a1c4e780189a2d9d1a26c65324d4f51) | feat(axe): refuse scheduled agent launches without a standing task | [sase-26h.1.13](sase-26h.1.13.md) | 2026-12-31 11:07:05 EST |
