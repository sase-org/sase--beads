# Bead: sase-1xa.1 — Evidence rules and macro origin in sase-core

[Bead Pages](../README.md) / [sase-1xa](README.md) / sase-1xa.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m6.md) · **Assignee:** `sase-1xa.1` · **Size:** medium
**Created:** 2026-12-12 09:54:52 EST · **Closed:** 2026-12-12 10:42:17 EST
**Plan:** [202612/footprint\_evidence\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/footprint_evidence_fixes.md)

## Description

core: in sase-core, add a per-feature measured_from day to Footprint queries, report features whose non-use cannot be observed as not_measured, count prefix-mode keys as keyboard use in dead-paths, and expose prompt_origin on macro usage rows.

## Notes

[2026-12-12T15:42:05Z · sase-1xa.1] PROPOSED FOLLOW-UP: existing flake sase-1vv recurred, no new bead needed — agent_scan query_cache identical_revalidate_is_cheaper_than_cold_decode failed once under the full sase-core gate (cold 107ms, warm 118ms, load ~25, tool run 287a7fe605df09ab72932cc7c9dbcaaa), then passed alone and in the next full gate.

[2026-12-12T15:42:17Z · sase-1xa.1] sase-core only; no new binding and no schema bump.
WHAT CHANGED: (1) QueryRequestWire.measured_from (ID or trailing-* glob -> day, validated, exact then longest glob); age runs from the later of first_in_catalog and measured_from, recorded use stays used, and the matched day returns as optional FeatureRowWire.measured_from. (2) unchanged_settings=drop: scheduler jobs (auto with a parent) and config leaves with no recorded use are not_measured, before and after imports; routines stay measured and protected rows stay rare_by_design. (3) dead-paths counts via=mode as keyboard use for mode_key rows. (4) prompt_origin goes agent_meta -> AgentMetaWire -> optional MacroUsageRowWire.prompt_origin, with no index rebuild. Also, because of (2), an area card's unused_by_loc now leaves out not_measured rows.
VERIFIED: `sase tool run check` green in sase-core (run 4c1c04c2ebbad826e6af7fd40113b9ce), with tests for each rule, including a feature past the catalog gate but inside its measured_from window. Dry run on a throwaway copy of athena's ledger (cold, everyone, 60d, today=2026-12-26): 2596 -> 1667 rows with 0 auto and 0 config; mode_key rows in dead-paths 15 -> 0. The installed older core accepted and ignored measured_from.
FOR PHASE evidence: move sase-core-revision.txt past this commit before relying on any of this; measured_from on tui:copy.* and tui:gate.* alone took Cold to 1582.

## Dependencies

- **Blocks:** [sase-1xa.4](sase-1xa.4.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xa.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.1/README.md) | [sase-1xa.1](sase-1xa.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@cb4ddab`](https://github.com/sase-org/sase-core/commit/cb4ddab19916e895865d3478b0658b64ba3e64f2) | feat(footprint): report only features whose non-use is observable | [sase-1xa.1](sase-1xa.1.md) | 2026-12-12 10:43:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xa.1][1] | Confirm the phase closed | 2 |
| read-by | [agent:sase-1xa.3][2] | Verify the suggested descendants command runs | 1 |
| read-by | [agent:sase-1xa.4][3] | Phase handoff notes for sase-1xa.4 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.4/README.md

<!-- sase:referenced-by:end -->
