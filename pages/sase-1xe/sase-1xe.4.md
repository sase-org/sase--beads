# Bead: sase-1xe.4 — Long config paths no longer fail finalizer planning (sase-1t4)

[Bead Pages](../README.md) / [sase-1xe](README.md) / sase-1xe.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6j.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6j.plan.md) · **Assignee:** `sase-1xe.4` · **Size:** small
**Created:** 2026-12-12 10:09:02 EST · **Closed:** 2026-12-12 16:12:57 EST
**Plan:** [202612/ready\_bug\_beads\_sequential\_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)

## Description

provenance_id: add one core rule for a bounded, deterministic finalizer provenance id and use it in both Python producers, keeping today's id for paths that already fit (sase-1t4).

## Notes

[2026-12-12T21:12:51Z · sase-1xe.4] TASK RESOLVED: sase-1t4 — sase-core finalizer::finalizer_provenance_id now bounds the id to 160 bytes (unchanged <layer>:<path> when it fits, else <layer>:sha256:<digest of the whole id>), and both Python producers (config to_wire, catalog) call it. Under the real 73-char agent TMPDIR, tests/fakey/test_agent_hijack_canary.py went from 2 failed/4 passed before the fix to 6 passed after. Regression tests: tests/test_finalizer_provenance_id.py and finalizer/provenance.rs; 8 of the 15 Python tests failed on unfixed code, with the bead error "provenance_id must be nonblank and at most 160 bytes".

[2026-12-12T21:12:57Z · sase-1xe.4] Long config paths no longer fail finalizer planning. Added one sase-core rule (finalizer_provenance_id) with its sase_core_rs binding, used by both Python producers. Ids that fit 160 bytes are unchanged, so already sealed plans still match. The digest covers layer and path together, so ids stay distinct when a long layer name is cut too. The catalog "Configured from" line and the sealed-plan mismatch error keep the full path. Verified: hijack canaries 6/6 under the long agent TMPDIR (2 failed before); sase-core check eb469a021d26435eec2e92d8f77f6340 and sase check 93bff95190f30b86367b1335cdc8c6f3 both succeeded. sase needs sase-core-revision.txt moved to the new core commit; left to host completion.

## Dependencies

- **Depends on:** [sase-1xe.3](sase-1xe.3.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [sase-1xe.5](sase-1xe.5.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xe.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.4/README.md) | [sase-1xe.4](sase-1xe.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@3172167`](https://github.com/sase-org/sase-core/commit/317216717c6429cd0f66783b4a64e5a9f8c481f5) | feat(finalizer): add a bounded provenance id for config layers | [sase-1xe.4](sase-1xe.4.md) | 2026-12-12 16:13:53 EST |
| sase | [`cfd151b`](https://github.com/sase-org/sase/commit/cfd151bd45887eb14de0c878e8c0168d269fd3de) | fix(finalizers): let long config paths through finalizer planning | [sase-1xe.4](sase-1xe.4.md) | 2026-12-12 16:15:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xe.4][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.4/README.md

<!-- sase:referenced-by:end -->
