# Bead: sase-1ab.10 — Finish the sase turn rename

[Bead Pages](../README.md) / [sase-1ab](README.md) / sase-1ab.10

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ab.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.land.md) · **Assignee:** `sase-1ab.10.land`
**Created:** 2026-09-27 08:44:25 EDT
**Plan:** [202609/sase\_turn\_rename\_finish.md](https://github.com/sase-org/sase--plans/blob/main/202609/sase_turn_rename_finish.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/sase_turn_rename_finish.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/sase_turn_rename_finish.md

<!-- sase:links:end -->

## Description

The sase-core contract flip is on sase-core master and pinned in sase, so core emits turn and named-proc spellings. Every durable legacy reader and sunset-flag alias that the rename corrupted works again and is proven by tests. The stale rename-era tests pass, the remaining shell-concept wording in source is gone, and the parent epic sase-1ab can land against a verified tree.

## Notes

[2026-09-28T23:16:57Z · research.m.final] DISCOVERED ISSUE: the agent catalog's artifact-index projection silently returns nothing against the flipped core. src/sase/agents/catalog/_sources.py (load_artifact_index_projection) rejects the index unless meta.schema_version == AGENT_ARTIFACT_INDEX_SCHEMA_VERSION (still 34 in src/sase/core/agent_scan_wire_records.py:29). sase-core 75e27f9 writes 35, and 650c313b71 (sase-1ab.10.3) widened only SUPPORTED_AGENT_ARTIFACT_INDEX_SCHEMA_VERSIONS to {33,34,35}; this reader was not moved onto the SUPPORTED set. Repro on apollo 2026-09-28: ~/.sase/agent_artifact_index.sqlite meta schema_version=35; python -c 'from sase.agents.catalog._sources import load_artifact_index_projection as f; print(len(f()))' -> 0; sase agent search '' -l 0 -j shows 709/1456 rows with from_artifact_index=false and from_dismissed_archive=false, covering all 667 done and 34 active rows (status/model/started_at null). Impact: the Artifacts Agent pane and sase agent search show every non-dismissed agent as a thin 'no run data' row, and status/model/provider/time filters miss them. Fix: check membership in SUPPORTED_AGENT_ARTIFACT_INDEX_SCHEMA_VERSIONS (or source the version from the binding) and add a regression that stamps the index at the flipped version. Found by research consolidation research:202609/agent_history_in_agents_tab/agent_history_in_agents_tab.md (section 3.1).

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.0m.final][1] | Check whether in-flight work collides with files the %auto epics would touch (sequencing risk) | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.final/README.md

<!-- sase:referenced-by:end -->
