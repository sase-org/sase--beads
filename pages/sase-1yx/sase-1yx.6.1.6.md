# Bead: sase-1yx.6.1.6 — sase · approved\_launch beta flag, admission on the TaskTriage tick, grant and source-report API, CLI

[Bead Pages](../README.md) / [sase-1yx.6.1](sase-1yx.6.1.md) / sase-1yx.6.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.md) · **Assignee:** `sase-1yx.6.1.6` · **Size:** medium
**Created:** 2026-12-16 10:48:47 EST · **Closed:** 2026-12-16 16:25:36 EST
**Plan:** [202612/bob\_loop\_epic3\_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic3_enforcement.md)

## Description

sase-admission: create the approved_launch beta flag, run admission on the TaskTriage tick, add the agent-refusing grant and source-report Python API and the sase bead approved-launch CLI, document it, and move the core pin.

## Notes

[2026-12-16T21:25:13Z · sase-1yx.6.1.6] PROPOSED FOLLOW-UP: [flake] tests/ace/tui/test_agent_archive_reader.py::test_files_dispatch_skips_active_and_workspace_fallback uses shared /tmp/retained.diff and failed once under full-check load (load1 22-26) while passing in isolation, as a full file (12 passed), and combined with admission suites (71 passed); no owner, untouched by this phase -r record unrelated load flake for land-agent triage

[2026-12-16T21:25:36Z · sase-1yx.6.1.6] sase-admission landed: approved_launch beta flag (sase-1zl) with registry entry; bead.approved_launch caps in default_config.yml with validated accessors, schema, and rendered config docs; sase.bead.approved_launch adapter (grant/revoke/report_source/pause/resume/resolve refuse in agents, fail closed) with idempotent journal ops; admission step at the end of the TaskTriage tick under the same lock (reserve-submit-ack, crash-safe, proof-then-launch, release-on-known-failure); sase bead approved-launch CLI (status/dry-run/grant/revoke/pause/resume/resolve, --json, routed project resolution) with CLI reference docs; new approved-launch reference page plus README/nav/llms entries; core pin already contains the admission commit (3fb4d4f7 == core HEAD, no move). Verified: sase tool run check green on every lint gate (ruff, mypy, feature flags, symvision, docs contract, epic-symbol freshness) and 66740+ scoped tests passed; the single failure is an unrelated /tmp-path load flake in the ACE archive-reader test, recorded as PROPOSED FOLLOW-UP. Live CLI smoke-tested against a temp SASE_HOME (grant idempotency, collision, pause hold, agent-refusal exit 2). No epic-symbols keyed to this bead; report_source/reservation re-keyed to sase-1yx.6.1.10.

## Dependencies

- **Depends on:** [sase-1yx.6.1.1](sase-1yx.6.1.1.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1yx.6.1.10](sase-1yx.6.1.10.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [sase-1yx.6.1.2](sase-1yx.6.1.2.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.6/README.md) | [sase-1yx.6.1.6](sase-1yx.6.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3b07b83`](https://github.com/sase-org/sase/commit/3b07b83a02fbaf535f3986465293a04ebf4cb12d) | feat(bead): add approved-launch admission phase with flag, tick, and CLI | [sase-1yx.6.1.6](sase-1yx.6.1.6.md) | 2026-12-16 16:47:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.6][1] | Need full bead JSON including notes and design | 2 |
| read-by | [agent:sase-1yx.6.1.land][2] | Confirm exact forwarded proposals, planning-only notes and phase statuses before proposing the repair tale | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.6/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md

<!-- sase:referenced-by:end -->
