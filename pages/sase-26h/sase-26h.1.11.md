# Bead: sase-26h.1.11 — Move both jobs to standing tasks

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.11` · **Size:** medium
**Created:** 2026-12-27 23:42:12 EST · **Closed:** 2026-12-31 07:21:34 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

switch: after one full day of comparison with every difference explained, ask Bryan through one gate, create the six standing tasks, and move both jobs.

## Notes

[2026-12-30T20:38:10Z · sase-26h.1.11--1] PROPOSED FOLLOW-UP: Preload standing_launch/task_types before ThreadPoolExecutor ticks in lumberjack — on 2026-12-30 at 09:50 and 09:51 EST, refresh_docs crashed twice on Python 3.14.7 with _frozen_importlib._DeadlockError on sase.task_types._snapshot when worker threads lazily imported standing_launch -> standing_store -> bead_read_facade -> task_types.fields concurrently.

[2026-12-30T21:57:03Z · sase-26h.1.11--2] PROPOSED FOLLOW-UP: Corroborate sase-20b (stale ~/.cache/symvision/external-repos) — ToolRun 9b55b0190b2440dde823caea88c313b5 on master b71b8f12ca failed lint (symvision) on 8 sase-bob URI pragmas (observe, RunningBeadClaim, claim_bead_for_running_agent, BeadBindingError, BeadBindingConflictError, BindTurnBeadResult, bind_turn_bead, launch_proc_status) because sase/repos/linked/sase-bob was not opened in workspace #15; 'sase repo open sase-bob' cleared all 8 with no code change, forcing a second full check run.

[2026-12-31T12:21:26Z · sase-26h.1.11--7] PROPOSED FOLLOW-UP: Unblock standing runs when a multi-agent %wait target fails (bob-cli-1bb stuck waiting >10h) — chop.refresh_docs.bob-cli.5_140048.1 (20261230202446) failed at 2026-12-30 22:23:52 EST with WorkflowExecutionError (ImportError: proposal_requested from sase.commit_methods after an editable-install swap), while chop.refresh_docs.bob-cli.5_140048.2 (20261230202943, PID 3461309, %wait:chop.refresh_docs.bob-cli.5_140048.1) remained WAITING >10h after .1 wrote done.json (outcome=failed). That leaves standing run bob-cli-1bb (job-run:refresh_docs/refresh_docs[bob-cli]/20261230T202425_140048) stuck running on bob-cli-1b5 with no 6h stuck-queue notice because .1 already set seen_started=true. Needs %wait/refresh_docs handling for failed targets (or standing stuck-waiting detection after seen_started) and human cleanup of bob-cli-1bb if still open.

[2026-12-31T12:21:34Z · sase-26h.1.11--7] Verified phase sase-26h.1.11 (switch) end to end: (1) 24h+ observe comparison (2026-12-29 15:06 EST -> 2026-12-30 15:28 EST; 1,367 toobig_split[sase] records, all 5 refresh_docs targets live, plus 22 historical refresh_docs .result.json replays) explained every difference: expected one-open-run hold on toobig-ed, 6 expected set-aside holds on historical dotfiles failure loop, and 1 observe-only unstarted-launch verdict bug fixed in sase 0167cd6b7b (check 04b76e25df58320174e45241142e67b7 passed). (2) Gate custom-73aa4f87-63b8-404c-84fa-d5ef1edd8e87 approved via Telegram and created all 6 standing tasks: sase-29k (file-size), sase-29l, actstat-1, bob-cli-1b5, fleet-5a, sase-spotify-1 (docs). (3) Switched chezmoi home/dot_config/sase/sase_athena.yml in 4bd3a55e (runs.per_day: 12 on toobig_split, runs.observe removed from both jobs, schedules/prompts/triggers/vars unchanged), applied via chezmoi update -a --force && sase scheduler restart (monitor 8kgar23s7n3y). (4) Live proofs: [a] file-size split run sase-29s (job-run:run_every/toobig_split[sase]/20261230T213309_566070) recorded 2026-12-30 21:33:44 EST on sase-29k, launched toobig-ei.loading_delta_scaled.0, landed 232a048ee4dfe149ed9815c6bb3aff06780eb387, waited on wait-for-the-code brake until sase update gate custom-4c854808-8d0f-4cc0-983e-3efb531d6fe3 synced athena to 4ccfd8195f (has_run_commit=true), settled 2026-12-31T12:08:50Z as verdict=fixed/resolution=done (summary: 'no longer found, was 810 lines', evidence: 232a048ee4dfe149ed9815c6bb3aff06780eb387), and released sase-29k which immediately recorded next live run sase-29u; [b] hand-checked src/sase/ace/tui/actions/agents/_loading_delta_scaled.py: 810 lines at 232a048ee4~1 -> 409 lines at 232a048ee4 and athena HEAD 4ccfd8195f (split into _loading_delta_dismissed.py 182 lines and _loading_delta_slots.py 250 lines), matching verdict and evidence SHA; [c] docs run bob-cli-1bb (job-run:refresh_docs/refresh_docs[bob-cli]/20261230T202425_140048) recorded naturally 2026-12-30 20:24:30 EST on bob-cli-1b5; [d] pause/resume on sase-29k verified via gate custom-73aa4f87-63b8-404c-84fa-d5ef1edd8e87 (sase-29k:000002 paused_at 2026-12-30T23:17:49Z, sase-29k:000003 resumed_at 2026-12-30T23:17:56Z). Confirmed zero --epic-symbol entries for sase-26h.1.11.

## Dependencies

- **Depends on:** [sase-26h.1.10](sase-26h.1.10.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-26h.1.12](sase-26h.1.12.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-26h.1.13](sase-26h.1.13.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-26h.1.7](sase-26h.1.7.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-26h.1.9](sase-26h.1.9.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.11](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.11.md) | [sase-26h.1.11](sase-26h.1.11.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0167cd6`](https://github.com/sase-org/sase/commit/0167cd6b7be861cf05665d95d2e0441fd7e37c8a) | fix(axe): judge only launched items for unstarted observe runs | [sase-26h.1.11](sase-26h.1.11.md) | 2026-12-30 18:07:44 EST |
| chezmoi | [`chezmoi@4bd3a55`](https://github.com/bbugyi200/dotfiles/commit/4bd3a55e2687bf0388d662f86fd397f8b2ae21e0) | feat(sase): switch toobig\_split and refresh\_docs to standing tasks | [sase-26h.1.11](sase-26h.1.11.md) | 2026-12-30 18:24:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26h.1.11--4][1] | Verify phase scope, decisions, and existing notes after gate approval | 1 |
| read-by | [agent:sase-26h.1.12][2] | Need how the prior jobs moved to standing tasks | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.11.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.12.md

<!-- sase:referenced-by:end -->
