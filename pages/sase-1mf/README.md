# Bead: sase-1mf — Home-mode running marker updates the artifact index five times instead of four

[Bead Pages](../README.md) / sase-1mf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.114--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.114.md) · **Size:** medium
**Created:** 2026-10-17 15:53:56 EDT · **Closed:** 2026-10-26 13:56:28 EDT

## Description

Full ToolRun d02484c8a231414af73aa4fd8fe21a9a failed after 56,385 passed and 17 skipped with this node as the only failure; isolated ToolRun 43e115ad45e4760cce9025f6b0342921 reproduced it. The assertion in tests/test_axe_run_agent_runner_started_at.py expects setup_index_update.call_count == 4, but observes 5 during successful home-mode marker cleanup. Determine whether the extra setup update is intended or a runner setup regression, then correct the implementation or expectation.

---

\## CI failure

- **Node:** `tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index`

The node failed in the full just check lane and failed again in an isolated just test run on the same source tree, with the same call count mismatch of five versus four. The implementation diff changes only SIGTERM handling and process termination, not the successful home-mode marker setup call path.

## Notes

[2026-10-17T21:02:49Z · sase-1lh.7.5.4.3.3.land] Landing triage of proposing bead sase-1lh.7.5.4.3.3.1 note #1: ToolRun 8775b093bf0c40e4efc3dc60e050f7f2 reports the same home-mode setup_index_update count 5 vs 4. Exact existing owner; no duplicate task. This local-only node is outside the release repair unless it becomes a CI gate.

[2026-10-26T17:56:28Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. test_home_mode_running_marker_cleanup_updates_artifact_index passes on HEAD, and so does all of tests/test_axe_run_agent_runner_started_at.py (12 passed). The test file is unchanged since the report; the fixing SHA was not pinned down (plausibly the 2026-10-23 conftest ambient-env scrub, sase-1np). Master Gate green at HEAD.

## +1 Evidence

> **+1** by `toobig-86.rescue.0` · 2026-10-17 17:08:59 EDT
> **Observed since:** 2026-10-17 16:37:33 EDT
>
> Independent rescue-refactor verification reproduced the exact node in both check ToolRuns 8e9cc3933691a10bfbce4fe4750d917d and 5dda94530f24f5a713bd26cbf105a250, and in targeted ToolRun 2a444876749d618a17d88ee82315d147. It continues to observe setup_index_update.call_count == 5 instead of 4 on unchanged runner code; no rescue files are involved.

## References

- file:explicit:146f1bdda8ba0ec1e79e0f19

## Lineage

```mermaid
flowchart TD
    n0["sase-1mf: Home-mode running marker updates the artifact index five times instead of four [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:114--code][1] | Verify the confirmed CI failure record before finalizing check results | 1 |
| read-by | [agent:11m--1][2] | Need candidate reports for marker-audit duplicate check | 1 |
| read-by | [agent:sase-1ou.1][3] | find fix commit for fixed-at | 1 |
| read-by | [agent:toobig-86.rescue.0][4] | Need to confirm the existing home-mode artifact-index failure scope before adding independent evidence | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.114.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.11m.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-86.rescue.0/README.md

<!-- sase:referenced-by:end -->
