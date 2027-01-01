# Bead: sase-2an — sase tool run calls a new failure KNOWN when the same test failed before for another reason

[Bead Pages](../README.md) / sase-2an

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.land/README.md) · **Size:** medium
**Created:** 2027-01-01 07:17:38 EST

## Description

Proposed by phase `sase-29t.1.3` (note 1); the `sase-29t.1` land agent confirmed the cause.

The pytest extractor builds a failure's signature from the test's node ID alone. A test that can fail for two different reasons gets one signature, so a new failure is labeled KNOWN because of an old, unrelated one.

**Example:** `tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget` fails when the import takes too much CPU time on a busy machine (a known flake, `sase-1ai`) and when the import loads too many source bytes (a real regression, as in `sase-29j`). Passing both messages to `tool_run_triage_extract` returns the same signature, `cf7327a4f05b487d…`. During `sase-29t.1.3` a byte-cap failure got the verdict `no_new_failures`.

**Possible directions:** add a normalized form of the assertion message to the signature, or keep the signature and use a changed message to lower KNOWN to UNKNOWN. The first splits history for tests whose messages vary, so the second may be safer. Changing what the signature covers needs a new extractor version.

`sase-24l` has the same symptom but a different cause: there, the cited runs never had the failure.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/tool_run/triage/extract.rs: extract_pytest and triage_signature`

Call tool_run_triage_extract twice with a pytest summary line for the same node ID and two different assertion messages. Both items have the same signature.

A regression can end a check with no_new_failures, and the agent that caused it moves on.

## Lineage

```mermaid
flowchart TD
    n0["sase-2an: sase tool run calls a new failure KNOWN when the same test failed before for another reason [open]"]
```
