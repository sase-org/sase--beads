# Bead: sase-1zk.1 — Remove every deterministic Master Gate red

[Bead Pages](../README.md) / [sase-1zk](README.md) / sase-1zk.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6y.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6y.plan.md) · **Assignee:** `sase-1zk.1` · **Size:** small
**Created:** 2026-12-16 10:37:02 EST · **Closed:** 2026-12-16 11:17:42 EST
**Plan:** [202612/master\_gate\_green\_codex\_cliff\_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)

## Description

ci-reds: test-side fixes for sase-1xs (xdist 3.9 group_names), sase-1xt (3.12 argparse help), sase-1yg (3.12 closed-stdin communicate), and sase-1w6 (overlong AF_UNIX path).

## Notes

[2026-12-16T16:05:31Z · sase-1zk.1] ci-reds fixes applied (5 test-side files, no runtime changes): _contention_shards.py dual-shape add_node_collection (group_names optional, inspect-based forward; new regression test test_collection_accepts_xdist_39_group_names_shape); test_agent_escalate_cli.py accepts 3.12 and 3.13+ help renderings via assert_metavar_option_documented + dual regex order check; test_beads_db_single_owner.py sets proc.stdin=None after close; test_suite_gate_scaled_integration.py binds socket under /tmp mkdtemp with rmtree cleanup. Targeted proof: 24 passed on .venv 3.14 (escalate+contention incl. real sharded xdist run); 12 scheduler tests passed under real xdist 3.9.0 in throwaway venv; 3.12 probes confirm old stdin pattern raises ValueError flush-of-closed-file and new pattern works, old long-path bind fails AF_UNIX-too-long and /tmp bind works, real 3.12 escalate help matches new regexes in order; coordinated-writers node passed; scaled suite node passed under 155-char TMPDIR. Full check: sase tool run 8d1c49d530c8fb4e064c28dcf7c3591c — all 20 lint/validation stages green; test lane still running, joined to monitor.

[2026-12-16T16:14:49Z · sase-1zk.1--1] PROPOSED FOLLOW-UP: scoped check NEW failure tests/dev_update/test_swap_repro_native.py::test_dev_install_over_a_regular_wheel_never_hides_the_module (FileNotFoundError __init__.py window during dev-install over wheel) matches tracked flake sase-1xu; triage touched=false, isolated rerun on clean base passes 1/1, unrelated to ci-reds test-side files

[2026-12-16T16:17:42Z · sase-1zk.1--1] Closed by explicit `sase stitch create -B close` after create_commit landed 03884bc754 ("test(ci-reds): fix deterministic Master Gate reds for xdist, argparse, stdin, socket path"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-1zk.1` if more work remains.

## Dependencies

- **Blocks:** [sase-1zk.2](sase-1zk.2.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zk.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.1.md) | [sase-1zk.1](sase-1zk.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`03884bc`](https://github.com/sase-org/sase/commit/03884bc754568722ea199f3be2d4e379abab5153) | test(ci-reds): fix deterministic Master Gate reds for xdist, argparse, stdin, socket path | [sase-1zk.1](sase-1zk.1.md) | 2026-12-16 11:17:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zk.1--1][1] | Need the phase scope and design file for close verification | 1 |
| read-by | [agent:sase-1zk.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.land.md

<!-- sase:referenced-by:end -->
