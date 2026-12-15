# Bead: sase-1c0 — Failed planner prompt-archive publications are silently lost: deferred restore cannot match planner primary\_revision and drops plan\_ref/prompt\_name/yyyymm

[Bead Pages](../README.md) / sase-1c0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0th](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0th.md) · **Size:** large
**Created:** 2026-09-28 06:33:33 EDT · **Closed:** 2026-10-31 14:31:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1nj][1] | Adjacent primary_revision matching defect in deferred prompt-archive restore; a shared revision-association fix may cover both |
| related | [bead:sase-fi][2] | sase-fi made commit-path prompt archives durable via the agent-hood outbox + deferred.py; this bead is the planner-path gap in that same mechanism |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nj/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-fi/README.md

<!-- sase:links:end -->

## Description

Discovered while diagnosing the `research.2v.final` false commit-finalizer failure on 2026-09-28. That failure was caused by `0tf--plan`'s orphaned planner-archive scratch in the shared agents checkout.

Closed task sase-fi made commit-path prompt archives durable through the agent-hood outbox plus `prompt_archive/deferred.py`. The planner path (`publish_planner_prompt_archive`) rides the same outbox, but its request cannot be matched or faithfully regenerated. See repro.

Remediation directions (pick one in planning):
(a) Persist planner archive inputs (`plan_ref`, `prompt_name`, `yyyymm`, and the prompt bytes or source) durably, in the artifacts dir or an outbox field, and teach the deferred restore to use them. Note sase-fi's design tension about widening the outbox schema.
(b) Key planner requests on something the inventory can match, and restore with the recorded plan metadata.
(c) Give planner publication a bounded in-process retry before deferring.

Add a regression test for a planner request whose `primary_revision` is not among the run's commits.

---

\## Bug

- **Location:** `src/sase/agents_sync/prompt_archive/deferred.py::prompt_runs_by_request / prepare_deferred_prompt_archive; src/sase/axe/run_agent_exec_plan_accept_sdd.py::publish_planner_prompt_archive`

Observed live on athena, 2026-09-28. Planner agent `0tf--plan` had its plan approved at about 06:19:01 local. `publish_planner_prompt_archive` (src/sase/axe/run_agent_exec_plan_accept_sdd.py) called `publish_prompt_archive` with `plan_ref=plan:202609/land_agent_tabs_scope_repairs.md`, `prompt_name`, and `yyyymm`, and with `primary_revision` set to the planner workspace's `git rev-parse HEAD` (43cd823afe).

1. `git add` failed with `index.lock: File exists` (op `agents_sync.prompt_archive_stage`, visible in ~/.sase/logs/tui_git_ops.jsonl). The outcome is deferred, and the runner log says "Planner prompt archive publication deferred: could not stage prompt archive".
2. The only durable retry is the agent-hood outbox item enqueued by `publish_prompt_archive`, which carries (local_agent, global_agent, primary_revision, ...) but no `plan_ref`, `prompt_name`, or `yyyymm`.
3. On drain, `prompt_runs_by_request` (src/sase/agents_sync/prompt_archive/deferred.py) indexes local runs by `(agent, sha)` for each sha in the run's own commit records. A planner run's commits are beads and plans sidecar `sdd_commit`s, never the primary-workspace HEAD it recorded as `primary_revision`. The lookup therefore returns None and `prepare_deferred_prompt_archive` silently skips (returns False).
4. Even when a match exists, `prepare_deferred_prompt_archive` calls `prepare_prompt_archive` without `prompt_content`, `plan_ref`, `prompt_name`, or `yyyymm`. A restored planner archive would land under the default agent-derived name with no PLAN link.

The next successful publication's leading `clean_prompt_archive_worktree` then discards the half-written planner archive (`prompts/202609/land_agent_tabs_scope_repairs.md` plus its README row). Nothing re-creates it.

To verify: compare the `commit_sha` values in a planner run's `commit_results.json` against the `primary_revision` it passed to `publish_prompt_archive`. Alternatively, unit-test `restore_deferred_prompt_archives` with a planner-shaped `InventoryRun` whose commits do not include `request.primary_revision`.


Any planner whose prompt-archive publication fails loses its canonical prompt archive for good: the archived prompt with its PLAN link, the README index row, and the plan<->prompt cross-link. Failures include `agents sync lock is busy`, index.lock contention, and pull/push failures. Failed publications are routine, with about a dozen index.lock collisions per day on the agents checkout. The loss is silent: there is only a runner-log warning, and the outbox request is acknowledged or skipped without re-creating the archive. A related tale plan (prompt_archive_finalizer_contention) reduces how often publication fails, but it does not make planner archives durable.

## Notes

[2026-09-28T10:36:04Z · 0th] Related: closed sase-17u (orphaned prompt-archive leftovers in the same shared agents checkout). Typed link add for it hung >2m, so it is recorded here as a note instead.

[2026-10-31T18:31:08Z · sase-1qh.4] Fixed by sase-1qh.4. Planner approval now writes prompt_archive_inputs.json (versioned, atomic, keyed to primary_revision) into the planner artifacts dir; deferred restore (prepare_deferred_prompt_archive) loads it and passes plan_ref/prompt_name/yyyymm/prompt_content to prepare_prompt_archive; rows without a matching record keep the default restore. Regression test tests/agents_sync/test_planner_deferred_restore.py: planner request whose primary_revision is not among the run's commits loses the inline publish to lock contention, then a full sync restores prompts/202610/<plan_name>.md with the PLAN link and plan-snapshot body and acknowledges the row under linked scope; verified it fails without the deferred.py change. just check: all gates pass; one KNOWN unrelated failure reproduces on clean base.

## Lineage

```mermaid
flowchart TD
    n0["sase-1c0: Failed planner prompt-archive publications are silently lost: deferred restore cannot match planner primary_revision and drops plan_ref/prompt_name/yyyymm [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.5l.final][1] | Read remaining remediation directions and notes for planner archive bead | 2 |
| read-by | [agent:sase-1qh.4][2] | Read linked task bead per phase instructions | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5l.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qh.4/README.md

<!-- sase:referenced-by:end -->
