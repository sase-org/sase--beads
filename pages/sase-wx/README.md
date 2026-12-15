# Bead: sase-wx — Review enrich\_agent\_from\_meta marker-path audit context

[Bead Pages](../README.md) / sase-wx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.kellys_mbp.z--1` · **Size:** small
**Created:** 2026-09-05 11:02:45 EDT · **Closed:** 2026-09-06 15:02:39 EDT

## Description

just check fails deterministically in the scoped/full pytest lane because tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed reports one unreviewed live marker-path context: src/sase/ace/tui/models/_loaders/_meta_enrichment_filesystem.py:enrich_agent_from_meta. The current Grok retry diff only touches src/sase/llm_provider/grok.py and tests/llm_provider/test_grok_provider_core.py, so this verification failure is unrelated to the implemented retry fix.

---

\## CI failure

- **Node:** `tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed`

The assertion compares a statically scanned set of live marker-path-passing call sites against a hardcoded review allowlist. It failed in just check after 38,790 passes and reproduced immediately in an isolated single-node rerun with the same extra key: src/sase/ace/tui/models/_loaders/_meta_enrichment_filesystem.py:enrich_agent_from_meta. There is no timing, network, or concurrency input in this check.

## Lineage

```mermaid
flowchart TD
    n0["sase-wx: Review enrich_agent_from_meta marker-path audit context [closed]"]
```
