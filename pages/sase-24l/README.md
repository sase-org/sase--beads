# Bead: sase-24l — sase tool run calls a failure KNOWN and cites runs that never had it

[Bead Pages](../README.md) / sase-24l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.land/README.md) · **Size:** large
**Created:** 2026-12-24 13:18:13 EST

## Description

Found by phase sase-249.1.3.1.1 (note 2) and traced further while landing epic sase-249.1.3.1.

`sase tool run` labels a failure KNOWN and cites other runs as witnesses, but those runs never had that failure. An agent that trusts the label skips a failure that its own change caused.

**Seen twice**

- Run `7fddb584939a4abf4ea36268b0fb2544`: `tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed` is KNOWN, and the verdict is `no_new_failures`. The phase had caused that failure; it passes on the clean base f13ceb0560. All 16 runs in `witness_run_ids` were checked: none names the test in its retained stage output. The first one, `0831b507b3bddab462424ad41102830a`, lists five other tests in its triage.
- Run `6dfbfec924ed5e9fbfe7c63151df420e`: `tests/ace/tui/widgets/test_completion_add_key.py::test_cold_project_catalog_shows_no_hints` is KNOWN with the same first witness, which does not name that test either.

The `selection_record_ids` are wrong too. Both items cite the records of base f36370b4f3, and the two full-run records of that base that were opened list only the three disk-footprint tests.

**What is ruled out**

- The two tests do not share a signature with the disk-footprint tests: `tool_run_triage_extract` returns a different one for each.
- The witness loop in `tool_run_triage_classify` does check `contains_triple` for each run.

So the `items` that the classifier gets for its evidence runs are probably wrong. They are put together in sase-core `tool_run/store/triage_stage.rs` and in `src/sase/tool/triage_stage.py`. This has not been proven.

---

\## Bug

- **Location:** `src/sase/tool/triage_stage.py
`

sase tool show 7fddb584939a4abf4ea36268b0fb2544 -j: take witness_run_ids of the marker path item, then search ~/.sase/tools/logs/<witness>/stage_output/ for path_passing_sites_are_reviewed. No witness has it.


A failure the current change caused is reported as known, and the run ends with no_new_failures.

## Lineage

```mermaid
flowchart TD
    n0["sase-24l: sase tool run calls a failure KNOWN and cites runs that never had it [open]"]
```
