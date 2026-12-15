# Bead: sase-1og — check-full flake-baseline gate exits 2: duplicate fixed-at entry for test\_dev\_extension\_exposes\_every\_collected\_name

[Bead Pages](../README.md) / sase-1og

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.14m](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.14m.md) · **Size:** xsmall
**Created:** 2026-10-26 14:03:19 EDT · **Closed:** 2026-10-27 10:23:29 EDT

## Description

`tools/selection_health --fail-on-new-flake` (the "flake baseline" step, the last gate
of `just check-full` at Justfile:907) exits 2 on master HEAD 60832648be before
judging any flake:

  flake baseline gate: tests/reproducible_flake_baseline.txt:408: duplicate fixed-at
  entry for tests/test_check_sase_core_rs_bindings_tool.py::test_dev_extension_exposes_every_collected_name

ROOT CAUSE: the baseline holds two `# fixed-at:` directives for the same node:
- line 380: `# fixed-at: 2026-09-08T22:11:29Z ...` (added by a5e642c929, 2026-09-08)
- line 408: `# fixed-at: 2026-09-22T13:25:12Z ...` (added by e8d238688f, 2026-09-22)
The baseline parser in tools/selection_health (~L112-115) raises ValueError on a
duplicate fixed-at node, so every `just check-full` since 2026-09-22 ends red on its
flake-baseline step no matter what the test records say.

Fix: keep one directive per node. Keep the later 2026-09-22 instant (it retires the
evidence of both fixes) with a preceding comment naming both commits, and drop the
other. Then rerun `.venv/bin/python tools/selection_health --fail-on-new-flake` and
confirm it reaches a real verdict.

Related cleanup in the same file (optional; it does not affect the exit code):
several baseline entries point at flake beads closed as fixed in the 2026-10-26
backlog triage and can become fixed-at retirements or be removed: sase-sf, sase-xb,
sase-12h, and sase-x6 (lines ~307-309 still list the pre-split node ids). The sase-12a
entry also has a stale path.

---

\## CI failure

- **Node:** `tools/selection_health --fail-on-new-flake (tests/reproducible_flake_baseline.txt:408)`

Deterministic parse error: tools/selection_health raises ValueError('duplicate fixed-at entry') when it loads the baseline, before reading any test records. Reproduced at 60832648be with exit 2.

## Notes

[2026-10-27T14:23:29Z · sase-1ou.1] Phase sase-1ou.1: duplicate fixed-at for test_dev_extension_exposes_every_collected_name removed (kept 2026-09-22 e8d238688f instant with comment naming a5e642c929+e8d238688f); gate now exits 1 with a truthful verdict instead of exit 2 (was: line 408 duplicate error on every run). Reconciled 64 exceedances -> 41: 14 nodes baselined under open beads (9x sase-18t, sase-13a, sase-1em, sase-137[agents-param], sase-1nr, sase-1ny), 9 fixed-at for verified fixes (parser_stats x2 dc2cc11324, gc/statistics x3 43314db7ad, auto_restart f2a7b802f9, config_center 69b492c278, docs goldens x2 8531a39a0a; each verified: all failing trees predate the fix), pruned 49 dead fixed-at + entries of closed sase-sf/sase-xb/sase-12h/sase-x6/sase-12a (10 stale nodes were never in the baseline). Added regression test test_committed_flake_baseline_parses_through_the_tool_parser (fails on pre-fix file with the exact sase-1og error, passes now; 20/20 in test_selection_health_tool.py). Remaining 41 exceedances: 5 epic-owned class-b (completion snapshot x2 sase-1om; capacity scan x3 sase-1oj) + 36 class-d named in 4 PROPOSED FOLLOW-UP notes on sase-1ou.1. Verify: selection_health --fail-on-new-flake exit 1; sase tool run check 58064 passed with only the 3 known reds (import_budget, 2x snapshot) that reproduce on the clean base.

## Lineage

```mermaid
flowchart TD
    n0["sase-1og: check-full flake-baseline gate exits 2: duplicate fixed-at entry for test_dev_extension_exposes_every_collected_name [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.1][1] | need task bead context for phase | 1 |
| read-by | [agent:sase-1ou.6.land--3][2] | Recheck parent-owned tasks, recovery evidence, and owner-decline exception | 2 |
| read-by | [agent:sase-1pt.9.1][3] | Check whether the clean-base completion snapshot and value-slot failures already have an active owner | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pt.9.1/README.md

<!-- sase:referenced-by:end -->
