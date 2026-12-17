# Bead: sase-1zk — High-impact task bead round: Master Gate green, Codex cliff, and silent-loss fixes

[Bead Pages](../README.md) / sase-1zk

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6y.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6y.plan.md) · **Assignee:** `sase-1zk.land`
**Created:** 2026-12-16 10:37:02 EST
**Plan:** [202612/master\_gate\_green\_codex\_cliff\_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/master_gate_green_codex_cliff_round.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md

<!-- sase:links:end -->

## Description

Master Gate passes on push again, the Codex catalog survives the 2026-12-23 model retirement, the two top check-lane flakes and triage starvation stop burning agent time, human decisions and concurrent writes are no longer silently lost, and Full CI visual-test is green. The epic lander verifies every fix and closes 15 task beads, plus up to 6 already-fixed hygiene beads.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1zk.1](sase-1zk.1.md) | Remove every deterministic Master Gate red | ✓ closed | small | 2026-12-16 | 1 | 1 |
| [sase-1zk.2](sase-1zk.2.md) | Stop the sase\_subdir monkeypatch leaking into typed launches | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [sase-1zk.3](sase-1zk.3.md) | Reconcile the Codex catalog before the 2026-12-23 retirement | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [sase-1zk.4](sase-1zk.4.md) | Triage names the owning bead under load | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [sase-1zk.5](sase-1zk.5.md) | Break the Textual worker pin behind the TUI GC flakes | ✓ closed | large | 2026-12-16 | 1 | 2 |
| [sase-1zk.6](sase-1zk.6.md) | Service-host registry test never kills its xdist worker | ✓ closed | small | 2026-12-16 | 1 | 1 |
| [sase-1zk.7](sase-1zk.7.md) | No silently lost human decisions | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [sase-1zk.8](sase-1zk.8.md) | Unique temp names for the four colliding atomic writers | ✓ closed | large | 2026-12-16 | 1 | 2 |
| [sase-1zk.9](sase-1zk.9.md) | Restore the MONITOR TURN heading in the Full CI visual test | ◐ in_progress | large | 2026-12-16 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1zk: High-impact task bead round: Master Gate green, Codex cliff, and silent-loss fixes [in_progress]"]
    n1["sase-1zk.1: Remove every deterministic Master Gate red [closed]"]
    n2["sase-1zk.2: Stop the sase_subdir monkeypatch leaking into typed launches [closed]"]
    n3["sase-1zk.3: Reconcile the Codex catalog before the 2026-12-23 retirement [closed]"]
    n4["sase-1zk.4: Triage names the owning bead under load [closed]"]
    n5["sase-1zk.5: Break the Textual worker pin behind the TUI GC flakes [closed]"]
    n6["sase-1zk.6: Service-host registry test never kills its xdist worker [closed]"]
    n7["sase-1zk.7: No silently lost human decisions [closed]"]
    n8["sase-1zk.8: Unique temp names for the four colliding atomic writers [closed]"]
    n9["sase-1zk.9: Restore the MONITOR TURN heading in the Full CI visual test [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zk.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.1.md) | [sase-1zk.1](sase-1zk.1.md) | 1 |
| [bbugyi200.athena.sase-1zk.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.2/README.md) | [sase-1zk.2](sase-1zk.2.md) | 1 |
| [bbugyi200.athena.sase-1zk.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.3/README.md) | [sase-1zk.3](sase-1zk.3.md) | 1 |
| [bbugyi200.athena.sase-1zk.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.4.md) | [sase-1zk.4](sase-1zk.4.md) | 1 |
| [bbugyi200.athena.sase-1zk.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.5.md) | [sase-1zk.5](sase-1zk.5.md) | 2 |
| [bbugyi200.athena.sase-1zk.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.6/README.md) | [sase-1zk.6](sase-1zk.6.md) | 1 |
| [bbugyi200.athena.sase-1zk.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.7/README.md) | [sase-1zk.7](sase-1zk.7.md) | 1 |
| [bbugyi200.athena.sase-1zk.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.8.md) | [sase-1zk.8](sase-1zk.8.md) | 2 |
| [bbugyi200.athena.sase-1zk.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.9.md) | [sase-1zk.9](sase-1zk.9.md) | 1 |
| [bbugyi200.athena.sase-1zk.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.land/README.md) | [sase-1zk](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`03884bc`](https://github.com/sase-org/sase/commit/03884bc754568722ea199f3be2d4e379abab5153) | test(ci-reds): fix deterministic Master Gate reds for xdist, argparse, stdin, socket path | [sase-1zk.1](sase-1zk.1.md) | 2026-12-16 11:17:03 EST |
| sase | [`ee07496`](https://github.com/sase-org/sase/commit/ee0749687403c09894b9908b5a3d5943e12130bc) | fix(agent-hijack): isolate hijack recovery admission state per fixture | [sase-1zk.2](sase-1zk.2.md) | 2026-12-16 12:04:58 EST |
| sase | [`a2bf0a6`](https://github.com/sase-org/sase/commit/a2bf0a67d0cacb565904d07dcba59d94ad8715f9) | feat(llm-provider): reconcile Codex model catalog | [sase-1zk.3](sase-1zk.3.md) | 2026-12-16 14:04:50 EST |
| sase | [`68dbe1a`](https://github.com/sase-org/sase/commit/68dbe1a9b2b01d71673097dddd97cc6668f27f4c) | fix(tool): keep owner-candidate triage from starving under load | [sase-1zk.4](sase-1zk.4.md) | 2026-12-16 15:00:56 EST |
| sase | [`e5950cc`](https://github.com/sase-org/sase/commit/e5950cc8bd9a404a09aa1eda6f0a02826e0b5d83) | fix(tui): release prompt-finalizers worker from the pool thread | [sase-1zk.5](sase-1zk.5.md) | 2026-12-16 15:21:01 EST |
| sase | [`772d8ec`](https://github.com/sase-org/sase/commit/772d8ec85240f7dfa24b36c3baf19994232a3e2a) | fix(tui): type prompt-finalizers async worker for Textual stubs | [sase-1zk.5](sase-1zk.5.md) | 2026-12-16 16:49:27 EST |
| sase | [`94c3dad`](https://github.com/sase-org/sase/commit/94c3dad407773cc585fcc033d3d5c851e77d2b49) | test(service): guard host registry SIGTERM | [sase-1zk.6](sase-1zk.6.md) | 2026-12-16 17:11:01 EST |
| sase | [`a398a1f`](https://github.com/sase-org/sase/commit/a398a1fb056d10cf08a9088e45bafafc20680499) | feat(gates): omit timeout waits forever and add escalation retry with inbox fallback | [sase-1zk.7](sase-1zk.7.md) | 2026-12-16 18:05:23 EST |
| sase | [`e70e3e9`](https://github.com/sase-org/sase/commit/e70e3e933547e4eecaf2ec50ba43072dc8e1e37a) | feat(atomic): give each concurrent writer its own temp file | [sase-1zk.8](sase-1zk.8.md) | 2026-12-16 18:50:05 EST |
| sase | [`e56a25d`](https://github.com/sase-org/sase/commit/e56a25d632e16726814d3892d333d2d9708b3b9b) | fix(atomic): finish writer cleanup verification | [sase-1zk.8](sase-1zk.8.md) | 2026-12-16 20:20:39 EST |
| sase | [`3899e5b`](https://github.com/sase-org/sase/commit/3899e5b3f1d4b56d6982e8e9f4e451934030d34a) | test(tui): reveal monitor turn heading in visual snapshot | [sase-1zk.9](sase-1zk.9.md) | 2026-12-16 20:49:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1nc][1] | Check whether any active phase changed the selection of the last turn for escalation | 1 |
| read-by | [agent:sase-1zk.2][2] | Need epic scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nc/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.2/README.md

<!-- sase:referenced-by:end -->
