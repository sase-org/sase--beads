# Bead: sase-11l.7 — Hold un-dispatched proc units

[Bead Pages](../README.md) / [sase-11l](README.md) / sase-11l.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ls](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ls.md) · **Assignee:** `sase-11l.7` · **Size:** medium
**Created:** 2026-09-15 22:46:04 EDT · **Closed:** 2026-09-16 14:25:24 EDT
**Plan:** [202609/hold\_directive.md](https://github.com/sase-org/sase--plans/blob/main/202609/hold_directive.md)

## Description

hold-proc-targets: evaluate the hold predicate at the admission-engine eligibility boundary so lexical and future selectors fence stand-alone procs before dispatch, while dispatched procs stay immune.

## Notes

[2026-09-16T18:25:24Z · sase-11l.7] Implemented pre-dispatch proc hold admission and verified: cargo fmt; cargo test proc_shell_matches_name_and_hood_selectors_without_family_kin; cargo test proc_hold_blocks_waiting_to_eligible_and_eligible_to_dispatch; just rust-dev-install; tools/check_sase_core_rs_bindings; tools/validate_sase_core_rs; targeted proc-hold pytest; just check. epic-symbols clean before close.

## Dependencies

- **Blocks:** [sase-11l.10](sase-11l.10.md) ✓ · ⧖ 2026-09-15
- **Depends on:** [sase-11l.4](sase-11l.4.md) ✓ · ⧖ 2026-09-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-11l.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-11l.7/README.md) | [sase-11l.7](sase-11l.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b5f51b1`](https://github.com/sase-org/sase/commit/b5f51b192e5995a55d6a0571cf1aad7f6c394906) | feat(agent): hold undispatched procs before dispatch | [sase-11l.7](sase-11l.7.md) | 2026-09-16 15:08:03 EDT |
| sase-core | [`sase-core@4ec5fca`](https://github.com/sase-org/sase-core/commit/4ec5fca725227c0e8a060189a40b42afa42d5e51) | feat(agent): expose proc hold admission facts | [sase-11l.7](sase-11l.7.md) | 2026-09-16 15:11:59 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.grk][1] | Need hold epic phase statuses to time the %hold memory recommendation | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md

<!-- sase:referenced-by:end -->
