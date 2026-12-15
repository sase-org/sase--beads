# Bead: sase-ei.3 — Historical agent identity and chat migration

[Bead Pages](../README.md) / [sase-ei](README.md) / sase-ei.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-eh](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-eh/README.md) · **Assignee:** `sase-ei.3` · **Size:** large
**Created:** 2026-08-03 04:48:07 EDT · **Closed:** 2026-08-03 09:27:22 EDT

## Description

agent-history: migrate derived bead-named agents, structured run artifacts, chats, registries, and agents-sidecar bundles while preserving old hosted agent links through explicit compatibility aliases.

## Notes

[2026-08-03T13:27:22Z · sase-ei.3] Implemented historical agent identity migration preview/apply API, agents-sidecar compatibility aliases, alias-aware regeneration planning, and focused audit/tests. Verified with just install, focused migration/sidecar/audit tests, and just check through all non-test gates; the only full-suite failure was the known flaky bead contention test, which passed on focused rerun and was corroborated on sase-e2.

[2026-08-03T19:41:09Z · sase-ez.3] RETIREMENT AUDIT: sase repo historical-agent commit b4db947d2 was reverted by f2cd75bc5.

## Dependencies

- **Depends on:** [sase-ei.1](sase-ei.1.md) ✓ · ⧖ 2026-08-03
- **Blocks:** [sase-ei.4](sase-ei.4.md) ✓ · ⧖ 2026-08-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ei.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ei.3.md) | [sase-ei.3](sase-ei.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b4db947`](https://github.com/sase-org/sase/commit/b4db947d2c746c1c4aebc68f3d3ecee95ae44a9f) | feat(agent-names): migrate historical agent identities | [sase-ei.3](sase-ei.3.md) | 2026-08-03 09:29:25 EDT |
