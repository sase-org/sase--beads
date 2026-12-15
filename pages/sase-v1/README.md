# Bead: sase-v1 — Fix ACE TUI freezes and prompt-input lag

[Bead Pages](../README.md) / sase-v1

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0fe](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0fe.md) · **Assignee:** `sase-v1.land`
**Created:** 2026-08-28 08:55:44 EDT · **Closed:** 2026-08-28 09:04:15 EDT
**Plan:** [202608/tui\_freeze\_regression.md](https://github.com/sase-org/sase--plans/blob/main/202608/tui_freeze_regression.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/tui_freeze_regression.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/tui_freeze_regression.md

<!-- sase:links:end -->

## Description

The ACE TUI stays responsive while typing in the prompt input and while navigating the Agents tab: the main thread stops burning CPU on redundant render and measurement passes, the one-second countdown tick stops doing unbounded synchronous work on the Textual pump, keystroke paths stop doing per-project disk I/O, and background workers stop starving the event loop. Key-to-paint p95 on the Agents tab returns under the 16 ms budget and the stall watchdog stops recording multi-second hitches during ordinary use.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-v1.1](sase-v1.1.md) | Stop the prompt panel double-render and cache its section anchors | ✓ closed | medium | 2026-08-28 | 0 | 0 |
| [sase-v1.2](sase-v1.2.md) | Gate the countdown tick on prompt typing, not just j/k | ✓ closed | small | 2026-08-28 | 0 | 0 |
| [sase-v1.3](sase-v1.3.md) | Stop per-tick config-token thread churn and per-key token lookups | ✓ closed | small | 2026-08-28 | 0 | 0 |
| [sase-v1.4](sase-v1.4.md) | Take per-project disk I/O off the prompt completion keystroke path | ✓ closed | medium | 2026-08-28 | 0 | 0 |
| [sase-v1.5](sase-v1.5.md) | Index artifact link targets instead of scanning them per ref | ✓ closed | small | 2026-08-28 | 0 | 0 |
| [sase-v1.6](sase-v1.6.md) | Regression guards for the repaired hot paths | ✓ closed | medium | 2026-08-28 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-v1: Fix ACE TUI freezes and prompt-input lag [closed]"]
    n1["sase-v1.1: Stop the prompt panel double-render and cache its section anchors [closed]"]
    n2["sase-v1.2: Gate the countdown tick on prompt typing, not just j/k [closed]"]
    n3["sase-v1.3: Stop per-tick config-token thread churn and per-key token lookups [closed]"]
    n4["sase-v1.4: Take per-project disk I/O off the prompt completion keystroke path [closed]"]
    n5["sase-v1.5: Index artifact link targets instead of scanning them per ref [closed]"]
    n6["sase-v1.6: Regression guards for the repaired hot paths [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n6
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
```
