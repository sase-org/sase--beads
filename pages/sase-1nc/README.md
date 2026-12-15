# Bead: sase-1nc — TUI GC policy still permits 32-second main-thread collections and recurrent multi-second hitches

[Bead Pages](../README.md) / sase-1nc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.12g](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md) · **Size:** large
**Created:** 2026-10-20 10:27:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ez][1] | Post-close measured GC pauses in the policy introduced by this epic |
| related | [bead:sase-1f3][2] | Use existing long-lived measurement and soak acceptance; this task implements measured fixes |
| related | [bead:sase-1q9][3] | Capacity walk heaps feed the TUI GC pauses sase-1nc tracks; measure via its post-sase-1q5 soak first |
| related | [bead:sase-1tw][4] | Whole-file SkillUseEvent snapshots add to the chronic gen-2 heap sase-1nc tracks |
| related | [bead:sase-1tx][5] | Notification +1 growth adds to the chronic gen-2 heap sase-1nc tracks |

_Plus 18 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ez/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1f3/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1q9/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1tw/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1tx/README.md

<!-- sase:links:end -->

## Description

Observed after closed epic sase-1ez (2026-10-03). GCPolicy.tick calls collector.collect synchronously; the telemetry provides direct stop duration, while the exact producer of the large cyclic graph remains unproven. Plan a bounded allocation/object-retention investigation across fleet projection and recurring snapshots, compare Python 3.14.7 athena versus 3.12.3 apollo, and preserve memory backstops. Do not merely raise thresholds or move CPython GC to a worker and assume it cannot pause the process. Measure by app instance and revision, compare matched retained intervals and prompt-active/idle behavior, and validate a long-lived representative roster. Large because cause attribution and a measured performance fix require planning; link to closed sase-1ez and related active sase-zn without claiming the latter caused this regression.

---

\## Bug

- **Location:** `src/sase/ace/tui/util/gc_policy.py:GCPolicy.tick; ~/.sase/logs/tui_stalls.jsonl and .1`

Athena 2026-10-20 epoch 1792496103.287799: tui_gc_pause generation=2 duration_s=32.44874 thread=MainThread trigger=backstop collected=590483, app_instance_id=d2b7cd41 (tui_stalls.jsonl.1 line 1876 in audit snapshot). Related hitch duration=36.954 with gc_overlap_s=33.138 at epoch 1792496105.2534344. A later idle collection took 23.506427s and collected 649759 objects. Retained first sweep counted 329 recovered loop hitches on athena and 185 on apollo, across different retention windows.

Long-lived TUI processes remain visibly frozen for seconds despite the installed GC policy; idle gating does not bound a collection after input resumes.

## Notes

[2026-10-31T04:31:24Z · sase-1q5.land] Sequencing handoff from epic sase-1q5 (TUI index-lock starvation fix, proposed by phase sase-1q5.8). (1) Re-run this track's soak on a restarted TUI now that sase-1q5 has landed. Earlier soak failures, including the 2026-10-30 +1 from sase-1nf.14.1.land, measured the O(archive) fallback-scan load regression that sase-1q5 removed. Follow docs/contribute/perf-runbook.md 'Re-measure after the index-lock fix'. tools/tui_freeze_report now reports slow agent loads by index-stage bucket and artifact_source/repair_reason. (2) Run the one-time SASE_TUI_GC_CENSUS=1 census on that restarted instance to attribute the residual 8M to 19M block growth before any retention work. (3) Research Step 4 stays evidence-gated on that remeasure: a reader/writer split of the artifact-index lock, an immutable versioned Agents read model, and the JSON name-registry retention gap. Open those only if the restarted measurement still shows index-lock contention or retention growth. GC decision rule: only if idle gen-2 p95 still exceeds 0.5 s, adopt the long-quiet, cost-gated gen-2 policy. Never lower threshold2, disable GC, or move collection to a worker.

[2026-11-19T21:03:07Z · sase-1tz.2.1.9] Related implementation/evidence from phase sase-1tz.2.1.9, captured 2026-11-19 before install: retained gen-2 pause stats by trigger, n / p50 / p95 / max seconds: athena backstop 17 / 17.733 / 102.783 / 324.224, idle 2043 / 1.900 / 3.258 / 74.773, rss_backstop 79 / 2.008 / 3.994 / 31.828, startup_freeze 38 / 0.692 / 1.265 / 3.437; apollo automatic 1 / 8.264 / 8.264 / 8.264, backstop 9 / 1.951 / 5.498 / 7.274, idle 2161 / 0.764 / 1.793 / 4.289, rss_backstop 47 / 0.933 / 2.047 / 2.939, startup_freeze 26 / 0.593 / 0.798 / 0.952. Recent 24h heartbeat RSS peaks were 5.83 GB on athena and 3.87 GB on apollo; the Nov 16 15-35 GB runaway was not reproduced. Phase implementation replaces startup full GC with freeze, re-freezes policy survivors, gates sweeps by cached swap/major-fault pressure and a pause estimate, and permits deep sweeps only after long idle; see phase note for details and the four-hour post-install `tools/tui_freeze_report` command. No post-install live data yet.

[2026-11-19T22:32:26Z · sase-1tz.2.1.10] Evidence from sase-1tz.2.1.10 (heap_retainers): top measured TUI-owned retainers were SkillUseEvent 11,365 live (whole-file snapshot cache, now deleted -> targeted scan, cold miss 0.268s->0.075s, retained 11,360-><=50) and NotificationPlusOne 12,052 live (store-capped at 500/row, TUI holds one snapshot; TUI-side compaction left as follow-up). Loader churn produces zero cyclic garbage (controlled SAVEALL probe); production idle gen-2 max 7.2M collected comes from UI-loop churn. Pre-existing symvision NEW on LaunchPromptContext verified on clean HEAD.

[2026-11-20T11:39:27Z · sase-1tz.2.1.13] Evidence from tui_acceptance (sase-1tz.2.1.13), 2026-11-20. Not resolved, left open. These are 12-13 h post-warmup soaks of build 49b96a9c50, which has the gc_policy freeze/pressure/cost gates and lacks heap_retainers. athena 01f377a7 (Py 3.14.7): policy idle gen-2 n=20, p95 0.857 s, max 0.952 s (was p95 3.26 s, max 74.8 s). But CPython automatic gen-2 ran 3x at 12.0/11.9/18.9 s (6.4-11.2M collected, asyncio worker threads), and a long-idle rss_backstop took 10.9 s. Max stall 20.17 s (19.1 s GC overlap); GC share 2.21%, hitch share 0.12%. RSS growth 2.38 GB/4 h; VmSwap max 975 MB. Cause: VmSwap stayed above the 16 MiB pressure threshold with 0 major faults/s, so the swap gate deferred every policy sweep from 18:24 to 06:11 (698 deferral rows), and the heap reached 29.6M blocks. apollo f9fc07ea (Py 3.12.3): idle gen-2 p95 0.741 s, max 1.50 s; rss_backstop 7.82 s; max stall 8.61 s; GC share 1.34%. Both hosts still FAIL the 0.5 s idle-p95 target. Proposed fix (sase-1tz.2.1.13 note #3): gate on paging rate, not VmSwap level. Rerun on HEAD fb85972f27 (athena 477637e5, apollo df9973ba); the command is in sase-1tz.2.

[2026-11-20T12:48:38Z · sase-1tz.2.1.land] From the sase-1tz.2.1 landing (relaying heap_retainers sase-1tz.2.1.10 note #6): per-type FREED census is still missing. Production tui_stalls.jsonl rows carry collected counts but no census rows because SASE_TUI_GC_CENSUS was off on the live TUIs. Next step: run one SASE_TUI_GC_CENSUS=1 soak on HEAD (SkillUseEvent is now on CENSUS_WATCHLIST) and rank survivor types after the fix. Repeat commands are in sase-1tz.2.1.10 note #7. The level-based VmSwap deferral defect found by tui_acceptance (sase-1tz.2.1.13 note #3) is being fixed as remaining sase-1tz.2.1 epic work, not here.

[2026-11-20T14:01:55Z · sase-1tz.2.1.land] EVIDENCE (sase-1tz.2.1 remaining work, item 5): the gc_policy memory-pressure gate is replaced by a paging-pressure gate (src/sase/ace/tui/util/_gc_policy_pressure.py: paging_pressure + PressureDeferral + newer_full_pause). (1) Swapping now means paging activity only: a fresh (<=20 s) telemetry sample with >100 major faults/s (MAJOR_FAULTS_PER_S_PRESSURE_THRESHOLD) or VmSwap growth >16 MiB between consecutive 5 s samples (SWAP_GROWTH_PRESSURE_BYTES). The old level threshold SWAP_BYTES_PRESSURE_THRESHOLD is removed, so a stable residual VmSwap (athena 01f377a7: 40-938 MiB with 0.0 major faults/s, 698 tui_gc_memory_pressure deferrals 18:24-06:11) no longer defers. (2) Pressure holds backstop/rss_backstop at most PRESSURE_MAX_DEFERRAL_S = 10 min; afterwards a backstop runs after PRESSURE_OVERRIDE_QUIET_S = 60 s of input quiet. idle stays deferred under pressure. (3) The cost estimate refreshes every tick from any full collection the GC telemetry recorder measured, including automatic gen-2 pauses, so cost_unknown no longer holds rss_backstop until 15 min idle once a pause was observed (athena 25 rows, apollo 22). tui_gc_memory_pressure rows gain vmswap_growth_bytes, pressure_signal, pressure_deferred_s. Constraints kept: no worker-thread collection, no disabled GC, no raised thresholds. Tests: tests/ace/tui/util/test_gc_policy_pressure.py (residual swap no defer; growth/fault rate defers; bounded deferral then backstop runs; automatic gen-2 refreshes cost). Verified in sase tool run check d3adc7ab6cd66e963ccabbaf4b676910 (full-suite escalation, pass). After install: re-measure tui_gc_memory_pressure and cost_unknown deferral counts and max gen-2 pause in ~/.sase/logs/tui_stalls.jsonl on both hosts. Open question: with a known estimate >2 s (athena's 12-19 s automatic gen-2s), the cost gate still waits for 15 min idle by design; check after install whether rss_backstop still waits long in practice.

## +1 Evidence

> **+1** by `sase-1nf.14.1.land` · 2026-10-29 23:03:49 EDT
> **Observed since:** 2026-10-29 22:36:28 EDT
>
> Still reproduces on fixed code (from sase-1nf.14.1 phases .7/.8 PROPOSED FOLLOW-UPs, triaged by the sase-1nf.14.1 land agent). Source 196690f6cb with SASE_TUI_PERF=1 and SASE_TUI_GC_CENSUS=1, instances Athena 8b65de59 (Py 3.14.7) and Apollo 7e973b00 (Py 3.12.3). Over ~7,229 s post-warmup (not 4 h or 24 h), idle full-GC p95 was 4.476/1.051 s (limit 0.5), GC share 12.60%/4.28% (limit 3%), and loop-hitch share 15.29%/0.71% (limit 0.5%). Athena VmSwap max was 631,345,152 B. Contiguous fragments also fail. Census time is included, not subtracted. Not a controlled before/after against r5: workload, host load (Athena load1 up to 119), and roster all differ. CAVEAT: this measured code LACKS the graph-allocation fix (sase-1nf.14.1.3, the top-ranked producer). That phase's commit was lost when its agent crashed and a workspace lease reset discarded the changes. The diff was recovered as file:explicit:cc1fcd3f9d4bd944a9c454b5 and is being re-landed by the sase-1nf.14.1 closeout. Re-measure after it lands.
>
> **References:** research:202610/tui\_gc\_fixed\_soak\_20261029.md, research:202610/tui\_gc\_fixed\_capture\_20261028.md, file:explicit:524eeed80cfe9f15a74f0182

> **+1** by `sase-1t3.land` · 2026-11-18 22:25:27 EST
> **Observed since:** 2026-11-18 22:16:23 EST
>
> Independent repro from the sase-1t3 landing (proposed by sase-1t3.14 note #9, regraded without tracemalloc): live TUI instance 1886c10a (pid 3820644, build 194b1a1ef4 with every sase-1t3 heap-diet phase, no SASE_TUI_HEAP/GC_CENSUS) ran 4.1 h on athena 2026-11-18T23:12Z-2026-11-19T03:18Z. ~/.sase/logs/tui_stalls.jsonl filtered by app_instance_id: gen-2 n=190 p50 2.01 s p95 3.07 s max 4.47 s; loop hitches 1,581 s of 14,771 s wall (10.7%); RSS 3.73 GB at 30 min, 3.74 GB at 4.1 h (max 4.67 GB); allocated blocks 9.0M at 30 min, 12.0M at end (max 14.3M); default executor never saturated. The hijack storm and the whole-file log caches are gone, so the residual multi-second gen-2 pauses persist after sase-1t3. Related measurement owner: in-progress sase-1sl.4.

## References

- file:explicit:ad1e7ce90193b27acc2942c4
- research:202610/tui\_gc\_fixed\_soak\_20261029.md
- research:202610/tui\_gc\_fixed\_capture\_20261028.md
- file:explicit:524eeed80cfe9f15a74f0182

## Lineage

```mermaid
flowchart TD
    n0["sase-1nc: TUI GC policy still permits 32-second main-thread collections and recurrent multi-second hitches [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:12g][1] | Verify newly recorded repair tasks before marking them ready | 1 |
| read-by | [agent:9b][2] | Check status of follow-up tasks filed by the athena/apollo operational log audit to triage which issues remain open | 1 |
| read-by | [agent:a4][3] | Check existing athena memory-pressure / TUI GC work to relate it to today's swap thrash in the athena load report | 1 |
| read-by | [agent:research.3a.cdx][4] | Independently assess high-impact task candidates and current evidence | 1 |
| read-by | [agent:research.3a.grk][5] | Need details of high-evidence product and CI candidate task beads for impact ranking | 1 |
| read-by | [agent:research.4a.cdx][6] | Evaluate high-impact security, data preservation, capacity, and interaction candidates for independent top-seven report | 1 |
| read-by | [agent:research.4a.cld][7] | Evaluate TUI GC hitch bead as a user-facing candidate for next-7 ranking | 1 |
| read-by | [agent:research.4a.final][8] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.gem][9] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:research.4a.grk][10] | Need full details of remaining high-impact unowned task candidates after excluding sase-1ra seeds | 3 |
| read-by | [agent:research.5k.final][11] | Check status of existing TUI GC/heap tracks referenced by researchers for consolidated slowdown report | 1 |
| read-by | [agent:research.5k.gem][12] | Need to check measured repair task sase-1nc | 1 |
| read-by | [agent:research.5k.grk][13] | Need GC freeze epic and policy-bead details for independent TUI slowdown research | 1 |
| read-by | [agent:sase-1nf.14.1.land--2][14] | confirm follow-up stays open | 1 |
| read-by | [agent:sase-1t3.land][15] | Candidate duplicate for a sase-1t3 landing follow-up | 1 |
| read-by | [agent:sase-1tz.2.1.10][16] | heap_retainers evidence target | 1 |
| read-by | [agent:sase-1tz.2.1.9][17] | Need the linked GC-policy task context before recording phase evidence | 2 |
| read-by | [agent:sase-1tz.2.1.land][18] | Land sase-1tz.2.1: check coordination bead status | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.a4.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cld/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5k.final/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5k.gem/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5k.grk/README.md
[14]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nf.14.1.land.md
[15]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t3.land/README.md
[16]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.2.1.10/README.md
[17]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.2.1.9/README.md
[18]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md

<!-- sase:referenced-by:end -->
