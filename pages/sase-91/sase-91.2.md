# Bead: sase-91.2 — Non-fatal inventory classification and diagnostics

[Bead Pages](../README.md) / [sase-91](README.md) / sase-91.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-91.2` · **Size:** small
**Created:** 2026-07-24 19:41:58 EDT
**Plan:** [202607/agents\_sidecar\_publication\_recovery.md](https://github.com/sase-org/sase--plans/blob/main/202607/agents_sidecar_publication_recovery.md)

## Description

'Phase 2: Non-fatal inventory classification and diagnostics' section: make hood selection and eligible-hood discovery total, and surface every skipped record as a diagnostic instead of aborting the build.

## Notes

[2026-07-25T00:32:32Z · bryanbugyi34@gmail.com] COMMIT: 6efe5cbb6

[2026-07-30T22:15:16Z · bryanbugyi34@gmail.com] [2026-07-25T00:30:38Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented defensive ProjectHoodInventory selection diagnostics, source labels for inventory runs, real legacy-name inventory/publication coverage, and updated the registry expectation for Phase 1 total legacy-name globalizing. Verification: just test tests/agents_sync/test_inventory.py tests/test_agent_name_registry_claims.py::test_registry_rebuild_globalizes_legacy_terminal_segment_name passed. just check was run; it is blocked by unrelated init skills --check drift in generated sase_chats provider skill files.

## Dependencies

- **Depends on:** [sase-91.1](sase-91.1.md) ✓ · ⧖ 2026-07-24
- **Blocks:** [sase-91.3](sase-91.3.md) ✓ · ⧖ 2026-07-24
- **Blocks:** [sase-91.4](sase-91.4.md) ✓ · ⧖ 2026-07-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-91.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-91.2/README.md) | [sase-91.2](sase-91.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ae44c73`](https://github.com/sase-org/sase/commit/ae44c73b551a0e9fb88c7a81ccc4f7257d4127dc) | fix(agents-sync): diagnose inventory classifier failures (sase-91.2) | [sase-91.2](sase-91.2.md) | 2026-07-24 20:32:38 EDT |
