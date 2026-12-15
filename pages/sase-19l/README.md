# Bead: sase-19l — test\_file\_backed\_home\_path\_hint\_uses\_filesystem\_resolution fails under the loaded diff-scoped lane, passes in isolation

[Bead Pages](../README.md) / sase-19l

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.1p.f0` · **Size:** large
**Created:** 2026-09-25 13:24:35 EDT · **Closed:** 2026-11-27 10:09:35 EST

## Description

Observed 2026-09-25 at master ea25ee2bf plus an unrelated TUI diff in the sase_16 workspace. It failed once in a full diff-scoped 'just test-scoped' run (47440 passed, 6 failed, 33 min wall) and then passed when run alone with '-p no:xdist -p no:randomly'. Fail rate: 1 failure in 1 scoped-lane run; 0 failures in isolation. The failure depends on host load rather than the code under test, so this reproduces only in the parallel lane, not serially.

---

\## Flake report

- **Test:** `tests/pager/test_rendered_link_contract.py::test_file_backed_home_path_hint_uses_filesystem_resolution`
- **Repro:** `just test-scoped (fails under load); pytest -p no:xdist -p no:randomly tests/pager/test_rendered_link_contract.py::test_file_backed_home_path_hint_uses_filesystem_resolution (passes)`

Observed 2026-09-25 at master ea25ee2bf plus an unrelated TUI diff in the sase_16 workspace. It failed once in a full diff-scoped 'just test-scoped' run (47440 passed, 6 failed, 33 min wall) and then passed when run alone with '-p no:xdist -p no:randomly'. Fail rate: 1 failure in 1 scoped-lane run; 0 failures in isolation. The failure depends on host load rather than the code under test, so this reproduces only in the parallel lane, not serially.

## Notes

[2026-09-25T17:25:27Z · 1p.f0] CORRECTION: 'depends on host load rather than the code under test' is an inference from the pass-in-isolation result, not a measurement. The scoped run's failure output was not retained, so the failing assertion is unknown. It passed on a clean tree and on the modified tree when run alone.

[2026-11-27T15:09:35Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: 4a7ce0f330 (2026-11-07, sase-1rq.2.1.4.1.3) replaced this node's fixed settle() pauses after link follow/back with wait_for(..., LOAD_TOLERANT_TIMEOUT) (tests/pager/test_rendered_link_contract.py:214-235). That was the only load-sensitive step. 0 failures of the node in the 30-day full-lane records.

## +1 Evidence

> **+1** by `0zh--2` · 2026-10-10 14:51:20 EDT
> **Observed since:** 2026-10-10 14:09:27 EDT
>
> Independent reproduction in workspace ToolRun 294fcdfa27bec2addbba9af57e9ea765: test_file_backed_home_path_hint_uses_filesystem_resolution failed in the parallel full-check lane, then passed with the exact isolated pytest invocation; consistent with the existing parallel-lane flake.

## Lineage

```mermaid
flowchart TD
    n0["sase-19l: test_file_backed_home_path_hint_uses_filesystem_resolution fails under the loaded diff-scoped lane, passes in isolation [closed]"]
```
