# Bead: sase-zv — Retire queue\_capacity\_budget

[Bead Pages](../README.md) / sase-zv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `queue_capacity_budget`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zt.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zt.2/README.md) · **Size:** small
**Created:** 2026-09-12 12:12:32 EDT · **Closed:** 2026-10-10 03:49:23 EDT

## Flag

- **Key:** `queue_capacity_budget`
- **Remove by date:** `2026-12-11`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

A %queue capacity value is this launch's runner-capacity budget and replaces max_running_agents for its own admission decision.

---

\## Feature flag `queue_capacity_budget` · sunset

- **On:** A %queue capacity value is this launch's runner-capacity budget and replaces max_running_agents for its own admission decision.
- **Off:** A %queue capacity value is the legacy pre-admission threshold; max_running_agents still limits the launch and capacity=0 drains to zero.

**Remove when:** The queue-capacity budget semantics, Python wire names, display, and documentation have migrated and the legacy threshold branch can be deleted.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T07:49:23Z · sase-1jc.3] Epic sase-1jc authorizes retiring all 23 flags with enabled behavior preserved. queue_capacity_budget definition removed from src/sase/feature_flags/registry.py and schema regenerated; Off threshold/zero-drain branches deleted across Rust queue parsing/admission/editor/LSP and Python launch/bead/TUI adapters; persisted queue records and percent-hold behavior preserved. sase-core sase tool run check GREEN (run 8a4cc08f4d591f41fa3da9455ca3e1ac).

## Lineage

```mermaid
flowchart TD
    n0["sase-zv: Retire queue_capacity_budget [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17d.12.2--3][1] | Need queue capacity task to see if queue_capacity_completion is already tracked | 1 |
| read-by | [agent:sase-1jc.12][2] | Audit dossier closure for clean-slate ledger | 1 |
| read-by | [agent:sase-1jc.3][3] | queue budget dossier scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17d.12.2.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.3/README.md

<!-- sase:referenced-by:end -->
