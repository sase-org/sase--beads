# Bead: sase-1yx.4.1.12 — sase-bob · crash-boundary, privacy-sentinel and timing suite against a real bob

[Bead Pages](../README.md) / [sase-1yx.4.1](sase-1yx.4.1.md) / sase-1yx.4.1.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) · **Assignee:** `sase-1yx.4.1.12` · **Size:** large
**Created:** 2026-12-15 16:20:22 EST · **Closed:** 2026-12-16 09:02:04 EST
**Plan:** [202612/bob\_loop\_epic2\_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)

## Description

crash-suite: prove every crash boundary converges to one bead and one worker with zero cross-task claims, prove the privacy sentinels on every output surface, and prove tag-to-link timing, on fixture vaults with a real bob build.

## Notes

[2026-12-16T14:01:45Z · sase-1yx.4.1.12] PROPOSED FOLLOW-UP: PyPI sase 0.18.1 cannot typecheck or run SaseAgents.lookup — clean sase-bob cbbaa35 with this checkout venv fails mypy (sase_api.py:684 AgentNamedLookupUnavailable missing; :690 include_dead unexpected) and tests/test_sase_api.py::test_sase_agents_lookup_includes_dead plus test_sase_agents_lookup_unavailable. Identical on the dirty tree. Needs a sase release that exports AgentNamedLookupUnavailable and find_named_agent(..., include_dead=True), or sase-bob pinned to source sase. Does not block crash-suite closure.

[2026-12-16T14:02:04Z · sase-1yx.4.1.12] Verified crash-suite on sase-bob against a real debug bob.

Build: bob-cli edd11bf3 cargo build --locked --bin bob (debug). BOB_E2E_BIN=/home/bryan/.cache/sase/tmp/cargo-targets/gh_sase-org__sase-ws0-261216_073052/debug/bob (bob 0.9.1+unstamped). Never PATH fallback.

just e2e: 19 passed / 0 failed in 16.36s. Cases: draft adopt, BOB_AGENTS_TEST_FAIL_AFTER_NOTE_WRITE orphan-note reuse, claim-before-ledger, launch ack before/after with harvest recover/preserve, lost handoff Held·launch unproven + one notification, double submit, digest race then fresh settle, claim race with warning, restored tag reclaim gen=1, restored id-less Held·changed, identical twins reverse-order approve, not_writer then busy flock, NY midnight budget cap 1, public_store then public_ok, mid-flight close leave-to-finish, privacy sentinels on every SASE surface, worker-read cleaned title+reqs+vault rules+bob-return, tag-to-link 60s simulated (settle_seconds=60, bound 120s) with [/], persistent ^block-id, one [[agents/2026/<bead>|🤖 <bead>]] and one pickup stamp.

Unset BOB_E2E_BIN: 19 e2e skipped. just test: 661 passed, 2 failed identically on clean cbbaa35 (SaseAgents.lookup vs PyPI sase 0.18.1); coverage 96% (gate 90%). sase tool run check failed the same mypy on clean main. Recorded PROPOSED FOLLOW-UP. No bob-cli source edits. Isolation held: no bind, plugin sync, live vault, worker launch, or notifications.

## Dependencies

- **Depends on:** [sase-1yx.4.1.11](sase-1yx.4.1.11.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4.1.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.1.12.md) | [sase-1yx.4.1.12](sase-1yx.4.1.12.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@17aa3b6`](https://github.com/bobs-org/sase-bob/commit/17aa3b65b73bfed5b208f927cabc0f59806bd963) | test(dispatch): prove crash recovery against a real debug bob | [sase-1yx.4.1.12](sase-1yx.4.1.12.md) | 2026-12-16 09:03:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.4.1.4][1] | Check sibling phase status and bob-anchor notes to build on | 1 |
| read-by | [agent:sase-1yx.4.1.land][2] | Need the child scope and notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md

<!-- sase:referenced-by:end -->
