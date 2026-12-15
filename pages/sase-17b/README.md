# Bead: sase-17b — just check fails at lint (pyscripts): visual-maintenance tool references violate closer-dir rule

[Bead Pages](../README.md) / sase-17b

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-5y.beads\_navigation.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5y.beads_navigation.0/README.md) · **Size:** large
**Created:** 2026-09-23 18:53:39 EDT · **Closed:** 2026-10-26 13:52:58 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-12n][1] | Earlier Rule 2 closer-dir instance for a different tool (tools/sase_bead); same gate, distinct remediation target |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-12n/README.md

<!-- sase:links:end -->

## Description

`just check` fails on a clean tree at `lint (pyscripts)` before reaching pytest.
`just _lint-pyscripts` runs `tools/pyscripts-260801` and emits Rule 2
closer-dir errors for the visual-maintenance tool references:

- `tools/fix_tui_screenshots` referenced by
  `tests/ace/tui/visual/_visual_capture.py`,
  `tests/ace/tui/visual/_visual_maintenance_cli.py`, and
  `tests/ace/tui/visual/test_fix_tui_screenshots.py`, but
  `tests/ace/tui/tools/` exists
- `tools/run_pytest` referenced by nine `_visual_maintenance*.py` modules,
  but `tests/ace/tui/tools/` exists
- `tools/render_visual_snapshot_failure_report` referenced by
  `tests/ace/tui/visual/_visual_maintenance_manifest.py`, but
  `tests/ace/tui/tools/` exists

Observed while verifying an unrelated Beads navigation split; the working
tree change touches only `beads_navigation*.py` and one Beads test file.

---

\## CI failure

- **Node:** `tools/pyscripts-260801::Rule 2 visual-maintenance closer-dir references`

Deterministic static lint failure, not a flake: reproduced on the clean
tree via `git stash -u` (baseline `just _lint-pyscripts` exits 1 with the
identical Rule 2 lines), then restored with `git stash pop`. `just check`
stops at the lint stage, so no pytest lane runs.

---

\## CI failure

- **Node:** `tools/pyscripts-260801::Rule 2 visual-maintenance closer-dir references`

Deterministic static lint failure reproduced on the clean tree via git stash (identical Rule 2 output); just check stops before pytest.

## Notes

[2026-09-23T23:16:50Z · sase-177.land] ROOT CAUSE EVIDENCE (sase-177.land, workspace-local): in my workspace the Rule 2 errors came from an untracked, gitignored tests/ace/tui/tools/ directory containing only a stale __pycache__/ (test_reader_*.cpython-314 .pyc files from a since-moved test package). git ls-files tests/ace/tui/tools is empty. After rm -rf tests/ace/tui/tools, lint (pyscripts) passed (sase tool run e23099f51ab8ac31ea1b682a66439820). Likely fix: have tools/pyscripts ignore directories that hold only __pycache__ (or untracked dirs), rather than changing the visual-maintenance references.

[2026-10-26T17:52:58Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Same root cause as sase-12n (a stale cache-only tests/ace/tui/tools/ dir), fixed by 4b3699f0dc 'ignore cache-only script directories in pyscripts lint'. pyscripts-260801 exits 0 here even with that __pycache__ dir present, and lint is green at HEAD.

## Lineage

```mermaid
flowchart TD
    n0["sase-17b: just check fails at lint (pyscripts): visual-maintenance tool references violate closer-dir rule [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-177.land][1] | Pyscripts failure I reproduced; stale __pycache__ dir | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.land/README.md

<!-- sase:referenced-by:end -->
