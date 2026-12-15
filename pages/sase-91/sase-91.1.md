# Bead: sase-91.1 — Total historical name classification in sase-core

[Bead Pages](../README.md) / [sase-91](README.md) / sase-91.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-91.1` · **Size:** medium
**Created:** 2026-07-24 19:41:54 EDT
**Plan:** [202607/agents\_sidecar\_publication\_recovery.md](https://github.com/sase-org/sase--plans/blob/main/202607/agents_sidecar_publication_recovery.md)

## Description

'Phase 1: Total historical name classification in sase-core' section: make hood/family classification of historical agent names total so a legacy name is classified rather than raising, while keeping strict validation for newly created names.

## Notes

[2026-07-25T00:01:05Z · bryanbugyi34@gmail.com] COMMIT: d0b3a88

[2026-07-30T22:15:13Z · bryanbugyi34@gmail.com] [2026-07-24T23:58:07Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented terminal-segment historical family parsing in sase-core; added strict validate_agent_name creation entry point; made hood membership candidate-total; made hood/ancestor/globalization/link and relationship read paths tolerate path-safe legacy names; exposed strict validation via PyO3; rebuilt the binding. Verified cargo fmt --check, workspace clippy -D warnings, cargo test --workspace, and targeted Python identity/publication tests.

## Dependencies

- **Blocks:** [sase-91.2](sase-91.2.md) ✓ · ⧖ 2026-07-24
- **Blocks:** [sase-91.5](sase-91.5.md) ✓ · ⧖ 2026-07-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-91.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-91.1/README.md) | [sase-91.1](sase-91.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d0b3a88`](https://github.com/sase-org/sase-core/commit/d0b3a88636c0f886db8b4a8afe3a604484eb27a3) | fix(agent-identity): tolerate historical family names (sase-91.1) | [sase-91.1](sase-91.1.md) | 2026-07-24 20:01:05 EDT |
