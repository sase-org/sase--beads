# Bead: sase-1ky — Archive Today-banner expand intermittently fails to repaint its agent row

[Bead Pages](../README.md) / sase-1ky

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1kx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.land.md) · **Size:** large
**Created:** 2026-10-14 09:22:26 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1kx.1][1] | Archive expand flake proposed by the release gate phase after timeboxed stress failed to reproduce it |
| related | [bead:sase-1mj][2] | Same archive-column file and inbox/archive switching surface; sase-1ky is the Today-banner expand/repaint node, this bead is pulse/Enter failing to return active_view to inbox |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kx/sase-1kx.1.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1mj/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1kx.1 note #1. Full CI 38530013190, Python 3.13, timed out after l reopened the Today banner waiting for u.m@t00. The phase reports 20/20 serial passes and three green pytest -n 8 runs of the file. No duplicate found in task search or last-week sweep; no active epic establishes a causal owner. Investigate request coalescing between _request_if_needed, runtime.requested, and stale assembled snapshots after expand. Do not raise timeouts or loosen assertions. Read the new timeout diagnostics in tests/ace/tui/test_agent_archive_column_app.py.

---

\## Flake report

- **Test:** `tests/ace/tui/test_agent_archive_column_app.py::test_archive_replaces_the_inbox_column_and_keys_navigate_it`
- **Repro:** `Full CI Python 3.13; stress tests/ace/tui/test_agent_archive_column_app.py under -n 8`

Phase sase-1kx.1 observed a CI failure in run 38530013190, then 20/20 serial passes and 3 green parallel file runs without an archive behavior fix. Failure rate in CI is unquantified; no serial reproduction. Hypothesis: dropped/coalesced post-expand window request.

## +1 Evidence

> **+1** by `toobig-am.archive_controller_build.0` · 2026-11-23 10:41:46 EST
> **Observed since:** 2026-11-23 10:09:42 EST
>
> Independent reproduction on the unchanged tree during sase tool run check c60b849d1fcbd034a66eaab8efeab6b6: tests/ace/tui/test_agent_archive_column_app.py::test_archive_replaces_the_inbox_column_and_keys_navigate_it failed at line 160 because app.focused was None instead of the ArchiveList after rows loaded. The exact node then passed serially in ToolRun 51af4c68f918d8fa224c086d9366482b (16.6s). Observed 1/1 scoped-check failure and 0/1 isolated serial failures; this adds a focus-loss symptom to the existing request/repaint flake, without proving its cause.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ky: Archive Today-banner expand intermittently fails to repaint its agent row [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1mk.4][1] | Need adjacent Today-banner flake to check shared cause with sase-1mj | 1 |
| read-by | [agent:sase-1nn.8.4.3.2][2] | Need the owners for the recurring archive failures seen in current Full CI inventory | 2 |
| read-by | [agent:sase-1tz.2.1.5--2][3] | Need existing ownership for the intermittent ACE archive TUI test failure | 1 |
| read-by | [agent:sase-1vb.4][4] | check archive repaint flake ownership for sase-1vb.4 | 1 |
| read-by | [agent:toobig-am.archive_controller_build.0][5] | Need full failure details to decide whether the Archive focus flake is a semantic duplicate | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nn.8.4.3.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.5.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.4/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-am.archive_controller_build.0/README.md

<!-- sase:referenced-by:end -->
