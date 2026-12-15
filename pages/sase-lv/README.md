# Bead: sase-lv — Audit non-TUI callers of read\_artifact\_file\_index for the same per-call re-parse pattern

[Bead Pages](../README.md) / sase-lv

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-l6.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-l6.6/README.md) · **Size:** medium
**Created:** 2026-08-14 07:57:25 EDT · **Closed:** 2026-08-14 10:46:14 EDT

## Description

Proposed by phase bead sase-l6.6 (land phase of epic sase-l6, SASE CONTEXT incremental enrichment); named as follow-up 5 in plans:202608/sase_context_incremental.md.

Epic sase-l6 phase sase-l6.2 added a process-wide revalidating snapshot cache inside read_artifact_file_index() (src/sase/core/artifact_file_explicit.py), scoped to fix the TUI's per-agent-selection re-parse cost. Callers outside the TUI now inherit that cache automatically (same module-level cache), which is a free win, but they were not individually audited for their own per-call re-parse patterns or usage shape:

  src/sase/artifact_cli/prune.py:68            (CLI, one-shot -- likely fine as-is)
  src/sase/axe/run_agent_exec_finalize_artifacts.py:250  (per-agent-run finalization -- may call
                                                            this once per finalize; worth checking
                                                            whether that is now effectively free or
                                                            still a bottleneck at scale)
  src/sase/core/artifact_file_reclaim.py:164
  src/sase/core/artifact_file_facade.py (re-exports read_artifact_file_index and
                                          list_indexed_artifact_files publicly)

Scope: confirm each of these callers benefits from (or at least is not harmed by) the new snapshot cache, and check whether any of them have a same-process, high-frequency call pattern (e.g. batch finalization of many agents) that would benefit from the same treatment the TUI got, now that a cache exists to lean on.

## Notes

[2026-08-14T14:46:14Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). All six are sase-l6 land-phase follow-ups on a path the epic already fixed with process-wide revalidating snapshot caches: store pruning/rotation, moving the artifact-file index into Rust indexed storage, scoping show_empty()'s cache clear, cold-cache re-measurement, auditing non-TUI read_artifact_file_index callers, and one bench budget (bench_tui_jk selected-tribe fold level 1, ~48 ms vs a 40 ms p95 budget on a 64-core host at loadavg ~30). No independent reporters, no user-visible defect. The one resolver kept open from this cluster is sase-lw, which measured 400-800 ms per TUI selection with no cache at all. Store growth stays visible: ~/.sase/artifacts/index.jsonl is 7.8 MB today -- re-file with a +1 and a fresh figure if it starts costing real latency.

## Lineage

```mermaid
flowchart TD
    n0["sase-lv: Audit non-TUI callers of read_artifact_file_index for the same per-call re-parse pattern [closed]"]
```
