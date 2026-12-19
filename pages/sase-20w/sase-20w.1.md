# Bead: sase-20w.1 — Recognize live project workers and retain proof when retiring a grant

[Bead Pages](../README.md) / [sase-20w](README.md) / sase-20w.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ok](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ok.md) · **Assignee:** `sase-20w.1` · **Size:** medium
**Created:** 2026-12-19 08:42:24 EST · **Closed:** 2026-12-19 09:30:16 EST
**Plan:** [202612/bob\_launch\_status.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_launch_status.md)

## Description

core: fix the two Rust verdicts that misclassified the live worker and its reservation, with isolated tests.

## Notes

[2026-12-19T14:30:16Z · sase-20w.1] Verified on sase-core at 1945b820: a full project ace-run with process identity and PID in agent_meta, no done/waiting/running marker, and a matching live owner is Running; a live successor after a gate uses the latest turn; waiting, gate, incomplete history, stopped, dead, zombie, mismatched, unverifiable, and workflow-only PID stay unknown. An in-progress matching reserved/submitted reservation retires as launch_proven even when the live scan lags; live worker proof on a matching outstanding reservation is preserved; closed/ready/canceled/unreserved/wrong-identity stay bead_not_open; released stays reservation_released; paused still wins. Binding evaluate_admission covers the existing wire. sase tool run check on sase-core passed (f02d4be10801f30a09970cf26e04f2d5).

## Dependencies

- **Blocks:** [sase-20w.2](sase-20w.2.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20w.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.1/README.md) | [sase-20w.1](sase-20w.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@2ac0322`](https://github.com/sase-org/sase-core/commit/2ac03224a280b24faae9147e308ba78b8a2cfde0) | fix(core): recognize live project workers and prove in-progress reservations | [sase-20w.1](sase-20w.1.md) | 2026-12-19 09:34:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20w.1][1] | Need the phase scope and design file | 5 |
| read-by | [agent:sase-20w.2][2] | Need phase core output, commit SHA, and notes | 1 |
| read-by | [agent:sase-20w.3][3] | Check core phase completion for bridge dependencies | 1 |
| read-by | [agent:sase-20w.3--esc_7821f207][3] | Verify core phase SHA and scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20w.3.md

<!-- sase:referenced-by:end -->
