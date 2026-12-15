# Bead: sase-1po — sase-core flake: permission\_denied\_cwd\_fails\_before\_dispatch\_when\_supported parses empty JSON under parallel load

[Bead Pages](../README.md) / sase-1po

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pn.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pn.land.md) · **Size:** large
**Created:** 2026-10-29 16:18:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15h][1] | Adjacent shared fixture or index surface; the same root cause is not established. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15h/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1pn.2 note #3. The phase reports one failure in the parallel sase-core just check: permission_denied_cwd_fails_before_dispatch_when_supported panicked parsing JSON at EOF, then passed alone on unchanged clean HEAD. Population failure rate is unknown. The epic core diff 1762b33a changes only agent_launch, not sudo_runner. This node calls ledger(&stdout) after Fixture::run; missing output is known, its cause is not. Existing sase-15h covers proven ETXTBSY on the shared fixture, and sase-15e covers empty worker.pid; neither proves this stdout JSON failure is a duplicate. Investigate and retain the runner result/stdout/stderr before choosing the fix; do not weaken permission-denial assertions. Size large because the cause is unknown.

---

\## Flake report

- **Test:** `crates/sase_gateway/src/sudo_runner/tests/dispatch.rs::permission_denied_cwd_fails_before_dispatch_when_supported`
- **Repro:** `sase tool run check in the opened sase-core checkout; serial control: just test -p sase_gateway permission_denied_cwd_fails_before_dispatch_when_supported`

Proposed by sase-1pn.2 note #3. The phase reports one failure in the parallel sase-core just check: permission_denied_cwd_fails_before_dispatch_when_supported panicked parsing JSON at EOF, then passed alone on unchanged clean HEAD. Population failure rate is unknown. The epic core diff 1762b33a changes only agent_launch, not sudo_runner. This node calls ledger(&stdout) after Fixture::run; missing output is known, its cause is not. Existing sase-15h covers proven ETXTBSY on the shared fixture, and sase-15e covers empty worker.pid; neither proves this stdout JSON failure is a duplicate. Investigate and retain the runner result/stdout/stderr before choosing the fix; do not weaken permission-denial assertions. Size large because the cause is unknown.

## Lineage

```mermaid
flowchart TD
    n0["sase-1po: sase-core flake: permission_denied_cwd_fails_before_dispatch_when_supported parses empty JSON under parallel load [ready]"]
```
