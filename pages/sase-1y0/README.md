# Bead: sase-1y0 — %hold(pending) fails the whole launch when no agent is waiting or queued

[Bead Pages](../README.md) / sase-1y0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1mj.f0--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1mj.f0.md) · **Size:** medium
**Created:** 2026-12-14 08:31:54 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1xy][1] | Both are typed-admission launches that use %hold |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xy/README.md

<!-- sase:links:end -->

## Description

`%hold(pending)` is a documented example ("freeze WAITING/QUEUED agents in scope"), but a launch that uses it fails outright whenever nothing is WAITING or QUEUED in scope.

Root cause: `arm_agent_hold` in `src/sase/core/agent_hold_facade.py` turns `pending` into the artifact directories it captured. With nothing to capture, the selectors are empty, and `validate_and_normalize_selectors` in sase-core's `crates/sase_core/src/agent_hold.rs` rejects them with "at least one hold selector is required". `pre_arm_typed_plan_holds` raises that as a launch error, so no agent or proc starts.

Expected: nothing is pending, so there is nothing to hold, and the launch goes ahead. Keep rejecting a hold that was written with no selector. Decide whether `sase agent hold create --pending` should report "nothing to hold" or succeed the same way; the litmus test in the Rust core boundary note says the rule belongs in sase-core.

---

\## Bug

- **Location:** `src/sase/core/agent_hold_facade.py arm_agent_hold; sase-core crates/sase_core/src/agent_hold.rs validate_and_normalize_selectors`

With no WAITING or QUEUED agent in scope, launch `%hold(pending)` plus `%proc("true", cwd=/tmp)`: LaunchRequestError "%hold: at least one hold selector is required". Reproduced with dispatch_direct_typed_launch in an empty SASE_HOME, and by approving a `%hold(pending)` LaunchApproval request.

Any launch using %hold(pending) on an idle project starts nothing, and the error blames a selector the user did write.

## Lineage

```mermaid
flowchart TD
    n0["sase-1y0: %hold(pending) fails the whole launch when no agent is waiting or queued [ready]"]
```
