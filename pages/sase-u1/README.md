# Bead: sase-u1 — test\_default\_config\_matches\_public\_schema flakes under the full parallel lane across ~10 workspaces since 2026-08-07, including on a clean tree

[Bead Pages](../README.md) / sase-u1

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-tt.land--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-tt.land.md) · **Size:** large
**Created:** 2026-08-25 19:52:35 EDT · **Closed:** 2026-09-18 12:14:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | Config-schema comparison passes serially and fails only in the parallel lane, including on a clean tree - same process-global leak class this epic targets. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/test_config_schema.py::test_default_config_matches_public_schema`
- **Repro:** `just test-cost`

Promoted by `just selection-health --fail-on-new-flake` as a reproducible flake over the durable host record store. This is the broadest evidence set of the six nodes the gate currently promotes: 12 gate-eligible (<=5-failure) full-run records spanning 2026-08-07 through 2026-08-24 across roughly ten independent workspaces.

- 20260807T144605Z-7ca08ae0ef47 (4 failures)
- 20260818T004754Z-0b8bac8376a5 (1 failure)
- 20260820T134512Z-82e68005f079 (3 failures)
- 20260824T181936Z-54ede7fa5d07 (4) / 182506Z-cbea4f23b255 (3) / 182958Z-f72ff9f38564 (5)
- 20260824T183737Z-cbea4f23b255 (3) / 185523Z-d88994bd816d (4) / 190646Z-d88994bd816d (4)
- 20260824T190945Z-54ede7fa5d07 (3)
- 20260824T195813Z-ad9ed74aff24 (CLEAN tree, 2 failures)
- 20260824T200113Z-04299c29e7d7 (1 failure)

The clean-tree record on 2026-08-24 is the decisive one: it rules out uncommitted edits to `src/sase/default_config.yml` or the public schema as the whole story, so there is a real ordering or process-global-state race underneath. The 2026-08-24 cluster (9 records in ~2 hours) suggests something landed that day made it much easier to hit.

PASSES SERIALLY on master f56cf4333: `.venv/bin/python -m pytest -q -p no:randomly tests/test_config_schema.py::test_default_config_matches_public_schema` gives `passed` in 0.10s. It also passed in the full 37073-node check-full run driven from this workspace (monitor hxz0b4zxzgcw).

Worth checking against sase-j7 ("Fix the sase-ct flake class at its root - process-global state leaking between tests"), and against the config-cache isolation work already retired in tests/reproducible_flake_baseline.txt under sase-nv (3a22ff04f, "fix(config): isolate config cache from test-owned CONFIG_DIR") -- this node may be the same leak class surfacing at a different assertion.

Reported by epic sase-tt's land agent (sase-tt.land) while triaging the flake gate before closing sase-tt. Not caused by that epic: the evidence starts 18 days before it existed.

## Notes

[2026-09-14T02:04:30Z · sase-zt.6.5.land] NODE-ID UPDATE from the same sase-zt.6.5.3 note #6 proposal after the current test split: the collectable gate ID is tests/test_config_schema.py::test_default_config_matches_public_schema.

## +1 Evidence

> **+1** by `sase-zt.6.5.land` · 2026-09-13 21:57:58 EDT
> **Observed since:** 2026-09-13 21:40:25 EDT
>
> PROPOSED BY sase-zt.6.5.3 note #6, corroborated by sase-zt.6.5.land: the current selection-health gate at main 5a280bddb still reports tests/test_config_schema.py::test_config_schema_validates_dispatch_machine_records from records later than its existing fixed-at cutoff. The node passed the phase final full test-cost run, so this is historical gate impact rather than a new current-tree reproduction.

## Lineage

```mermaid
flowchart TD
    n0["sase-u1: test_default_config_matches_public_schema flakes under the full parallel lane across ~10 workspaces since 2026-08-07, including on a clean tree [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0th--code][1] | Checking whether this closed bead already covers the ace.keymaps tool_runs schema mismatch I just reproduced | 1 |
| read-by | [agent:sase-1c1.11--4][2] | Confirm clean-base evidence for the recurring public config schema test failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0th.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.11.md

<!-- sase:referenced-by:end -->
