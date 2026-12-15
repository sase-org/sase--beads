# Bead: sase-1qn — Task backlog epic 4: stale whitelist rows, import-budget churn, and recurring check flakes

[Bead Pages](../README.md) / sase-1qn

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pu.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pu.land.md) · **Assignee:** `sase-1qn.land`
**Created:** 2026-11-01 14:34:47 EST · **Closed:** 2026-11-01 17:50:58 EST
**Plan:** [202611/task\_backlog\_epic\_4.md](https://github.com/sase-org/sase--plans/blob/main/202611/task_backlog_epic_4.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/task_backlog_epic_4.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202611/task_backlog_epic_4.md

<!-- sase:links:end -->

## Description

Fix and close the five next-costliest open task beads, then continue the backlog chain under the same ranking and closeout rules.

## Notes

[2026-11-01T22:50:58Z · sase-1qn.land] LANDED at sase master 31a28d9618 with sase-core pin e60f3e1658 (sase-core master tip). VERIFIED: all 5 phases are closed, and each TASK RESOLVED claim was checked against source and commits.
(.1) sase 5585fadefd + core e60f3e16: epic-symbol freshness preflight runs before check, check-full, and _lint-symvision. The close guard and symvision policy are unchanged.
(.2) sase 5d7a79c3c0: the import budget is now a strict normalized source-footprint cap (12,162,484 B). The deferred list, total-module bound, and CPU policy are kept.
(.3) core 02eb6961: the FederationLock guard explicitly unlocks on Drop.
(.4) sase 0760eb0100: the PTY helper always prepends a test-owned sase.
(.5) sase 34a8638ee0: the AGY probe drains pipes before and after the kill, and the isolate wrapper keeps completed observations.
The DECISION keep_five_seeds was honored: no feature or memory edits beyond the five seeds. Seed tasks sase-o7, sase-1ic, sase-1gz, sase-13a, and sase-19m were closed done with evidence. Lander runs on HEAD after reinstalling the venv against core e60f3e16: 158 focused tests across all five areas pass under -n 4; test_app_import_budget 11/11; the freshness preflight exits 0 in 0.3s.
INTEGRATION: post-start commits c56f4201a6 (test split), c5fdcd10cd, a5bc2987cc (docs), and 31a28d9618 neither conflict with nor duplicate the epic. No Python --epic-symbol parser remains outside the Rust binding. 31a28d9618 grew the TUI footprint by 1,378 B in existing modules and stays under the cap with 1,326 B headroom, which is the intended attributed-raise ratchet.
FOLLOW-UP TRIAGE:
(a) test_pending_actions KeyError abcd1234 (sase-1qn.2 #4, sase-1qn.5 #3): declined, already fixed on master by c5fdcd10cd (sase-1qk.6) and passing at HEAD.
(b) test_stranded_work_facade schema_version 2 vs 1 (sase-1qn.2 #4, sase-1qn.5 #4): declined, fixed by 31a28d9618 (asserts 2; core 154fe9e2 is in the pin) and passing at HEAD.
(c) Scoped-lane nodes from ToolRun 4062c1f3 (sase-1qn.5 #2): corroborated through /sase_new_task with +1 on sase-1oo (claim-check holders and tombstone; sase-1op is already merged there), sase-1pr, and sase-1on. The same run's unproposed oracle and loader nodes pass 54/54 under -n 4 at HEAD, so no task was filed.
No --epic-symbol entries remained.

[2026-11-01T23:05:28Z · sase-1qn.land] BACKLOG CHAIN (sase-1qn.land, 2026-11-01, sase 31a28d9618): re-listed 387 non-closed tasks. No duplicate or obsolete closures: sase-zo still reproduces through 'sase repo list -p sase' (exit 2, no WORKSPACE_DIR); sase-1q3 still gives 7 failed with SASE_MODEL_OVERRIDE=sonnet; sase-lk is dormant. Recurring full-run master-red nodes (contract manifest, monitor start ack and supervisor, completion snapshot, capacity scans, audits) pass 110/110 at HEAD. New finding: the prompt-render cluster sase-1ia, sase-1l3, and sase-1hy reproduces on apollo at 31a28d9618 (7-9 failed of 30) and passes 30/30 on athena. Ruled out: Python 3.12 vs 3.14, the core binding, HOME/XDG config, env -i, the git-archive layout, and TZ=UTC. Proposed next epic sase_plan_task_backlog_epic_5.md: apollo prompt-render (sase-1ia, sase-1l3, sase-1hy), agents-sync drain flake (sase-xo), sase-core sudo_runner ETXTBSY (sase-15h). Next in line: sase-1q3, sase-zo, sase-1em, sase-1oy.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1qn.1](sase-1qn.1.md) | Stop --epic-symbol rows from outliving their bead (sase-o7) | ✓ closed | large | 2026-11-01 | 1 | 2 |
| [sase-1qn.2](sase-1qn.2.md) | Stop behavior-neutral module splits from turning the TUI import budget red (sase-1ic) | ✓ closed | large | 2026-11-01 | 1 | 1 |
| [sase-1qn.3](sase-1qn.3.md) | Fix the sase-core federation\_worker socket test flake (sase-1gz) | ✓ closed | large | 2026-11-01 | 1 | 1 |
| [sase-1qn.4](sase-1qn.4.md) | Fix the zsh sbd alias completion PTY flake (sase-13a) | ✓ closed | large | 2026-11-01 | 1 | 1 |
| [sase-1qn.5](sase-1qn.5.md) | Fix the AGY usage-probe rate-limit timeout flake (sase-19m) | ✓ closed | medium | 2026-11-01 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1qn: Task backlog epic 4: stale whitelist rows, import-budget churn, and recurring check flakes [closed]"]
    n1["sase-1qn.1: Stop --epic-symbol rows from outliving their bead (sase-o7) [closed]"]
    n2["sase-1qn.2: Stop behavior-neutral module splits from turning the TUI import budget red (sase-1ic) [closed]"]
    n3["sase-1qn.3: Fix the sase-core federation_worker socket test flake (sase-1gz) [closed]"]
    n4["sase-1qn.4: Fix the zsh sbd alias completion PTY flake (sase-13a) [closed]"]
    n5["sase-1qn.5: Fix the AGY usage-probe rate-limit timeout flake (sase-19m) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1qn.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qn.1.md) | [sase-1qn.1](sase-1qn.1.md) | 2 |
| [bbugyi200.athena.sase-1qn.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qn.2.md) | [sase-1qn.2](sase-1qn.2.md) | 1 |
| [bbugyi200.athena.sase-1qn.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qn.3.md) | [sase-1qn.3](sase-1qn.3.md) | 1 |
| [bbugyi200.athena.sase-1qn.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qn.4.md) | [sase-1qn.4](sase-1qn.4.md) | 1 |
| [bbugyi200.athena.sase-1qn.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qn.5/README.md) | [sase-1qn.5](sase-1qn.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@02eb696`](https://github.com/sase-org/sase-core/commit/02eb6961892c496db925234b8151daa5ab49098e) | fix(sase\_gateway): release federation listener lock on drop with duplicated descriptors | [sase-1qn.3](sase-1qn.3.md) | 2026-11-01 15:34:17 EST |
| sase | [`0760eb0`](https://github.com/sase-org/sase/commit/0760eb0100e6df72ca78c4cc317b48d824ceb309) | test(completion): isolate zsh PTY smoke tests from live sase | [sase-1qn.4](sase-1qn.4.md) | 2026-11-01 16:14:29 EST |
| sase | [`34a8638`](https://github.com/sase-org/sase/commit/34a8638ee07c7f98591cde669b04779ab2661605) | fix(llm-provider): drain AGY probe stderr so rate-limit wins over timeout | [sase-1qn.5](sase-1qn.5.md) | 2026-11-01 16:42:33 EST |
| sase-core | [`sase-core@e60f3e1`](https://github.com/sase-org/sase-core/commit/e60f3e1658d34f1345bc4bef8bf112a396749c87) | feat(bead): classify epic symbol freshness in Rust | [sase-1qn.1](sase-1qn.1.md) | 2026-11-01 16:44:55 EST |
| sase | [`5585fad`](https://github.com/sase-org/sase/commit/5585fadefdbe1d82bb806bb1fde77362f5c8ffb9) | fix(bead): preflight stale epic symbol rows | [sase-1qn.1](sase-1qn.1.md) | 2026-11-01 16:46:31 EST |
| sase | [`5d7a79c`](https://github.com/sase-org/sase/commit/5d7a79c3c01bb947078afc5fcabf7f21257cd6a7) | test(tui): measure the import budget in source footprint, not module count | [sase-1qn.2](sase-1qn.2.md) | 2026-11-01 17:33:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cdx][1] | Audit round four landing evidence and process changes | 1 |
| read-by | [agent:research.30.cld][2] | research: analyze task-bead cleanup epic chain (epic 4) | 2 |
| read-by | [agent:research.30.final][3] | Verify epic chain timeline, notes, and decisions for lead consolidation of retrospective | 1 |
| read-by | [agent:research.30.gem][4] | Understand epic 4 landing and notes | 1 |
| read-by | [agent:research.30.grk][5] | Need epic 4 outcomes, land notes, and chain-continuation evidence | 1 |
| read-by | [agent:research.30.mus][6] | researching 5-batch task bead cleanup epic chain | 1 |
| read-by | [agent:sase-1qn.5][7] | Need parent epic DECISIONS and phase list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.gem/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.mus/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qn.5/README.md

<!-- sase:referenced-by:end -->
