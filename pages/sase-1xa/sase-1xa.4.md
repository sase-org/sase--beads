# Bead: sase-1xa.4 — Re-baseline broken evidence, complete the catalog, and prove the Dec 26 list

[Bead Pages](../README.md) / [sase-1xa](README.md) / sase-1xa.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m6.md) · **Assignee:** `sase-1xa.4` · **Size:** medium
**Created:** 2026-12-12 09:54:53 EST · **Closed:** 2026-12-12 12:20:07 EST
**Plan:** [202612/footprint\_evidence\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/footprint_evidence_fixes.md)

## Description

evidence: mark features whose recording was broken with measured_from, fix the modal catalog scan, classify generated-prompt macros as automation, explain the new states, move the core pin, update the docs, and dry-run the Cold lens for 2026-12-26.

## Notes

[2026-12-12T16:19:41Z · sase-1xa.2] From sase-1xa.2: the recorder repaired more IDs than the plan lists for measured_from. The exact extra IDs are in the HANDOFF note on sase-1xa.2; without them the Cold list keeps about 30 false TUI rows.

[2026-12-12T17:19:46Z · sase-1xa.4] PROPOSED FOLLOW-UP: tests/shard_timings.json has drifted past its limit again — tests/test_test_shards.py::test_committed_table_measured_count_has_not_drifted_too_far fails on the clean base 79ade3e406 (6318 files found vs 5263 measured, 20.05% vs a 20% limit), so every agent check that selects it is red. This phase added no test files. Fix: just refresh-shard-timings. An earlier occurrence, sase-14r, is closed.

[2026-12-12T17:19:53Z · sase-1xa.4] PROPOSED FOLLOW-UP: existing flake sase-1ht recurred, no new bead needed — test_stream_json_lines_dispatches_stderr_during_a_large_stdout_burst failed once in check run 67bee0ff0a1a54ab0286a684322857ef at load ~30 ("child never confirmed both pipes were written"), then passed 6 of 6 runs on the same tree and on the clean base.

[2026-12-12T17:19:59Z · sase-1xa.4] HANDOFF for the land agent. Cold lens dry run (everyone, 60d, today=2026-12-26, throwaway copy of athena ledger): 2599 rows in the plan -> 1667 with the core phase -> 1497 now (1501 until the day after the new catalog is first folded, when the 4 dropped base-class dialogs retire). Of the 1497: 854 CLI options, 244 commands, 264 TUI keys, 116 views and dialogs, 19 macros; 0 scheduler jobs, 0 config leaves, 0 tui:copy.*, 0 IDs marked measured_from. To repeat it: copy the ledger with the sqlite backup API, run footprint_ingest_catalog on the copy with the checked-in catalog, then fetch_report(build_report_request(lens="cold", actor="everyone", store_path=copy, today="2026-12-26")). tui:machines.show_agents and tui:snippets.follow_relation are still listed although their default key is or may be broken; see the sase-1xa.2 follow-up. measured_from is 2026-12-13: if this lands later, or a machine updates after that day, move the date in overlay.yml.

[2026-12-12T17:20:07Z · sase-1xa.4] Re-baselined repaired features, completed the dialog catalog, split macro actors, explained the new states, moved the core pin, updated docs. overlay.yml marks 54 keys (174 IDs) measured_from 2026-12-13; checked by running the old and new recorders over every binding and mode key: no repaired ID or alias target is unmarked. Catalog gained the 14 missing dialogs and lost the 4 base classes nothing opens; dialog src paths now resolve, so all 174 dialogs have a LOC for Cold sorting (0 before). Macro actor checked on live launch history: 86 parentless generated rows are now automation. Pin moved to sase-core cb4ddab1. Dec 26 Cold dry run: 2599 -> 1497 rows with no job, config leaf, Copy-as key, or marked feature. sase tool run check (67bee0ff0a1a54ab0286a684322857ef): all lint, docs, and validation gates passed; 64911 tests passed, 2 failed. One fails identically on the clean base (shard timings drift), the other is the sase-1ht flake; both are recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [sase-1xa.1](sase-1xa.1.md) ✓ · ⧖ 2026-12-12
- **Depends on:** [sase-1xa.2](sase-1xa.2.md) ✓ · ⧖ 2026-12-12
- **Depends on:** [sase-1xa.3](sase-1xa.3.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xa.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.4/README.md) | [sase-1xa.4](sase-1xa.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7216725`](https://github.com/sase-org/sase/commit/7216725c1a10ef8ed25cf5ae37d8f1e2754ae5a6) | fix(footprint): keep features with broken evidence off the deletion list | [sase-1xa.4](sase-1xa.4.md) | 2026-12-12 12:21:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xa.3][1] | Verify the suggested descendants command runs | 1 |
| read-by | [agent:sase-1xa.4][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.4/README.md

<!-- sase:referenced-by:end -->
