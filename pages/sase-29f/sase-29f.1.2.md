# Bead: sase-29f.1.2 — Update dismissed identities and affected session members in sase-core

[Bead Pages](../README.md) / [sase-29f.1](sase-29f.1.md) / sase-29f.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29f--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.md) · **Assignee:** `sase-29f.1.2` · **Size:** medium
**Created:** 2026-12-30 20:23:33 EST · **Closed:** 2026-12-31 01:01:17 EST
**Plan:** [202612/fast\_relaunch.md](https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md)

## Description

index: implement transactional dismissal changes and session reconciliation in the Rust agent scan index, with a binding and tests against the full sync.

## Notes

[2026-12-31T06:01:17Z · sase-29f.1.2] Verified sase-core with sase tool run check c12e624a8cf85d70f9fbd753b6f22060 and git diff --check. Seven Rust tests and a registered PyO3 round trip passed, including exact rows and visible records/clan context vs fresh replacement + reconciliation, absent roots, backfill promotion/removal, shared/null suffixes, concurrent writers, stale scans and rollback. No epic symbols. Bridge uses update_agent_artifact_index_dismissals(index_path, request). Read operation=state before scanning. Use operation=sync with expected_generation, identities, complete (true only for JSON plus hidden bundles), projection (metadata string or null), optional force. Use operation=update with added and/or removed exact identities confirmed against both sources and optional expected_generation. On conflict retry fresh, on needs_full_sync verify fully. baseline_ready survives small updates while projection is invalidated. Guarded sync publishes metadata and backfill together. Pin and Python callers remain with bridge per design.

## Dependencies

- **Blocks:** [sase-29f.1.3](sase-29f.1.3.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29f.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.2/README.md) | [sase-29f.1.2](sase-29f.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@29f37b4`](https://github.com/sase-org/sase-core/commit/29f37b46b65b4ab9627ee00f72e51de2c7a00dba) | feat(agent-scan): reconcile affected dismissals and guard full syncs against stale writes | [sase-29f.1.2](sase-29f.1.2.md) | 2026-12-31 01:02:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29f.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-29f.1.3][2] | Need decisions and published core interfaces for the bridge phase | 1 |
| read-by | [agent:sase-29f.1.5][3] | Need sibling phase status and notes | 1 |
| read-by | [agent:sase-29f.1.6][4] | Prior phase notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.6/README.md

<!-- sase:referenced-by:end -->
