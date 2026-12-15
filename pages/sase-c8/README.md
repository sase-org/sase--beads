# Bead: sase-c8 — Fix sase bead ref add command dispatch

[Bead Pages](../README.md) / sase-c8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-c8` · **Size:** small
**Created:** 2026-07-31 10:05:03 EDT · **Closed:** 2026-07-31 10:36:27 EDT

## Description

The documented command 'sase bead ref add sase-c7 bead:sase-bj.1' failed on 2026-07-31 with RuntimeError from src/sase/bead/cli_refs.py: 'sase bead ref add was not handled by the Rust fast path'. No matching bead exists. Restore add/remove dispatch or an intentional Python fallback, and add CLI coverage proving a bead reference can be attached and listed.

## Notes

[2026-07-31T14:36:27Z · sase-c8] Replaced the RuntimeError in handle_bead_ref with a real add/rm slow path: it now re-enters the Rust bead CLI core via the new bead_fast_path.execute_bead_cli(..., materialize=True), which resolves and materializes the bead store when the early fast-path context resolution declines (the failure mode that produced 'was not handled by the Rust fast path'). Unknown ref actions now exit 1 instead of raising, a bare 'sase bead ref' no longer depends on list-only namespace attrs, and sase artifact create's bead attachment uses the same materializing entry point. Added CLI coverage: add->list->rm->list round trip through handle_bead_ref, missing-issue error path (exit 1, 'Issue not found'), rust-core-unavailable path (exit 1), and a fast-path test proving execute_bead_cli(materialize=True) succeeds where try_handle_bead_fast_path defers. Verified: just fmt, just lint (all green except the pre-existing is_safe_bead_prefix symvision failure already tracked by sase-c1), tests/main + tests/test_bead + artifact create/e2e + changespec refs (2197 passed), and a live 'sase bead ref add/list/rm' smoke test. The 53 ACE PNG snapshot failures in just test reproduce identically on a clean master checkout and are already tracked by sase-c5/sase-c6.

## Lineage

```mermaid
flowchart TD
    n0["sase-c8: Fix sase bead ref add command dispatch [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-c8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-c8/README.md) | [sase-c8](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4ba3fb4`](https://github.com/sase-org/sase/commit/4ba3fb4e5d9780e7c8309c35f395038370451997) | fix(bead): restore sase bead ref add/rm dispatch | [sase-c8](README.md) | 2026-07-31 10:37:37 EDT |
