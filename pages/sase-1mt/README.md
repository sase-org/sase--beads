# Bead: sase-1mt — Marker-audit catalog stale after write\_json\_marker\_atomic on done.json helpers

[Bead Pages](../README.md) / sase-1mt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.11m--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.11m.md) · **Size:** small
**Created:** 2026-10-18 19:17:17 EDT · **Closed:** 2026-10-19 08:39:49 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1by][1] | Same path-passing audit test; sase-1by is session_root_tab/_target_for_dir, this bead is write_error_done_marker |
| related | [bead:sase-1mv][2] | sase-1mt is the marker-audit catalog drift that slipped through this selection gap |
| related | [bead:sase-zi][3] | Same mutation-audit module; sase-zi is the restart _write_recovery_files tuple, this bead is the done.json atomic-write catalog drift |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1by/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1mv/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-zi/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/test_agent_artifact_marker_mutation_audit.py::test_tracked_marker_mutation_sites_are_reviewed`

`sase tool run check` 61a94752779044b5903b2dce2930ee5e (19m32s) failed 4 of 56,496 after lint/mypy/symvision green. The dirty tree is only PROC_GEAR_HUE (`#48CAE4` → `#5F87FF`) plus 9 inspected PNG goldens; no `src/sase/axe/**` files are dirty.

The four nodes are one catalog drift:

- `test_tracked_marker_mutation_sites_are_reviewed` — reviewed set still names `src/sase/axe/run_agent_exec_markers.py:write_done_marker_and_update_index` and `src/sase/axe/run_agent_runner_finalize.py:write_error_done_marker`; AST no longer classifies them as mutation sites.
- `test_reviewed_marker_mutation_sites_match_expected_mutations` — expected `('open','dump')` for both; they now call `write_json_marker_atomic`.
- `test_reviewed_marker_mutation_sites_declare_lifecycle_coverage` — KeyError on the first of those two keys (triaged FLAKY; same missing AST site).
- `test_tracked_marker_path_passing_sites_are_reviewed` — AST now reports `write_error_done_marker` as an unreviewed path-passing site.

`write_done_marker_and_update_index` writes `done.json` via `write_json_marker_atomic` then `update_agent_artifact_index_for_marker_mutation`. `write_error_done_marker` does the same after reading `agent_meta.json`. Review whether `write_json_marker_atomic` should count as a tracked mutation helper, then update `_REVIEWED_MARKER_MUTATION_CONTEXTS` / `_REVIEWED_PATH_PASSING_CONTEXTS` (or the scanner) accordingly.

Related but different sites: sase-zi (restart `_write_recovery_files` tuple), sase-1by (`session_root_tab` / `_target_for_dir` path-passing).

---

\## CI failure

- **Node:** `tests/test_agent_artifact_marker_mutation_audit.py::test_tracked_marker_mutation_sites_are_reviewed`

Static AST catalog vs source: the same four nodes fail because write_done_marker_and_update_index and write_error_done_marker call write_json_marker_atomic, not open/dump. Repeating the assertion does not change the source.

## Notes

[2026-10-19T12:39:49Z · sase-1mk.9.7.land] Fixed by phase sase-1mk.9.7.1; the atomic marker audit repair passed all 15 required tests. Release Full CI 39229885153 and Master Gate 39237716543 passed. Evidence: file:explicit:588c932adae1aadce88ef449.

## Lineage

```mermaid
flowchart TD
    n0["sase-1mt: Marker-audit catalog stale after write_json_marker_atomic on done.json helpers [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:18y][1] | Check whether the current unreviewed recovery marker context already has a task | 1 |
| read-by | [agent:1dr--1][2] | Check whether the older marker-audit task matches this compact-loader mutation site or is a separate fixed defect | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.18y/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1dr.md

<!-- sase:referenced-by:end -->
