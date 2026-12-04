# Bead: sase-1wi.3 — A monitor refused during its starter's turn does not fail the session (sase)

[Bead Pages](../README.md) / [sase-1wi](README.md) / sase-1wi.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jw](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1jw.md) · **Assignee:** `sase-1wi.3` · **Size:** medium
**Created:** 2026-12-04 07:11:38 EST · **Closed:** 2026-12-04 08:03:42 EST
**Plan:** [202612/tool\_run\_store\_wal\_bound.md](https://github.com/sase-org/sase--plans/blob/main/202612/tool_run_store_wal_bound.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1wj][1] | Landing audit found the CLI parity case that phase .3 explicitly permits deferring when the agent-scan wire lacks stop timestamps |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wj/README.md

<!-- sase:links:end -->

## Description

refused_monitor_lane: Stop a settled monitor whose starter was still running or stopped later from acting as the session lane's headline member, keeping its own Failed row in the roster.

## Notes

[2026-12-04T13:03:31Z · sase-1wi.3] PROPOSED FOLLOW-UP: Investigate the known GC leak failure in tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads; sase tool run check classified it KNOWN and linked it to existing task sase-1v2.

[2026-12-04T13:03:42Z · sase-1wi.3] Implemented monitor headline selection so a settled monitor stopped before its agent starter cannot override the session lane; preserved monitor Failed rows and normal post-starter monitor behavior. Added model and root-mirroring regression coverage. Formatting passed; 42 phase model tests and four previously failing status regressions passed. The final sase tool run check reported no new failures and one existing KNOWN GC leak test tracked by sase-1v2, recorded above. Epic-symbol check found no leftovers.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wi.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.3/README.md) | [sase-1wi.3](sase-1wi.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a897cb0`](https://github.com/sase-org/sase/commit/a897cb00f06a781cd375b29247a52c54af8ca100) | fix(tui): keep refused monitors from failing session lanes | [sase-1wi.3](sase-1wi.3.md) | 2026-12-04 08:05:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wi.3][1] | Verify the recorded known check failure and phase notes before closing | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.3/README.md

<!-- sase:referenced-by:end -->
