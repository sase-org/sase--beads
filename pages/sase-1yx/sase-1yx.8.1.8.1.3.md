# Bead: sase-1yx.8.1.8.1.3 — Prove a single research-highlights ADD with correct credit

[Bead Pages](../README.md) / [sase-1yx.8.1.8.1](sase-1yx.8.1.8.1.md) / sase-1yx.8.1.8.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.md) · **Assignee:** `sase-1yx.8.1.8.1.3` · **Size:** medium
**Created:** 2026-12-17 21:58:13 EST · **Closed:** 2026-12-18 02:17:59 EST
**Plan:** [202612/bob\_real\_mix\_exit\_proofs.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_real_mix_exit_proofs.md)

## Description

capture: run the installed hook filter and real chezmoi capture script on the research scenarios. Verify draft exclusion, replay, publisher identity and URL fallback.

## Notes

[2026-12-18T06:47:12Z · sase-1yx.8.1.8.1.3--esc_45547363] PROPOSED FOLLOW-UP: Repair the stale plan harvest size assertion in sase-bob/tests/test_harvest.py:176 and restore the 90% coverage gate to green. With BOB_E2E_BIN unset, sase tool run check on clean SASE aa98cadc0a and clean sase-bob 8885977 (58d7efea5523e99e7addbf9775cbefd1) and on the edited trees (d68a87db36b0ee14c5fed7237f6e58c0) both passed lint and mypy, then failed on exactly the same eight plan/epic tests. Request lacks a size attribute. Both had 854 passed, 52 skipped and 87.92% coverage. Compared the failing node IDs, exceptions, locations and coverage totals. Also reported on phases .1 and .2. No matching task found by bead search.

[2026-12-18T06:50:23Z · sase-1yx.8.1.8.1.3--esc_45547363] Capture verification on SASE aa98cadc0a and sase-bob 8885977 with edits, sase-core 8203e7cd (0.46.9), debug bob-cli 0523ef49, research provider b9aecfc (0.3.1) and unchanged chezmoi 33012325. Source binding install 9d6a958f7a4c0e357124a24563a94874 and debug build 131553989d5f30c6b93f72df219a3265 succeeded. Confirmed source paths, Rust bindings and installed provider entry points. Fixed multiword VCS launch refs that sent Sase Lab to a separate Sase project, mirrored the user-layer hook config with trust enforcement intact, and carried publisher project context into artifact creation. Verified 69 SASE tests and just fix. All 16 affected just e2e cases passed. Capture 28fc5d2dc86cdd1d2db8f9bcf6ba408f (3/3), research 9c74b5d12e686c8fc62ebf52592e8827 (10/10), sandbox 391d7569f779b1145b6e69979a023c7e (3/3). The installed filter and real script produced one canonical ADD and one recorded create per world with no duplicate on replay. No draft, intermediate or artifact match. Debug Bob handled ref show and create help, while the wrapper recorded create without rendering. Default credited the lead. Linker URL success credited the lead and HTTPS URL, failure retained linker credit. Ledger and persisted Agent Note retained the canonical publisher artifact. No phase or epic symbol entries. The clean-base Bob failure is documented separately. Primary guarded verification still required before closing.

[2026-12-18T07:17:59Z · sase-1yx.8.1.8.1.3--mon-6] Closed by explicit `sase stitch create -B close` after create_commit landed c3379ac976 ("fix(project-tags): preserve multiword project names in VCS launch refs"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-1yx.8.1.8.1.3` if more work remains.

## Dependencies

- **Depends on:** [sase-1yx.8.1.8.1.2](sase-1yx.8.1.8.1.2.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1yx.8.1.8.1.4](sase-1yx.8.1.8.1.4.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.8.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.1.3.md) | [sase-1yx.8.1.8.1.3](sase-1yx.8.1.8.1.3.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@c08040f`](https://github.com/bobs-org/sase-bob/commit/c08040f5015ec70b542662aad75b93efe2c53862) | test(e2e): prove research capture attribution | [sase-1yx.8.1.8.1.3](sase-1yx.8.1.8.1.3.md) | 2026-12-18 00:11:12 EST |
| sase-bob | [`sase-bob@8885977`](https://github.com/bobs-org/sase-bob/commit/888597738e593d083678efe4c851a2ef5050ab7a) | test: preserve real research capture proof changes | [sase-1yx.8.1.8.1.3](sase-1yx.8.1.8.1.3.md) | 2026-12-18 01:21:47 EST |
| sase | [`c3379ac`](https://github.com/sase-org/sase/commit/c3379ac976feedc9cb309dba1e766c3db7d85d21) | fix(project-tags): preserve multiword project names in VCS launch refs | [sase-1yx.8.1.8.1.3](sase-1yx.8.1.8.1.3.md) | 2026-12-18 02:16:03 EST |
| sase-bob | [`sase-bob@0058519`](https://github.com/bobs-org/sase-bob/commit/0058519e231d647284ea016acfa9fe36df73d5e4) | test(e2e): verify research capture and publisher credit through the installed hook | [sase-1yx.8.1.8.1.3](sase-1yx.8.1.8.1.3.md) | 2026-12-18 02:18:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.land][1] | Confirm unexplained planning turn delivered the exit proofs and inspect all delegated notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md

<!-- sase:referenced-by:end -->
