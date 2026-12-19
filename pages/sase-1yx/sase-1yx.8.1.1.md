# Bead: sase-1yx.8.1.1 — sase-core · opt-in delegated parent close for bob tasks and plan-rejected host verdict

[Bead Pages](../README.md) / [sase-1yx.8.1](sase-1yx.8.1.md) / sase-1yx.8.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.md) · **Assignee:** `sase-1yx.8.1.1` · **Size:** medium
**Created:** 2026-12-17 15:30:15 EST · **Closed:** 2026-12-17 16:24:36 EST
**Plan:** [202612/bob\_loop\_epic4\_real\_mix.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic4_real_mix.md)

## Description

core-delegated-close: add TaskTypeCloseWire.delegated_parent_close, immutable IssueWire.close_on_delegated_child, opt-in Task-parent rollup in close_one_and_delegated_parent that refuses rejected/canceled children and preserves return withholding, plus plan_rejected and waiting support in host_completion_verdict and PyO3 bindings.

## Notes

[2026-12-17T21:24:16Z · sase-1yx.8.1.1] PROPOSED FOLLOW-UP: Stabilize agent_scan::index::tests::query_cache::identical_revalidate_is_cheaper_than_cold_decode under full-gate load — already tracked by sase-1vv; the full check inverted its timing once (warm 30.18 ms vs cold 29.40 ms), and an isolated rerun passed.

[2026-12-17T21:24:36Z · sase-1yx.8.1.1] Implemented opt-in delegated Task parent close, immutable create-time stamps, TaskTypeCloseWire policy, and host verdict support for plan_rejected/rejected and waiting. Focused Rust and PyO3 tests passed; full check ran 6,684 tests successfully with the known sase-1vv timing flake as its only failure, and that test passed in isolation.

## Dependencies

- **Blocks:** [sase-1yx.8.1.3](sase-1yx.8.1.3.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.1/README.md) | [sase-1yx.8.1.1](sase-1yx.8.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@5ad7af5`](https://github.com/sase-org/sase-core/commit/5ad7af5a1101d9b92553cc52cccf20b9df4527d8) | feat(core): support delegated parent close verdicts | [sase-1yx.8.1.1](sase-1yx.8.1.1.md) | 2026-12-17 16:26:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.1][1] | Need the phase scope, design file, decisions, and prior work notes | 2 |
| read-by | [agent:sase-1yx.8.1.3][2] | Need upstream dependency phase details | 1 |
| read-by | [agent:sase-1yx.8.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md

<!-- sase:referenced-by:end -->
