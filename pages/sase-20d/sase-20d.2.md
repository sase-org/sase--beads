# Bead: sase-20d.2 — Ledger v7 attached-worker schema and sase\_api adapters

[Bead Pages](../README.md) / [sase-20d](README.md) / sase-20d.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9p.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.9p.plan.md) · **Assignee:** `sase-20d.2` · **Size:** medium
**Created:** 2026-12-18 13:51:16 EST · **Closed:** 2026-12-19 08:42:38 EST
**Plan:** [202612/bob\_task\_bead\_claim.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_bead_claim.md)

## Description

bob-ledger-v7-and-sase-api: add Ledger v7 columns and intake/gate guards, LaunchFacts.project_key, and SaseBeads/bind_turn_bead adapters.

## Notes

[2026-12-19T02:04:03Z · sase-20d.2] PROPOSED FOLLOW-UP: sase-bob coverage sits at ~89.7% branch total, below the 90% fail_under gate; the clean base tree measures 89.63% so the shortfall is pre-existing and not from this phase (this phase raised it to 89.78% with full line+branch coverage of its new code). sase tool run check still exits 0. Consider a dedicated coverage bead for the long-tail misses in handoff.py/harvest.py/reactions.py/sase_api.py.

[2026-12-19T02:25:41Z · sase-20d.2] READY TO CLOSE - blocked only by upstream epic-symbol rows: all phase work is landed in the two trees and verified (sase tool run check in sase-bob succeeded: ruff, format, mypy strict, 916 passed 66 skipped). sase-side resolution is complete locally (4 sase-20d.2 rows dropped from sase Justfile, 4 sase-bob symvision pragmas added to src/sase/agent/bead_binding.py, symvision proven green with the consumer visible). sase bead close refuses solely because origin/master Justfile still carries the 4 rows; re-keying locally cannot help since the guard unions local+upstream. To finish: land the sase-side diff (Justfile + bead_binding.py) to sase master, then re-run: sase bead epic-symbols sase-20d.2 (expect empty) && sase bead close sase-20d.2.

[2026-12-19T11:24:20Z · sase-20d.2] Verified the restored implementation against current main. The gateway change at 216271d already owns schema v7, so worker_agent, worker_run and claim_source ship in append-only v8 with tests from v6 and v7. Linked sase-bob check 5525c3dbc5eaf9409c3503eee1eb42a4 passed ruff, formatting, strict mypy and 974 tests (66 skipped, 90.39% coverage). Tests cover terminal chaining, no launch debit, interrupted attachments under both launch authorities, direct to plan escalation, project identity and real SASE binding, assignment and research return preservation. SASE passed 14 focused tests and Symvision with the linked consumer. Replaced all four local temporary exemptions with verified cross-repository references. Upstream-only rows will clear when the host publishes SASE, then the primary commit action can close only this phase.

[2026-12-19T13:31:58Z · sase-20d.2--1] PROPOSED FOLLOW-UP: Make lean-wait import checks portable to distro Python — the two import assertions in tests/test_run_agent_lean_wait_contract.py fail on this tree and a clean git archive of ce16d622e3 with the identical extra module /usr/lib/python3.12/sitecustomize.py. This corroborates sase-20d.1 note 1. SASE check 851db28e5da280d6373fbc019f2b0f23 passed every pre-test gate but reached its two-hour timeout during the 6,231-file selection.

[2026-12-19T13:39:55Z · sase-20d.2--1] Recovery verification passed. Bob check bf1200475e5d6519678c345b784a13ab passed Ruff, formatting, mypy, 974 tests (66 skipped) and the coverage gate at 90.39%. The SASE check passed all pre-test gates including Symvision, then timed out during the full suite. Verified the SASE Python AST is unchanged and Justfile changes affect only Symvision. Reran 53 relevant SASE files via tools/run_pytest scoped on managed Python 3.12.13 with workspace dependencies (742 passed, 1 skipped), including the lean-wait checks, binding, research, symbol guards, Justfile and contract manifest. Both diffs pass git diff --check. Only origin/master retains the old exemptions, so the primary host commit requests this phase close after publication.

[2026-12-19T13:42:38Z · sase-20d.2--1] Closed by explicit `sase stitch create -B close` after create_commit landed 640e39937d ("chore(symvision): verify turn binding against the linked Bob adapters"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-20d.2` if more work remains.

## Dependencies

- **Depends on:** [sase-20d.1](sase-20d.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-20d.3](sase-20d.3.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-20d.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-20d.2.md) | [sase-20d.2](sase-20d.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`640e399`](https://github.com/sase-org/sase/commit/640e39937d3ed4b7ba57b36fb5b23e4833efd2a4) | chore(symvision): verify turn binding against the linked Bob adapters | [sase-20d.2](sase-20d.2.md) | 2026-12-19 08:41:55 EST |
| sase-bob | [`sase-bob@5a3ee34`](https://github.com/bobs-org/sase-bob/commit/5a3ee34d5184afb7f66c46f52763f2d3e86d15fb) | feat(bob-sase): track attached workers and bind their SASE beads | [sase-20d.2](sase-20d.2.md) | 2026-12-19 08:42:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.land][1] | Check coexisting Bob claim and umbrella decisions for interface conflicts and outstanding proposals | 1 |
| read-by | [agent:sase-20d.2--1][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-20d.3][3] | Check phase 2 implementation notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1yx.8.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-20d.2.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.3/README.md

<!-- sase:referenced-by:end -->
