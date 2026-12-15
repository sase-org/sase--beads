# Bead: sase-1kz — Provide validated CI wait commands that fail when polling never produces a parsed state

[Bead Pages](../README.md) / sase-1kz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1kx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.land.md) · **Size:** large
**Created:** 2026-10-14 09:23:00 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-kp][1] | Validated polling is an adjacent opt-in capability for monitors, not evidence of a regression in the monitor lifecycle epic |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kp/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1kl.4 note #7; monitor fze4qmnv7vpr printed jq parse errors for 4h32m and exited 0. tools/release_watch addresses sase release waiting only. Design a small validated CI-run wait helper or an opt-in polling contract with a bounded consecutive-read failure policy, inline preflight, observable state, and tests for malformed queries, authentication failure, timeout, and valid state changes. Do not infer failure from arbitrary monitor prose or change every shell command exit code. No semantic duplicate in task search or last-week sweep; general monitor epic sase-kp does not establish a regression cause.

---

\## Feature proposal

Provide a reusable CI wait entry point or explicit validated-poll contract that cannot report success without parsing a workflow state. Retain command evidence and fail promptly after repeated malformed reads.

Epic sase-1kx builds a release-specific stdlib watcher. General monitor semantics and reusable arbitrary CI waits need their own design; this incident predates the epic.

## Lineage

```mermaid
flowchart TD
    n0["sase-1kz: Provide validated CI wait commands that fail when polling never produces a parsed state [ready]"]
```
