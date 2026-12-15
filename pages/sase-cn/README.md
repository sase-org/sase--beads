# Bead: sase-cn — Raise sase-core-rs floor to 0.17.3 for bead\_resolve\_id

[Bead Pages](../README.md) / sase-cn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.qm](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.qm.md) · **Assignee:** `sase-cn`
**Created:** 2026-07-31 14:43:19 EDT · **Closed:** 2026-08-01 07:18:22 EDT

## Description

CI job published-core-minimum-smoke installs the exact minimum from pyproject.toml (sase-core-rs>=0.17.0,<0.18.0 -> 0.17.0) and runs tools/check_sase_core_rs_bindings, which requires every require_rust_binding name in src/ to exist in that wheel.

src/sase/core/bead_read_facade.py:32 calls require_rust_binding("bead_resolve_id"). That binding was added by sase-core commit 791e751 (feat(beads): resolve shorthand bead ids in core) and first ships in published sase-core-rs 0.17.3; `git grep bead_resolve_id v0.17.0 -- crates/sase_core_py/src/lib.rs` finds nothing. So the gate is red on master: a published-minimum install would AttributeError on any shorthand bead ID resolution.

The shorthand plan (sase/repos/plans/202607/bead_id_shorthand.md) never mentioned the dependency floor, which is how this slipped through.

Fix: bump pyproject.toml to sase-core-rs>=0.17.3,<0.18.0 and refresh uv.lock, then confirm with:
  python3 tools/smoke_sase_core_rs_telemetry --print-minimum pyproject.toml
  python3 tools/check_sase_core_rs_bindings   (in a venv with that published wheel)

This is independent of, and should land before, the pending 'multiple bead IDs in sase bead update' tale, which raises the floor again to whatever release carries the new bead_update_many binding.

## Notes

[2026-08-01T11:18:22Z · qv] Closed during open task-bead audit on master d462e97bb. No live sase-cn worker is present in sase agent list. Primary commit 86d820f0b is an ancestor of HEAD, pyproject.toml now declares sase-core-rs>=0.17.4,<0.18.0, python3 tools/smoke_sase_core_rs_telemetry --print-minimum pyproject.toml prints 0.17.4, and uv run python tools/check_sase_core_rs_bindings reports sase_core_rs 0.17.4 exposes all 236 required bindings.

## Lineage

```mermaid
flowchart TD
    n0["sase-cn: Raise sase-core-rs floor to 0.17.3 for bead_resolve_id [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-cn](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-cn/README.md) | [sase-cn](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`86d820f`](https://github.com/sase-org/sase/commit/86d820f0b89700c4befb975aacc753032d7051a3) | build(deps): raise sase-core-rs floor to 0.17.3 | [sase-cn](README.md) | 2026-07-31 15:04:20 EDT |
