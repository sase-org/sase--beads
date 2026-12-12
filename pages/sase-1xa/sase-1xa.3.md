# Bead: sase-1xa.3 — Real area cards and bead verb hints

[Bead Pages](../README.md) / [sase-1xa](README.md) / sase-1xa.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m6.md) · **Assignee:** `sase-1xa.3` · **Size:** small
**Created:** 2026-12-12 09:54:53 EST · **Closed:** 2026-12-12 10:46:36 EST
**Plan:** [202612/footprint\_evidence\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/footprint_evidence_fixes.md)

## Description

cli: make `sase footprint show <area>` render the area summary in rich and markdown, and answer invented `sase bead` verbs with the right command. Closes sase-1x8.

## Notes

[2026-12-12T15:46:11Z · sase-1xa.3] PROPOSED FOLLOW-UP: tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads still flakes — already tracked by sase-1v2. It was the only failure in this phase check run eebbcfe6823df8fa44a4a6df144259e3 (1 failed, 64783 passed) and leaks one FinalizerInventoryWorkerResult. It reproduces on a clean worktree of base 7ea3c61c27 (1 of 12 runs, same leaked type) and in 1 of 5 runs on this tree. Corroboration for sase-1v2, not a new bead.

[2026-12-12T15:46:16Z · sase-1xa.3] PROPOSED FOLLOW-UP: evidence_sentence explains too_new with a gate that is already met — "Too new for review (cli:bead.list in catalog since 2026-10-28): needs 30 active days (46 so far)." The unmet gate is min_catalog_days (60 days in the catalog), not active days. src/sase/footprint/render/_report.py, too_new branch. Phase sase-1xa.4 already edits evidence_sentence, so it can fix this there.

[2026-12-12T15:46:36Z · sase-1xa.3] Area cards: 'sase footprint show <area>' renders the area summary in rich and markdown with actor, window, and observed active days; JSON unchanged; closes sase-1x8. The TUI shares area_card_panel, so two Statistics Footprint PNG goldens were regenerated and inspected (one added line; one scrollbar thumb). Bead verb hints: the 14 invented verbs in the plan print one error line plus the right command, exit 2, with no new commands, catalog entries, or completions; other unknown verbs keep the argparse message. Ran each suggested command except 'bead note' live, and a test parses every suggestion. Check run eebbcfe6823df8fa44a4a6df144259e3: every lint, docs, and validation gate passed; scoped tests 64783 passed, 1 failed. That failure is the sase-1v2 flake, reproduced on the clean base commit and recorded as a PROPOSED FOLLOW-UP.

## Dependencies

- **Blocks:** [sase-1xa.4](sase-1xa.4.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xa.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.3/README.md) | [sase-1xa.3](sase-1xa.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`eacf94d`](https://github.com/sase-org/sase/commit/eacf94d417a5937b89de9c39b9ce20f7c84307ce) | fix(footprint): render real area cards and hint invented bead verbs | [sase-1xa.3](sase-1xa.3.md) | 2026-12-12 10:48:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xa.3][1] | Need the phase scope and design file | 3 |
| read-by | [agent:sase-1xa.4][2] | Phase handoff notes for sase-1xa.4 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.4/README.md

<!-- sase:referenced-by:end -->
