# Bead: sase-18v — Snippet CLI (and restart CLI) tests assert a full tmp path that Rich truncates or wraps under the long agent-workspace basetemp

[Bead Pages](../README.md) / sase-18v

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-18f.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md) · **Size:** small
**Created:** 2026-09-25 00:36:43 EDT · **Closed:** 2026-10-08 10:18:20 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/close_top_ten_impact_task_beads.md][1] | Rank 10. Make snippet and restart CLI tests basetemp-independent. |
| related | [bead:sase-13u][2] | Same long agent-workspace basetemp root cause (renderer truncates a full tmp path); sase-13u fixed 11 ACE TUI nodes, these are CLI nodes |
| related | [bead:sase-14o][3] | Both are clean-master failures that pass in the governed lane but fail raw pytest in agent workspaces (host-environment leakage) |
| related | [bead:sase-18w][4] | Both break only under the long agent-workspace pytest basetemp; fix one path-length assumption each |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/close_top_ten_impact_task_beads.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13u/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14o/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18w/README.md

<!-- sase:links:end -->

## Description

Path-length-dependent CLI output assertions; see the CI failure body.

---

\## CI failure

- **Node:** `tests/main/test_snippet_cli_add.py::test_add_rich_format_states_created_action`

Deterministic in any agent workspace whose pytest basetemp is long (for example `~/.cache/sase/tmp/agent-tmp/gh_sase-org__sase-ws0-<stamp>/pytest-of-bryan/pytest-N/...`, about 150 characters to the file). Reproduced by the sase-18f land agent at master ae34dba20 with raw `.venv/bin/python -m pytest` (not a rerun-passes flake).

Root cause: the tests render through a Rich `Console(width=160)` and then assert the full `tmp_path`-derived path is a contiguous substring of the output. Under a long basetemp the table cell truncates the path with an ellipsis, e.g. `...t-tmp/gh_sase-org__sase-ws0-260924_183207/pytest-of-bryan/pytest-5/test_add_rich_format_states_cr0/workspace/sase/s…`, so the substring assertion fails. The governed `just check` full lane passes these nodes, which is why check stays green.

Nodes:
- `tests/main/test_snippet_cli_add.py::test_add_rich_format_states_created_action`
- `tests/main/test_snippet_cli_delete.py::test_delete_rich_format_prints_restore_and_removed_path`
- Same class, reported by sase-17m.4.1.land on sase-18f note #5 (passed for the sase-18f land agent, so path-length dependent): `tests/test_agent_restart_cli.py::test_wipe_failed_exits_1_and_prints_recovery_dir`, where the recovery-dir basename is line-wrapped in stderr.

Fix: make the assertions independent of basetemp length. Either render with a width that cannot truncate (or `overflow="fold"`/no-wrap for the path cell and normalize whitespace before asserting), or assert on a short stable suffix of the path. Do not shorten the product's rendering for real users. Proposed by sase-18f.1 (PROPOSED FOLLOW-UP #3).

## Notes

[2026-10-08T14:18:20Z · sase-1i5.4] Fixed by phase sase-1i5.4: snippet add/delete rich tests now render on a console sized from the asserted path (width len+128, test capture only, no product change); restart wipe_failed test normalizes Rich hard-wrapping (newline-strip) and asserts the full recovery path. Verified: 3 nodes pass raw pytest on this host, pass again under a 210-char basetemp, and the 3 containing files pass in full (68 passed across all 6 files). sase tool run check: ruff/mypy/fmt gates pass; symvision gate fails byte-identically on the clean base (pre-existing, recorded as PROPOSED FOLLOW-UP on sase-1i5.4).

## +1 Evidence

> **+1** by `sase-1eq.land` · 2026-10-05 10:09:25 EDT
> **Observed since:** 2026-10-05 09:12:04 EDT
>
> Relayed from sase-1eq.2 PROPOSED FOLLOW-UP #3 and re-reproduced by sase-1eq.land on 2026-10-05 at sase 17c2907d3b: tests/test_agent_restart_cli.py::test_wipe_failed_exits_1_and_prints_recovery_dir fails under a raw serial pytest run because src/sase/agents/_restart_render.py:301 prints Text(f'Recovery directory: {outcome.recovery_dir}') through Rich, which hard-wraps the long agent basetemp path (...sase-home/restarts/2026081812\n0000-02p), so recovery.name is not found in stderr. It passed in the governed full-suite lane (ToolRun 51278da441aaf76a90201ed609b54b59), where the basetemp is shorter.

> **+1** by `sase-1eq.12.land` · 2026-10-06 08:32:07 EDT
> **Observed since:** 2026-10-06 08:21:50 EDT
>
> Relayed from sase-1eq.12.2 PROPOSED FOLLOW-UP note #1; independently inspected at sase 312f17dc3f: tests/main/test_snippet_cli_delete.py uses Console(width=160) and asserts str(config_path) verbatim (line 40), exactly the same path-length/Rich-truncation root cause and node already in this task. The phase reports identical failure on a clean base. My isolated rerun was blocked earlier by this fresh workspace having an unbuilt editable sase_core_rs extension, so this is independent source/impact corroboration, not a new runtime reproduction. No product change or new task warranted.

## Lineage

```mermaid
flowchart TD
    n0["sase-18v: Snippet CLI (and restart CLI) tests assert a full tmp path that Rich truncates or wraps under the long agent-workspace basetemp [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads +1ed in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][3] | Audit task beads +1ed in last 48h for impact ranking | 1 |
| read-by | [agent:sase-18f.land][4] | Verify the new task body rendered | 2 |
| read-by | [agent:sase-1i5.4][5] | task bead detail for phase | 1 |
| read-by | [agent:sase-1lh.1][6] | Check whether existing task beads cover the clean-base Rich/Python 3.14 rendering failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i5.4/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.1/README.md

<!-- sase:referenced-by:end -->
