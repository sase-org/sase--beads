# Bead: sase-o1 — test\_repeat\_select\_caches\_content\_read counts process-wide builtins.open, so anything else opening a file in the worker fails it

[Bead Pages](../README.md) / sase-o1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-nb.11.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-nb.11.land.md) · **Size:** small
**Created:** 2026-08-16 22:11:29 EDT · **Closed:** 2026-08-24 13:27:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired umbrella for full-parallel-lane-only test flakes; its close reason forbids +1 and directs narrow node-specific beads, which is why this was filed as its own task. |
| related | [bead:sase-j7][2] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. Same class, but that epic's five phases are all closed and it is waiting on its land agent, and this node's defect is in the test's... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

tests/ace/tui/widgets/test_prompt_artifact_file_cache.py::test_repeat_select_caches_content_read failed once under the full parallel lane and passes on a focused rerun.

EVIDENCE: durable selection store ~/.sase/test-selection/gh_sase-org__sase/20260817T011832Z-4819a03141f7-3122359-full-run.json records it in 'failures' at 2026-08-17T01:37:53Z, HEAD 4819a03141f7, workspace sase_22, changed_files ['tests/test_bead/test_flag_gate_response.py'] -- a diff that cannot touch prompt-artifact caching. Reported as a PROPOSED FOLLOW-UP by phase bead sase-nb.11.4 during epic sase-nb.11. Isolated rerun on HEAD 6000a54a1: .venv/bin/python -m pytest -q tests/ace/tui/widgets/test_prompt_artifact_file_cache.py -> 3 passed. This is the only failure record for the node in the whole store, so it is below the flake gate's reproducible bar and is NOT in tests/reproducible_flake_baseline.txt.

ROOT CAUSE (from the test source, tests/ace/tui/widgets/test_prompt_artifact_file_cache.py:97-124): the test wraps 'patch("builtins.open", side_effect=counting_open)' around three get_prompt_content() calls and then asserts 'open_count == baseline' exactly. builtins.open is process-wide, so any other code executing in that xdist worker during the patched window -- a background thread (config-cache refresh, monitor reconciliation), an atexit/GC finalizer, or lazy module state -- increments open_count and fails the assertion even though the artifact cache behaved correctly. The cache under test is also process-global (sase.agent.artifact_files_cache.get_global_cache()), which the test clears at entry but which nothing prevents another actor from touching.

SCOPE: stop asserting on a process-wide builtins.open count. Count reads through a seam owned by the module under test instead -- the same shape commit d9b2984a7 ('fix(tui): isolate config center state replacement') used to replace a process-wide os.replace patch with a module-local file-replacement hook -- or assert on the cache's own read counters. Keep the behavioural assertion (repeat get_prompt_content() calls must not re-read the prompt body from disk) intact.

## Notes

[2026-08-17T02:11:51Z · sase-nb.11.land] RELATED: sase-ct — retired umbrella for full-parallel-lane-only test flakes; its close reason forbids +1 and directs narrow node-specific beads, which is why this was filed as its own task.

[2026-08-17T02:12:05Z · sase-nb.11.land] RELATED: sase-j7 — in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. Same class, but that epic's five phases are all closed and it is waiting on its land agent, and this node's defect is in the test's own process-wide builtins.open patch rather than state another test leaked, so it is filed here instead of routed there.

[2026-08-17T02:12:19Z · sase-nb.11.land] RELATED: d9b2984a7 / sase-ns.6.2 — 'fix(tui): isolate config center state replacement' solved the same shape (a test patching a process-wide primitive, os.replace) by adding a module-local hook the test patches instead. That is the model fix for this node.

[2026-08-25T22:02:03Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

[2026-08-25T22:02:04Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j7

## Lineage

```mermaid
flowchart TD
    n0["sase-o1: test_repeat_select_caches_content_read counts process-wide builtins.open, so anything else opening a file in the worker fails it [closed]"]
```
