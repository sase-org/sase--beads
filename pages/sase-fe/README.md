# Bead: sase-fe — Isolate xprompt usage tests from ambient swarm configuration

[Bead Pages](../README.md) / sase-fe

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.y.cdx](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.y.cdx/README.md) · **Size:** small
**Created:** 2026-08-05 18:16:24 EDT · **Closed:** 2026-08-06 15:13:28 EDT

## Description

Controlled full-suite benchmarking on 2026-08-05 found two deterministic baseline failures: tests/test_run_agent_runner_setup.py::test_preprocess_prompt_xprompts_captures_launch_boundary_usage and ::test_deferred_launch_xprompts_preserve_original_usage_metadata. Both also fail in a focused serial rerun because the live research_swarm xprompt is prepended to xprompts.json even though the tests patch their expected part/workflow catalogs; expected [plan] becomes [research_swarm, plan], and expected [gh, fork, beau, plan] gains research_swarm. No existing task or active epic covers this ambient swarm-catalog leak. Scope: isolate these tests from every ambient xprompt kind or inject a complete catalog dependency so assertions are independent of user configuration, while preserving coverage that pre-expansion usage metadata is captured.

## Notes

[2026-08-06T19:13:28Z · uc] Backlog triage 2026-08-06 (master 25285417d): re-ran both named tests in a focused serial run in workspace sase_13 with the live user configuration in place — '.venv/bin/python -m pytest -p no:randomly tests/test_run_agent_runner_setup.py::test_preprocess_prompt_xprompts_captures_launch_boundary_usage tests/test_run_agent_runner_setup.py::test_deferred_launch_xprompts_preserve_original_usage_metadata' → 2 passed in 2.33s. The bead's signature was a deterministic failure in exactly this configuration (expected [plan] becoming [research_swarm, plan]), so a clean serial pass is a direct refutation, not a flake-masked one. Either the research_swarm xprompt is no longer in the ambient catalog or the tests were since isolated. Closing as done rather than canceled because the reported failure no longer exists; +1 with a fresh failing run if ambient xprompt config leaks into these assertions again.

## References

- file:explicit:93f0fff0d91c393a140e217d

## Lineage

```mermaid
flowchart TD
    n0["sase-fe: Isolate xprompt usage tests from ambient swarm configuration [closed]"]
```
