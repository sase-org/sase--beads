# Bead: sase-1zk.9 — Restore the MONITOR TURN heading in the Full CI visual test

[Bead Pages](../README.md) / [sase-1zk](README.md) / sase-1zk.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6y.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6y.plan.md) · **Assignee:** `sase-1zk.9` · **Size:** large
**Created:** 2026-12-16 10:37:05 EST · **Closed:** 2026-12-16 21:20:51 EST
**Plan:** [202612/master\_gate\_green\_codex\_cliff\_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)

## Description

visual-monitor-turn: sase-1yf — bisect to the first bad commit, fix a real regression in code or recapture the golden only when the change was intended.

## Notes

[2026-12-17T02:20:31Z · sase-1zk.9--1] Verification evidence for commit 3899e5b3f1d4b56d6982e8e9f4e451934030d34a: bisect found first bad commit c14bbd51a8 (parent 42a36f5e81 passes). The assigned visual test passed before and after the test-only change; the two widget suites passed 40 tests. Ran node=tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel_monitor.py::test_agent_session_conversation_monitor_phase_png_snapshot; just fix-tui-screenshots --check -- "$node" && TZ=UTC just fix-tui-screenshots --check -- "$node" && sase tool run check. Targeted screenshot run 9bec127faf9d4258b250b36f16221834: 1 passed, complete/exit 0, created=0 updated=0 unchanged=1 stale=0. Run 6fea0181ebfa43c49e82eca166ff996e: same counts and result. In both inventories the expanded target node was collected and executed with no failed or skipped nodes, errors, or lost workers; report partial/partial_reason null, skipped=[], unstable=[]. The golden tests/ace/tui/visual/snapshots/png/agents_session_conversation_monitor_120x40.png was byte-equal in both runs (baseline and candidate SHA-256 5192e501dfcc948bbd9392fdd29f00c060b7b32a7f363ddc867a53087d750215; 0 changed pixels). No PNG changed in the commit. sase tool run check ToolRun 20c77fa27bf894ba7b0929fde9a1bf80 succeeded, exit 0; the outer monitored command e084cd996f486252fad4a0b6ffc6cf8f also succeeded, exit 0.

[2026-12-17T02:20:51Z · sase-1zk.9--1] Verified commit 3899e5b3f1d4b56d6982e8e9f4e451934030d34a: both targeted screenshot checks passed (1 test each), the existing golden was byte-identical with zero changed pixels, and sase tool run check 20c77fa27bf894ba7b0929fde9a1bf80 passed with exit 0. epic-symbols reported no entries. Closing this phase only; epic lander owns task closure and Full CI confirmation.

## Dependencies

- **Depends on:** [sase-1zk.8](sase-1zk.8.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zk.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.9.md) | [sase-1zk.9](sase-1zk.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3899e5b`](https://github.com/sase-org/sase/commit/3899e5b3f1d4b56d6982e8e9f4e451934030d34a) | test(tui): reveal monitor turn heading in visual snapshot | [sase-1zk.9](sase-1zk.9.md) | 2026-12-16 20:49:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zk.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.land.md

<!-- sase:referenced-by:end -->
