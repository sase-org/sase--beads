# Bead: sase-fd — Make the default parallel test suite reliable under host contention

[Bead Pages](../README.md) / sase-fd

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tg](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.tg/README.md) · **Assignee:** `sase-fd.land`
**Created:** 2026-08-05 18:13:51 EDT · **Closed:** 2026-08-05 18:40:39 EDT
**Plan:** [202608/parallel\_suite\_contention\_reliability.md](https://github.com/sase-org/sase--plans/blob/main/202608/parallel_suite_contention_reliability.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/parallel_suite_contention_reliability.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/parallel_suite_contention_reliability.md

<!-- sase:links:end -->

## Description

A full `just test` / `just check` run stops failing single unrelated nodes under xdist and host contention, the flake class is reproducible on demand through a committed deterministic harness, and the harness runs as a gate so newly written contention-fragile tests fail immediately instead of intercepting an unrelated agent's required check weeks later.

## Notes

[2026-08-05T22:25:22Z · sase-fa.land] DISCOVERED ISSUE (reported by epic sase-fa's land agent, not caused by sase-fd): one load-sensitive node in this epic's flake class does not yet have a task bead of its own - tests/notification_store/test_mute_snooze.py::TestMarkMuted::test_unmute_clears_snooze. Phase sase-fa.2 saw it fail in a full parallel 'just test' run (25790 passed / 7 skipped, 2 failures) and pass cleanly in isolation; sase-fa.2's changes were confined to the axe chop/lumberjack removal and touched nothing in notification_store. It fits sase-fd.5 (load-sensitive and order-sensitive non-pump nodes). The other two nodes sase-fa observed are already tracked: sase-e2 (test_concurrent_bead_mutations_wait_past_the_old_lock_timeout) and sase-ct (ACE TUI artifacts_files_detail + agents-slow-tools PNG snapshot), both +1'd with sase-fa's evidence.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-fd.1](sase-fd.1.md) | Deterministic contention model and reproduction lane | ✓ closed | medium | 2026-08-05 | 0 | 0 |
| [sase-fd.2](sase-fd.2.md) | Contention-proof settle for Textual pilot pauses | ✓ closed | medium | 2026-08-05 | 1 | 0 |
| [sase-fd.3](sase-fd.3.md) | Residual ACE TUI nodes that settle cannot reach | ✓ closed | medium | 2026-08-05 | 1 | 0 |
| [sase-fd.4](sase-fd.4.md) | Wall-clock deadline assertions | ✓ closed | medium | 2026-08-05 | 0 | 0 |
| [sase-fd.5](sase-fd.5.md) | Load-sensitive and order-sensitive non-pump nodes | ✓ closed | medium | 2026-08-05 | 1 | 0 |
| [sase-fd.6](sase-fd.6.md) | Gate the harness and soak the full suite | ✓ closed | medium | 2026-08-05 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-fd: Make the default parallel test suite reliable under host contention [closed]"]
    n1["sase-fd.1: Deterministic contention model and reproduction lane [closed]"]
    n2["sase-fd.2: Contention-proof settle for Textual pilot pauses [closed]"]
    n3["sase-fd.3: Residual ACE TUI nodes that settle cannot reach [closed]"]
    n4["sase-fd.4: Wall-clock deadline assertions [closed]"]
    n5["sase-fd.5: Load-sensitive and order-sensitive non-pump nodes [closed]"]
    n6["sase-fd.6: Gate the harness and soak the full suite [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n5
    n2 -.-> n3
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-fd.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fd.2/README.md) | [sase-fd.2](sase-fd.2.md) | 0 |
| [bbugyi200.athena.sase-fd.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fd.3/README.md) | [sase-fd.3](sase-fd.3.md) | 0 |
| [bbugyi200.athena.sase-fd.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fd.5/README.md) | [sase-fd.5](sase-fd.5.md) | 0 |
| [bbugyi200.athena.sase-fd.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fd.6/README.md) | [sase-fd.6](sase-fd.6.md) | 0 |
| [bbugyi200.athena.sase-fd.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fd.land/README.md) | [sase-fd](README.md) | 0 |
