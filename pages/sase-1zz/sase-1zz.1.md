# Bead: sase-1zz.1 — Abandon unrecoverable sealed candidates in sase-core's release steward policy

[Bead Pages](../README.md) / [sase-1zz](README.md) / sase-1zz.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.1` · **Size:** medium
**Created:** 2026-12-17 16:41:34 EST · **Closed:** 2026-12-17 17:11:56 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

## Description

steward-core-fix: update sase-core's release_steward::policy::handle_active_train so an unpublishable sealed candidate with zero PyPI files and a completed release.yml run whose retained assets are missing or workflow is broken at tag proposes abandon_candidate instead of wedging in Waiting forever, with Rust unit tests.

## Notes

[2026-12-17T22:11:56Z · sase-1zz.1] handle_active_train now abandons unpublishable sealed candidates with zero PyPI files when the matching release.yml run is not in flight and (retained_asset_missing || workflow_broken_at_tag || (completed && !rerun_eligible)); public candidates are preserved. Added 4 unit tests (burn on missing assets, wait on in-flight, preserve on public files, burn on completed run with missing observation). Verified: just test -p sase_core release_steward 85 passed; sase tool run check exit=0 (run a5b876494ec7b2594cf8dff8ab57b011, verdict pass). No epic-symbol entries remained.

## Dependencies

- **Blocks:** [sase-1zz.3](sase-1zz.3.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.1/README.md) | [sase-1zz.1](sase-1zz.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@fbd166f`](https://github.com/sase-org/sase-core/commit/fbd166f6f026cc2d5e2ccbe6294ec00949457ec6) | fix(release-steward): abandon unrecoverable sealed candidates instead of wedging in Waiting | [sase-1zz.1](sase-1zz.1.md) | 2026-12-17 17:12:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zz.1][1] | Need full details including notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.1/README.md

<!-- sase:referenced-by:end -->
