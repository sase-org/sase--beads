# Bead: sase-ls — Move the artifact-file index into sase-core's Rust indexed storage

[Bead Pages](../README.md) / sase-ls

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-l6.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-l6.6/README.md) · **Size:** large
**Created:** 2026-08-14 07:54:15 EDT · **Closed:** 2026-08-14 10:46:14 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-lr][1] | this epic's store-pruning follow-up for the same three JSONL stores; a retention policy and a storage-format migration are complementary, not competing, and should be sequenced by whoever picks either up. RELATED: sase-kh — prior art for... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lr/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-l6.6 (land phase of epic sase-l6, SASE CONTEXT incremental enrichment); named as follow-up 2 in plans:202608/sase_context_incremental.md.

The artifact-file index (~/.sase/artifacts/index.jsonl, 7.68 MB / 7,747 rows as of 2026-08-13, larger now) is a single JSONL file re-parsed by every process that reads it (src/sase/core/artifact_file_explicit.py:read_artifact_file_index). Epic sase-l6 phase sase-l6.2 added a process-wide revalidating snapshot cache on top of it (one parse per process per store change), which was deliberately scoped as a caching fix, not a storage-format change — the plan explicitly called moving the index into Rust core's indexed storage 'a schema decision' out of scope for that phase.

Scope: evaluate migrating this index into sase-core's indexed storage (crates/sase_core), following the Rust-core-backend-boundary convention already used for the agent-artifact-index sqlite DB (see sase-kh), so parsing cost and memory footprint stop scaling with every reading process across the fleet, not just within one process's cache lifetime. Take epic sase-l6's measurements (per-lane resolver cost tables in the sase-l6.1/sase-l6.6 close notes and docs/perf_runbook.md) as the sizing input. Work in sase-core through /sase_repo (sase repo open sase-core) and read that repo's AGENTS.md first.

## Notes

[2026-08-14T11:54:35Z · sase-l6.6] RELATED: sase-lr — this epic's store-pruning follow-up for the same three JSONL stores; a retention policy and a storage-format migration are complementary, not competing, and should be sequenced by whoever picks either up. RELATED: sase-kh — prior art for moving a similarly-shaped per-process-reparsed store (the agent-artifact-index sqlite DB) into sase-core, useful as a template for scope and API shape.

[2026-08-14T14:46:14Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). All six are sase-l6 land-phase follow-ups on a path the epic already fixed with process-wide revalidating snapshot caches: store pruning/rotation, moving the artifact-file index into Rust indexed storage, scoping show_empty()'s cache clear, cold-cache re-measurement, auditing non-TUI read_artifact_file_index callers, and one bench budget (bench_tui_jk selected-tribe fold level 1, ~48 ms vs a 40 ms p95 budget on a 64-core host at loadavg ~30). No independent reporters, no user-visible defect. The one resolver kept open from this cluster is sase-lw, which measured 400-800 ms per TUI selection with no cache at all. Store growth stays visible: ~/.sase/artifacts/index.jsonl is 7.8 MB today -- re-file with a +1 and a fresh figure if it starts costing real latency.

[2026-08-25T22:00:21Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-lr

## Lineage

```mermaid
flowchart TD
    n0["sase-ls: Move the artifact-file index into sase-core's Rust indexed storage [closed]"]
```
