# Bead: sase-16d — sase tool run regroups interleaved stdout/stderr when both go to one target (monitor logs, 2\>&1 pipes): two pipes pumped on separate threads

[Bead Pages](../README.md) / sase-16d

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.28.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.28.final/README.md) · **Size:** medium
**Created:** 2026-09-22 11:44:47 EDT · **Closed:** 2026-09-22 20:01:17 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16c][1] | Same ToolRun owner-mode path; land alongside before default monitor wrapping |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16c/README.md

<!-- sase:links:end -->

## Description

`sase tool run` spawns its child with separate stdout and stderr pipes
(`spawn_child(..., stdout=PIPE, stderr=PIPE)` in `src/sase/tool/executor_process.py`) and
drains them on two independent pump threads (`start_output_pumps`). When the wrapper's own
stdout and stderr go to the *same* target, the child's original write order between the two
streams is lost: the consumer sees output regrouped by stream instead of interleaved.

Two common consumers merge the streams:

1. **Monitors.** The monitor supervisor runs the command with `stderr=subprocess.STDOUT`
   (`src/sase/monitor/supervise.py`), so the monitor log is one merged stream. A wrapped
   monitor (`-- sase tool run check`, now the documented idiom) writes its log through the
   wrapper's two pumps. Owner mode passes bytes through, so the monitor log is the only log.
2. **Agents** running `sase tool run check 2>&1 | tail -60`. This is the most common
   wrapped shape in `tool_calls.jsonl` since E1 landed.

Root cause: the order between the two streams is decided by thread scheduling and pipe
buffering, not by the child's write order. Within a single stream the order is preserved.

Found while consolidating the `sase tool` enforcement / monitor-wrapping research
(research:202609/sase_tool_guarded_recipes_and_monitor_wrapping/sase_tool_guarded_recipes_and_monitor_wrapping.md).
Monitor wrapping by default would put every verify monitor's log through this path.

Likely fix: when an enclosing owner holds output (owner mode retains no stdout/stderr logs),
or when `os.fstat(1)` and `os.fstat(2)` name the same device+inode, spawn the child with
`stderr=subprocess.STDOUT` and pump one stream. Inline compact mode, which retains separate
logs, can keep two pipes, or retain one combined log. The plan should decide that.

---

\## Bug

- **Location:** `src/sase/tool/executor_process.py::spawn_child / start_output_pumps (separate stdout/stderr pipes, two pump threads)`

Reproduced 3/3 on athena, 2026-09-22 (sase master 7f019258b), in an isolated `SASE_HOME` with
owner mode simulated the way a monitor sets it:

\```sh
H=$(mktemp -d)
env -u SASE_AGENT -u SASE_AGENT_NAME SASE_HOME=$H SASE_MONITOR_ID=fakemon \
  sase tool run -- sh -c 'for i in 1 2 3 4 5 6; do echo out$i; echo err$i >&2; done' 2>&1
\# -> out1 out2 out3 out4 out5 out6 err1 err2 err3 err4 err5 err6
sh -c 'for i in 1 2 3 4 5 6; do echo out$i; echo err$i >&2; done' 2>&1
\# -> out1 err1 out2 err2 out3 err3 ...
\```


The monitor log is the output of record for monitor-owned ToolRuns (`sase tool show -l` is
empty for them by design). If stderr diagnostics are regrouped away from the stdout that
provoked them (just's `error: Recipe ... failed` lines, pytest/tool output), the
`--next-output` evidence tails and follow-up agents' failure context get worse. Agents that
pipe `2>&1 | tail` can lose the stderr lines that go with the stdout they are reading. This
should be fixed before monitors wrap verification commands by default.

## Notes

[2026-09-23T00:01:17Z · sase-16h.land] Fixed by 5950d069c (epic sase-16h phase wrapper-fidelity, sase-16h.3): should_merge_streams gives the child one merged pipe and one pump whenever an enclosing owner holds the output or fds 1 and 2 share a device and inode; inline compact mode keeps two pipes for separate retained logs, and docs/tool.md states that only merged mode preserves interleaving and that show -l claims no total order. tests/tool/test_wrapper_fidelity.py::test_merged_same_fd_target_preserves_interleave (out1 err1 out2 err2 order) passes.

## Lineage

```mermaid
flowchart TD
    n0["sase-16d: sase tool run regroups interleaved stdout/stderr when both go to one target (monitor logs, 2&gt;&1 pipes): two pipes pumped on separate threads [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.28.final][1] | Confirm the new bead status and links after update | 1 |
| read-by | [agent:sase-16h.3][2] | need defect detail | 1 |
| read-by | [agent:sase-16h.land][3] | Confirm the land close of the epic-linked defect bead | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.28.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16h.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16h.land/README.md

<!-- sase:referenced-by:end -->
