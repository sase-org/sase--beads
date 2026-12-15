# Bead: sase-xr — Make epic launches and relaunches scale with the requested work

[Bead Pages](../README.md) / sase-xr

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0h7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0h7.md) · **Assignee:** `sase-xr.land`
**Created:** 2026-09-06 18:58:15 EDT · **Closed:** 2026-09-07 10:11:58 EDT
**Plan:** [202609/fast\_epic\_launches.md](https://github.com/sase-org/sase--plans/blob/main/202609/fast_epic_launches.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/fast_epic_launches.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-xx][2] | sase-xr.6's acceptance benchmark proposed this follow-up; the epic's batch planner and per-target effect outputs are the building blocks for the shared catalog |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/fast_epic_launches.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xx/README.md

<!-- sase:links:end -->

## Description

Launching or relaunching one or several epics spends seconds on local preparation instead of minutes rescanning agent history, while preserving active workers, exact ownership checks, publication barriers, and partial-launch recovery.

## Notes

[2026-09-07T12:52:32Z · toobig-4x.test_ace_png_snapshots_models_panel_modals.0] DISCOVERED ISSUE: just lint (mypy) fails on master (HEAD f28e64334) with 3 errors introduced by this epic's landed commit fd2cebac4 (SASE_BEAD=sase-xr.6, 'perf(beads): bound epic-launch history work and prove scale'): src/sase/bead/cli_work_cleanup_selection.py:287 and cli_work_cleanup_apply.py:212 call classify_artifact_record(..., identity=...) but classify_artifact_record in cli_work_cleanup_targets.py does not accept an 'identity' keyword argument; cli_work_cleanup_apply.py:231 calls classify_stale_registry_owner(...) without the required 'view' argument. Reproduced via 'git stash' back to the pre-fd2cebac4 tree state is not needed -- confirmed directly against current master with .venv/bin/mypy src/sase/bead/cli_work_cleanup_selection.py src/sase/bead/cli_work_cleanup_apply.py. Found while verifying an unrelated test-file split (splitting tests/ace/tui/visual/test_ace_png_snapshots_models_panel_modals.py); not caused by that change. Routed here rather than a new task bead per the active-epic causal-link rule.

[2026-09-07T14:11:58Z · sase-xr.land--2] Verified all six phases closed with commits landed (223cd2e84, 272ebad82 core 09a10b4 released in sase-core-rs>=0.32.34, 34fb561dd, 4d5c30dc7, fd2cebac4); batch ownership planner wired through agent_ownership_facade/_registry_batch, cleanup selection uses one reservation snapshot, forced-reuse wipes batch, launch fan-out consumes bulk reservations; acceptance artifact file:explicit:8f8265e7880b018d112e5370 shows 19x at 40k/12 vs 10x target with epic-symbols clean. Integration review of non-epic commits since epic start found two semantic conflicts with phase 6 (fd2cebac4), both fixed as epic work: (1) 635c5a31b changed classify_artifact_record/classify_stale_registry_owner to take a full owner view while phase 6 added old-signature fast-path call sites; fixed via targeted_owner_view with fail-safe full-scan refusal for unverifiable retry descendants (mypy clean, 37 cleanup tests green, 5 previously crashed at runtime). (2) 83219a670 split _wipe.py, moving the shutil.rmtree deletion into _wipe_execute.py, while phase 6 added test_agent_name_registry_lock.py patching _wipe.shutil; test repointed at _wipe_execute (3/3 green). Dispatch launch (sase-xe.12) does not conflict. sase-xr.6 PROPOSED FOLLOW-UP filed as task sase-xx (ready, large); sase-wy noted with the partial remediation this epic landed. Landing gate: just check-full ran twice via monitor on the combined tree; final run 39047 passed with the single failure being conflict (2), fixed in place; follow-up just check on the final tree escalated to the full suite (core-identity-changed) and passed with all gates green.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-xr.1](sase-xr.1.md) | Establish launch cost and safety baselines | ✓ closed | small | 2026-09-06 | 1 | 1 |
| [sase-xr.2](sase-xr.2.md) | Implement shared batch ownership and cleanup planning | ✓ closed | medium | 2026-09-06 | 1 | 1 |
| [sase-xr.3](sase-xr.3.md) | Make reservation transactions reuse one fresh view | ✓ closed | medium | 2026-09-06 | 1 | 1 |
| [sase-xr.4](sase-xr.4.md) | Discover and clean replacement owners as one batch | ✓ closed | medium | 2026-09-06 | 1 | 1 |
| [sase-xr.5](sase-xr.5.md) | Carry bulk reservations through epic fan-out | ✓ closed | medium | 2026-09-06 | 1 | 1 |
| [sase-xr.6](sase-xr.6.md) | Prove speed, concurrency safety, and recovery | ✓ closed | medium | 2026-09-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-xr: Make epic launches and relaunches scale with the requested work [closed]"]
    n1["sase-xr.1: Establish launch cost and safety baselines [closed]"]
    n2["sase-xr.2: Implement shared batch ownership and cleanup planning [closed]"]
    n3["sase-xr.3: Make reservation transactions reuse one fresh view [closed]"]
    n4["sase-xr.4: Discover and clean replacement owners as one batch [closed]"]
    n5["sase-xr.5: Carry bulk reservations through epic fan-out [closed]"]
    n6["sase-xr.6: Prove speed, concurrency safety, and recovery [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-xr.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-xr.1/README.md) | [sase-xr.1](sase-xr.1.md) | 1 |
| [bbugyi200.athena.sase-xr.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-xr.2/README.md) | [sase-xr.2](sase-xr.2.md) | 1 |
| [bbugyi200.athena.sase-xr.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-xr.3/README.md) | [sase-xr.3](sase-xr.3.md) | 1 |
| [bbugyi200.athena.sase-xr.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-xr.4/README.md) | [sase-xr.4](sase-xr.4.md) | 1 |
| [bbugyi200.athena.sase-xr.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-xr.5/README.md) | [sase-xr.5](sase-xr.5.md) | 1 |
| [bbugyi200.athena.sase-xr.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-xr.6/README.md) | [sase-xr.6](sase-xr.6.md) | 1 |
| [bbugyi200.athena.sase-xr.land](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-xr.land.md) | [sase-xr](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`223cd2e`](https://github.com/sase-org/sase/commit/223cd2e84a190beb09fa848a13a8ec2e9855e513) | feat(beads): instrument epic launch timing | [sase-xr.1](sase-xr.1.md) | 2026-09-06 20:44:32 EDT |
| sase-core | [`sase-core@09a10b4`](https://github.com/sase-org/sase-core/commit/09a10b4e894c664b81c5e4683537bb61078f4203) | feat(agent-ownership): add batch ownership planner | [sase-xr.2](sase-xr.2.md) | 2026-09-06 21:28:25 EDT |
| sase | [`272ebad`](https://github.com/sase-org/sase/commit/272ebad820f82a24901abd8dd84e1318e640cfee) | feat(agent): add batch registry reservation transactions | [sase-xr.3](sase-xr.3.md) | 2026-09-06 23:34:46 EDT |
| sase | [`34fb561`](https://github.com/sase-org/sase/commit/34fb561dd986ef362f1b68ab2a2fdd3171507aac) | perf(agent-names): batch forced-reuse cleanup | [sase-xr.4](sase-xr.4.md) | 2026-09-07 01:18:23 EDT |
| sase | [`4d5c30d`](https://github.com/sase-org/sase/commit/4d5c30dc7d8ab53f13ade98d4b59467ca31bbf6a) | feat: batch epic launch reservations | [sase-xr.5](sase-xr.5.md) | 2026-09-07 02:06:58 EDT |
| sase | [`fd2ceba`](https://github.com/sase-org/sase/commit/fd2cebac49e96876c2ffa39a0fa6aa474330fd66) | perf(beads): bound epic-launch history work and prove scale | [sase-xr.6](sase-xr.6.md) | 2026-09-07 08:38:51 EDT |
| sase | [`777ec37`](https://github.com/sase-org/sase/commit/777ec37dc0c5cd823772d29412f0eb05d735d04b) | fix(bead): reconcile epic sase-xr fast paths with master signature changes | [sase-xr](README.md) | 2026-09-07 10:32:26 EDT |
