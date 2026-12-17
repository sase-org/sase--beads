# Bead: sase-1zx — Reject incompatible explicit effort before consuming a model pool slot or writing a launch reservation

[Bead Pages](../README.md) / sase-1zx

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zt.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zt.land/README.md) · **Size:** large
**Created:** 2026-12-17 12:29:33 EST

## Description

Reproduced independently on SASE 176c51a874 in an isolated home without invoking any model. Launch selection consumes from the pool before resolve_effective_effort identifies a directive as explicit. The bootstrap path can then persist a reservation before the agy adapter rejects the level. The old @xsmall already included a fixed-effort agy member. Design one shared pre-consumption check covering direct selections, default launch settings, overrides and bootstrap reservations. Reject incompatible explicit overlays with actionable guidance to remove the effort or select a compatible concrete target. Keep configured, temporary and alias defaults best-effort. Require preview parity, unchanged cursor and no reservation on refusal, and single consumption on compatible concrete overrides and normal launches. Cover both spellings, soft disables and priority, and avoid a race between a preview and the real selection. Put shared policy in sase-core with binding tests and advance the host revision pin if needed. This needs planning across the Rust and Python launch paths. Separate from adding agy CLI support (sase-1st) or hiding unsupported metadata (sase-1wa).

---

\## Bug

- **Location:** `src/sase/llm_provider/launch_selection.py resolve_launch_selection, effort_resolution.py, _agy_invocation.py, src/sase/axe/run_agent_directives_flow.py and sase-core effort.rs`

With isolated HOME and SASE_HOME and all providers stubbed available, advance @xlarge past Opus to Neon. Parse %m:@xlarge %e:high or %m:@xlarge@medium with extract_prompt_directives. Call resolve_launch_selection with consume=True. The next peek returns Opus and the selection can be reserved and redeemed. AgyProvider.invocation_option_args with its LLMInvocationOptions then raises LLMInvocationError for high or medium. Without the explicit overlay, configured xhigh is skipped and argv is empty.

A valid-looking mixed alias launch can fail depending on rotation and consume a slot despite never invoking the model.

## References

- file:explicit:66526aa0cd933698e0187e67

## Lineage

```mermaid
flowchart TD
    n0["sase-1zx: Reject incompatible explicit effort before consuming a model pool slot or writing a launch reservation [open]"]
```
