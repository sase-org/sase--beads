# Bead: sase-1ga — bob-cli clippy denies unconditional \|\| true in pomodoro\_name.rs

[Bead Pages](../README.md) / sase-1ga

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1g6.land` · **Size:** small
**Created:** 2026-10-04 20:59:29 EDT · **Closed:** 2026-10-26 13:55:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1g6][1] | Proposed by sase-1g6.2 during listen-card landing; pre-existing clippy deny, not listen-card work |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g6/README.md

<!-- sase:links:end -->

## Description

bob-cli `cargo clippy --all-targets --all-features` (and therefore `just all`) fails on origin/master `f7c268dc6497ca0e739f908d41e144299507bc05` at tests/cli/capture/pomodoro_name.rs:808.

The assertion is:

\```rust
assert!(
    stdout(&output).contains("declares dependencies")
        || format!("{json}").contains("dependsOn")
        || json["warnings"].is_null()
        || true
);
\```

`|| true` makes the condition unconditional. Blame is 7d1c8dd3 (2026-09-28), which is an ancestor of current origin/master, so this predates the listen-card epic sase-1g6. The same line is what stopped `just all` for phases sase-1g6.2, sase-1g6.3, and sase-1g6.4. It is not intermittent: the source itself is the lint failure.

Fix the assertion so it checks the real schedule/dependency outcome, and drop the tautology, without changing listen-card behavior.

---

\## CI failure

- **Node:** `tests/cli/capture/pomodoro_name.rs:808`

The failure is the source line `|| true` in tests/cli/capture/pomodoro_name.rs:808. Clippy denies that unconditional boolean on every run. It is present on origin/master f7c268dc6497ca0e739f908d41e144299507bc05 and on ancestor 7d1c8dd3 from 2026-09-28. A rerun cannot pass while that line remains.

## Notes

[2026-10-26T17:55:03Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. bob-cli cc9bd5f5 (2026-10-07, 'replace the pomodoro-link dependsOn tautology with the real warnings invariant') removed the '|| true'; tests/cli/capture/pomodoro_name.rs in the bob-cli checkout (92706cb4) has no '|| true'.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ga: bob-cli clippy denies unconditional || true in pomodoro_name.rs [closed]"]
```
