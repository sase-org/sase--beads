# Bead: sase-wz — Remove the dead clan cleanup scope from the Rust cleanup planner and its Python mirror

[Bead Pages](../README.md) / sase-wz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ge](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ge.md) · **Size:** medium
**Created:** 2026-09-05 17:31:09 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-wo][1] | The Choose clan removal deletes the cleanup panel's bare-uppercase C binding that sase-wo inventories as dead under CSI-u; sase-wo's remaining scope shrinks by one modal key |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wo/README.md

<!-- sase:links:end -->

## Description

While planning the removal of the "Choose clan" option from the ACE Agent Cleanup panel (which deletes the only producers of the `clan` cleanup scope: `AgentCleanupClanModal` and `AgentCleanupClanMixin._plan_clan_cleanup_container`), I confirmed the scope will become dead wire surface with no remaining producer:

- sase-core (`crates/sase_core/src/agent_cleanup/`): `CLEANUP_SCOPE_CLAN` in `wire.rs:16`, request fields `clan_name`/`clan_generation` (`wire.rs:119-121`), target fields `agent_clan`/`agent_clan_generation` (`wire.rs:83-85`, used only by the clan-scope match), the `CLEANUP_SCOPE_CLAN` planner arm (`planner.rs:95-103`), and the clan-scope planner tests (~lines 1209-1330, 1600+, 2012).
- sase repo Python mirror: `CLEANUP_SCOPE_CLAN`, `clan_name`/`clan_generation`, and `agent_clan`/`agent_clan_generation` in `src/sase/core/agent_cleanup_wire.py`, the clan-scope branch in `src/sase/core/agent_cleanup_python.py:90-96`, the clan target fields copied in `src/sase/core/agent_cleanup_targets.py:51-52`, and the clan tests under `tests/test_core_facade/`.

Removing the scope requires the Rust wire change, an `AGENT_CLEANUP_WIRE_SCHEMA_VERSION` bump decision (the Python facade falls back to the reference planner on version mismatch), a sase-core release/floor bump, and a lockstep mirror update in the sase repo — cross-repo work that should not ride along with the TUI-only option removal.

Precondition: do not start until the "Choose clan" panel-option removal tale has landed (it deletes the last producers of this scope).

---

\## Feature proposal

Delete the clan cleanup scope end-to-end once nothing produces it: CLEANUP_SCOPE_CLAN, clan_name/clan_generation request fields, agent_clan/agent_clan_generation target fields, the planner clan arm and its tests in sase-core, plus the mirrored constants/branch/fields/tests in the sase repo, with the wire schema version handled so the facade's Rust/Python planners stay in agreement.

The current work is a sase-repo-only TUI change (remove the Choose clan option and its chooser modal/mixin). Deleting the planner scope crosses the Rust core boundary and needs a sase-core wire change, schema-version bump, release/floor coordination, and a lockstep Python-mirror update, so it must land separately after the TUI removal.

## Lineage

```mermaid
flowchart TD
    n0["sase-wz: Remove the dead clan cleanup scope from the Rust cleanup planner and its Python mirror [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17d.12.2--3][1] | Need cleanup planner task to see if parallel skip tests belong there | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17d.12.2.md

<!-- sase:referenced-by:end -->
