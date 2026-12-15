# Bead: sase-1hl — ~2.2k leaked ..gate-shell-/..monitor-start-/..gate-turn- lock files accumulate in ace-run/

[Bead Pages](../README.md) / sase-1hl

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1hf.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md) · **Size:** large
**Created:** 2026-10-07 21:38:50 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hf][1] | Proposed by the sase-1hf wait-lane repair epic (sase-1hf.5 PROPOSED FOLLOW-UP note #1); see its plan and telemetry keys |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hf/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `~/.sase/projects/<project>/artifacts/ace-run/..{gate-shell,monitor-start,gate-turn}-* lock writers`

Hidden lock files accumulate directly under each project's `artifacts/ace-run/` and are never removed. Counted on athena on 2026-10-07:

    ls -a ~/.sase/projects/gh_sase-org__sase/artifacts/ace-run | grep -E '^\.\.' | sed -E 's/^\.\.([a-z-]+)-.*/\1/' | sort | uniq -c
       642 gate-shell
       173 gate-turn
      1359 monitor-start

That is 2,174 in the sase project, 187 in bob-cli, and a few elsewhere. Find the writers of the `..gate-shell-*`, `..monitor-start-*`, and `..gate-turn-*` lock files (gate shell, monitor start, and gate turn lock/claim code). Make them unlink the lock after release, or move the locks out of `ace-run/` into a state dir with retention.

Proposed by phase bead sase-1hf.5 (lane-split) in PROPOSED FOLLOW-UP note #1, item 3. Filed by the sase-1hf land agent.


Every `ace-run/` listing (`iter_agent_artifact_dirs`, the `wait_checks` walk, TUI loaders, retention) pays for thousands of extra entries. Before sase-1hf these files were the only thing moving the waits-lane fs trigger token, which hid the blind-trigger bug (sase-1hb). Unbounded growth also costs inodes on a long-lived host.

## Lineage

```mermaid
flowchart TD
    n0["sase-1hl: ~2.2k leaked ..gate-shell-/..monitor-start-/..gate-turn- lock files accumulate in ace-run/ [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 1 |
| read-by | [agent:research.6j.grk][2] | Need CI-blocking and correctness bug evidence for ranking | 1 |
| read-by | [agent:sase-1hf.land][3] | Verify which related links were recorded after a timed-out link batch | 1 |
| read-by | [agent:sase-1qt.land--4][4] | Refresh epic 6 ranking against current open tasks | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->
