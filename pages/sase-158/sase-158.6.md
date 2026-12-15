# Bead: sase-158.6 — Finish sase update live progress

[Bead Pages](../README.md) / [sase-158](README.md) / sase-158.6

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-158.land` · **Assignee:** `sase-158.6.land`
**Created:** 2026-09-21 16:18:56 EDT
**Plan:** [202609/sase\_update\_live\_progress\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202609/sase_update_live_progress_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/sase_update_live_progress_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/sase_update_live_progress_fixes.md

<!-- sase:links:end -->

## Description

`sase update` live progress holds up on a real terminal. Result panels print intact after the live region is torn down, and rows render in execution order. The managed uv step streams its output and package rows, interrupts and failures produce one accurate final frame, and streaming subprocesses honor their timeouts. The CLI completion snapshot matches the parser again.

## Notes

[2026-09-22T00:24:54Z · sase-14n.15.land] DISCOVERED ISSUE: tests/ace/tui/test_session_proc_reporter.py::test_session_reporter_uv_runner_streams_through_stderr_adapter fails at master 1567269ca with TypeError: fake_run_uv() got an unexpected keyword argument 'on_output' — the session reporter's uv runner now passes on_output (RunUvFn change in the sase update live-progress work, e.g. 991e36d95/5a89392fe) but the test double was not updated. Reproduces in isolation and in sase tool run check 49a0b5a3f03c73ae254e349f4616a50e. Found by the sase-14n.15 land agent.

[2026-09-22T16:37:27Z · sase-165.6.f0] The DISCOVERED ISSUE test for the session-reporter uv runner is now fixed on master: fake_run_uv accepts and records on_output, with default-None and sink-forwarding assertions (fix_ten_master_check_failures item 10, verified in check f22c65d1f9cb614b29992f26341a7f86).

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-14n.15.land][1] | Check whether DISCOVERED ISSUE note landed | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md

<!-- sase:referenced-by:end -->
