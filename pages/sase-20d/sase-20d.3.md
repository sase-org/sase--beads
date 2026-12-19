# Bead: sase-20d.3 — Guarded sase bob claim engine and CLI

[Bead Pages](../README.md) / [sase-20d](README.md) / sase-20d.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9p.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.9p.plan.md) · **Assignee:** `sase-20d.3` · **Size:** medium
**Created:** 2026-12-18 13:51:16 EST · **Closed:** 2026-12-19 09:08:05 EST
**Plan:** [202612/bob\_task\_bead\_claim.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_bead_claim.md)

## Description

bob-claim-engine-and-cli: implement claim.py safety, privacy, writer-pin, and atomic LAUNCHED attach logic plus the sase bob claim CLI.

## Notes

[2026-12-19T14:07:53Z · sase-20d.3] PROPOSED FOLLOW-UP: Clean-base sase-bob unit suite has 7 pre-existing research_swarm_unavailable failures when sase-research-artifacts is absent (already tracked by sase-20u) — observed 7/7 in sase tool run check af1b1c683dcd1f42737248126d6533ea while 1026 passed, 72 skipped, 90.64% coverage.

[2026-12-19T14:08:05Z · sase-20d.3] Implemented src/bob_sase/claim.py guarded attach engine and sase bob claim CLI in linked sase-bob. Verified ruff check, ruff format --check (111 files), mypy (39 files), sase bob claim --help, and sase tool run check (af1b1c683dcd1f42737248126d6533ea): 1026 passed, 72 e2e skipped, 90.64% total coverage (claim.py 96%), 7 pre-existing failures tracked by sase-20u.

## Dependencies

- **Depends on:** [sase-20d.2](sase-20d.2.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-20d.4](sase-20d.4.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-20d.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.3/README.md) | [sase-20d.3](sase-20d.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@686654f`](https://github.com/bobs-org/sase-bob/commit/686654f041606f92f6a4ec6739600a0af2da67d4) | feat(bob-sase): add guarded claim engine and sase bob claim CLI | [sase-20d.3](sase-20d.3.md) | 2026-12-19 09:09:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20d.3][1] | Check existing notes before adding PROPOSED FOLLOW-UP and closing | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.3/README.md

<!-- sase:referenced-by:end -->
