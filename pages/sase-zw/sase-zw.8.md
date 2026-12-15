# Bead: sase-zw.8 — Finish disk retention safety and integrated footprint acceptance

[Bead Pages](../README.md) / [sase-zw](README.md) / sase-zw.8

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zw.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-zw.land.md) · **Assignee:** `sase-zw.8.land`
**Created:** 2026-09-13 18:40:37 EDT
**Plan:** [202609/disk\_footprint\_remaining\_work.md](https://github.com/sase-org/sase--plans/blob/main/202609/disk_footprint_remaining_work.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/disk_footprint_remaining_work.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/disk_footprint_remaining_work.md

<!-- sase:links:end -->

## Description

SASE disk owners enforce bounded, safe retention through Rust core, disk pressure reports and invokes the same policies, and the remaining host acceptance is measured.

## Notes

[2026-09-14T15:29:22Z · 0kk--code] COORDINATION from sase-10r: managed-tmp pressure now takes additive wire field `pressure_low_free_space_min_age_seconds` (config `managed_tmp.pressure.low_free_space_min_age_seconds`, default 1h) and reports `pressure_effective_min_age_seconds`. Whenever the free-space floor is breached, regardless of trigger, the effective pressure min age is `min(base, low-space)`. Please preserve this and its tests while completing disk-pressure owner delegation.

[2026-09-14T20:44:42Z · sase-zw.8.land] LANDING AUDIT at main 00acd607f / core 3566872 (v0.34.28), 2026-09-14: read this epic, all six children and every note/close reason, linked remaining-work plan, original disk/sharing plans, prior parent audit and .6 acceptance artifact; reviewed actual main/Rust owners and six main/five core epic commits plus subsequent main/core changes. NOT COMPLETE. Durable audit: file:explicit:1b136cd32d914b18447bed0a. Snapshot creation succeeded; automatic attachment failed on the dirty hidden plans clone (existing sase-10y), so preserve the clone and use this explicit reference.

ISOLATED REPRODUCTIONS on installed v0.34.28, no live deletion: missing proc store and malformed not-json store each delete a stale valid runtime directory (removed=1); run retention follows an in-root symlink ancestor and deletes its real target; an empty referenced run is counted protected=1 yet removed by the shard pass (three directories); artifact apply errors and proc step exit_code=1 both yield CLI exit 0; ordinary-age scratch preview selects 512-byte payload but reports zero bytes; configured 7d handoff is displayed as 3d; pressure chop samples only sase_home then forwards that filesystem's free bytes to managed_tmp; healthy dirty borrower reuse against replacement primary lacking borrowed objects returns successfully after alternate rewrite, then git status fails with 128. All fixture paths were disposable; local retained state was untouched.

Other unfinished approved requirements: actionable deduplicated hourly artifact preview is absent (logs only); per-root rather than whole-pass inventory budgets, eager listings and unbounded effects remain; missing owners silently disappear, primary versus recipe targets and overlaps are not fully accounted; owner orchestration still scrapes workspace output and shared inventory policy remains Python; new launch-exit scratch cleanup duplicates liveness/deletion policy. These are epic work, not standalone follow-ups. Integration must preserve 59dde523c/core 5ea49f5 low-space configurable 1h age for free_space and size_and_free_space, exact launch assignment/handoff/live protection, df5fbbacc test scratch owner, core continuation/forced-reuse contracts, and cc91c0aa4 plus 6b4bee96d Git-identity/detector fixes. Epic #1 and .5 #1/#2 coordination are addressed in current Rust/config/tests; preserve them.

VERIFICATION: just install succeeded, core and LSP 0.34.28; managed tmp wire2 and proc/runtime/run/pressure wire1 checked. 101 focused retention/proc/workspace tests passed in 13.23s. 46 targeted tests passed in 27.17s, including exact terminology, Justfile incremental, shell writer checks plus artifact directory operation audit, artifact capture policy and global leak detector. Existing green tests omit the reproduced safety cases. No new full-suite success claimed; rerun just check-full through sase_monitor only after the repairs. Prior .6 41665 passed bodies then detector failure is not a passing combined gate.

EVERY PROPOSED FOLLOW-UP: .2 #1 orphan logs -> used sase_new_task, independently measured 459 canonical rowless logs / 60063 bytes / oldest31.9d against103 durable rows, searched every task status/type and last-week sweep, reviewed active epics; created large ready bug sase-115. No independent causal active epic or duplicate found; no log deletion authorized. .2 #2 historical eight-check bundle -> decline duplicate blanket task, now-passing exact checks/audit and existing historical tasks/green-CI ownership supersede it. .4 #1 Symvision/artifact/clippy bundle -> decline new blanket task; monitor repairs and artifact checks now pass, core signature uses context struct and .6 reports complete core success; new safety gaps remain here. .6 #1 post-fix monitored full rerun -> required epic acceptance, not independent task, retained in child plan. All completion/evidence notes were read; manually closed .1/.3 caveats are not accepted as proof of missing tests.

No --epic-symbol entries for sase-zw.8. Prepared remaining-only child epic sase_plan_disk_retention_final_safety.md with parent_bead sase-zw.8, seven explicitly serial medium phases: scratch results/liveness, proc protection coverage, run protection/preview, borrower reuse, bounded inventory, filesystem pressure/results, combined acceptance. Ran validate --explain, edited schema/phase descriptions and exact audit ref, then revalidated successfully with zero warnings. Submission is the required planning handoff. Keep this epic and its linked plan in progress. No closure/post-close Symvision/ancestor plan status actions are child phases. Resumed landing must review new notes/descendants and drift, pass combined verification and readiness/symbol checks, close normally, then recheck directly parented plan sase-zw.

[2026-09-19T04:12:41Z · sase-135.1] COORDINATION from sase-135.1: adding an additive sase disk inventory row owner=tool_run_retention for sase_home()/tools (horizon summary 180d / detail 60d / logs 14d after settlement) and a reap step that calls Rust ToolRun retention preview/apply then Python no-follow, root-confined deletion. No second reaper and no change to existing owner contracts. Please preserve this owner while finishing remaining disk-retention work.

[2026-11-19T14:50:12Z · sase-1tz.1.1.5] Coordination: owner_first sizes only project roots and shared primary paths already returned by collect_workspace_inventory, plus the fixed SASE state, artifact-run, and managed-tmp roots. The new 90s overall / 60s per-root / four-worker du pass does not bound workspace discovery owned by sase-zw.8.7.8.4, and does not change managed-tmp traversal, liveness, or deletion-safety rules owned by sase-zw.8.7.8.1.

[2026-11-19T14:50:41Z · sase-1tz.1.1.6] COORDINATION from sase-1tz.1.1.6 (pressure_recovery): disk_pressure now reaps before a fail-open inventory and upserts episode-scoped notices plus a missed-target escalation. It does not change managed-tmp liveness or deletion-safety rules; incomplete-inspection counts are reported in the escalation. Overlap with sase-zw.8.7.8.1 (scratch_bounds / liveness) remains that epic's scope.

[2026-11-21T12:37:41Z · sase-1tz.4.1.land] Overlap from epic sase-1tz.4.1 (phases log_horizons sase-1tz.4.1.12 and clutter_reapers sase-1tz.4.1.13, recorded by its land agent): the new hourly housekeeping state_retention chop runs the existing tool_run_retention owner, unchanged, at most once per tool_runs.housekeeping_interval_seconds without disk pressure, and rmdirs emptied ~/.sase/tools/logs run dirs. There is no second tool-run policy, per this bead's note #3. It also runs two new run_disk_reap owners, proc_log_lock_sweep (orphan .<id>.log.lock older than 1 d, non-blocking flock) and registry_tmp_sweep (stale .agent_name_registry.json.*.tmp), and adds a procs/logs inventory row plus a report-only agent_index_backups row that never auto-deletes (index_backups=report). Managed-temp safety and inventory discovery remain with sase-zw.8.7.8. Commits: 18e4f35a54, 8f5ed08088.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1tz.1.1.5][1] | Need the active disk-retention scope before recording this phase's overlap boundary | 1 |
| read-by | [agent:sase-1tz.1.1.6][2] | Need current notes so pressure_recovery can record overlap with scratch/inventory bounds | 2 |
| read-by | [agent:sase-1tz.1.1.land][3] | Confirm sase-1tz.1.1 coordination note landed on this bead | 1 |
| read-by | [agent:sase-1tz.4.1.12][4] | Need overlap notes before log_horizons schedules the tool-run retention owner | 1 |
| read-by | [agent:sase-1tz.4.1.5][5] | Check whether this existing task covers the clean-base artifact-directory audit failure | 1 |
| read-by | [agent:sase-1tz.4.1.land][6] | Land sase-1tz.4.1: confirm log_horizons/clutter_reapers overlap notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.1.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.1.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.1.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.12/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.5/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.land/README.md

<!-- sase:referenced-by:end -->
