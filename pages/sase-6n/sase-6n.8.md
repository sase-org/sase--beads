# Bead: sase-6n.8 — Glossary, docs, and chezmoi migration

[Bead Pages](../README.md) / [sase-6n](README.md) / sase-6n.8

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6n.8`
**Created:** 2026-07-17 17:35:33 EDT
**Plan:** [202607/agent\_clans\_families\_tribes.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_clans_families_tribes.md)

## Description

'Phase docs-memory' section: rewrite the glossary definitions (user-authorized), refresh docs and help surfaces, and migrate research_swarm plus %g usages in the chezmoi repo.

## Notes

[2026-07-18T00:45:04Z · bryanbugyi34@gmail.com] COMMIT: c9e344de

[2026-07-30T22:03:01Z · bryanbugyi34@gmail.com] [2026-07-18T00:37:49Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Completed glossary/docs/generated-skill and chezmoi clan/tribe migration. sase-nvim has no hard-coded family/group directive support and required no change. Focused directive/skill tests: 131 passed; research_swarm expansion and chezmoi formatting/YAML validation passed. Full just check is blocked at HEAD by unrelated notification-gate API drift (missing GateChoice/GateExtra/execute_gate_choice), also affecting mypy, Symvision, and broad test collection.

[2026-07-30T22:03:04Z · bryanbugyi34@gmail.com] [2026-07-18T00:44:12Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: a389279ad

## Dependencies

- **Depends on:** [sase-6n.4](sase-6n.4.md) ✓ · ⧖ 2026-07-17
- **Depends on:** [sase-6n.5](sase-6n.5.md) ✓ · ⧖ 2026-07-17
- **Depends on:** [sase-6n.7](sase-6n.7.md) ✓ · ⧖ 2026-07-17
- **Blocks:** [sase-6n.9](sase-6n.9.md) ✓ · ⧖ 2026-07-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6n.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.8/README.md) | [sase-6n.8](sase-6n.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`325efd1`](https://github.com/sase-org/sase/commit/325efd1529b9f55f91f21c121a99f603d5e3c157) | docs: document agent clans, families, and tribes (sase-6n.8) | [sase-6n.8](sase-6n.8.md) | 2026-07-17 20:44:21 EDT |
