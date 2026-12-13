# Bead: sase-1xe.7 — Attachment stores resolve from managed workspaces (sase-1j7)

[Bead Pages](../README.md) / [sase-1xe](README.md) / sase-1xe.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6j.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6j.plan.md) · **Assignee:** `sase-1xe.7` · **Size:** medium
**Created:** 2026-12-12 10:09:03 EST · **Closed:** 2026-12-12 19:26:14 EST
**Plan:** [202612/ready\_bug\_beads\_sequential\_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)

## Description

attachment_key: resolve the canonical project key before looking up attachment stores and the outbox, and report an invalid key instead of "no store" (sase-1j7).

## Notes

[2026-12-13T00:25:44Z · sase-1xe.7] TASK RESOLVED: sase-1j7 — Attachment lookups now use the registered project key. In a real managed workspace resolve_project_key(None) returns gh_sase-org__sase (was sase-org/sase) and discover_shared_store(None) returns the existing sase-org/sase--attachments-private store (was None). The raw owner/repo key, the display name and the canonical key all reach the same store. A key that matches no registered project raises AttachmentProjectKeyError, which push, path, open, publish, unpublish, purge, prune, note writes, sase bead doctor and sase doctor report as its own message. Because uploads now work from workspaces, queued uploads, background drains, bead-sync drains, secret-scan copies and hosted links use the stores of the project that queued them instead of the current directory, and a fork or namesake no longer resolves to another project. Regression tests: tests/test_bead/test_attachment_project_key.py (27 of the first 31 failed before the fix; 33 pass now).

[2026-12-13T00:25:52Z · sase-1xe.7] PROPOSED FOLLOW-UP: tests/turns/test_turns_substrate.py::test_shell_done_marker_writers_stamp_finished_at_through_shared_helper fails on master since f712a4c775 (sase-1xe.6) — that commit moved the done-marker writer from src/sase/monitor/reconcile.py to settlement_recovery.py, but _KNOWN_SHELL_DONE_WRITERS still lists reconcile.py. Reproduced identically on a clean f712a4c775 worktree. It is the only failure in sase tool run check for this phase (run e0827017d6a7de32ef37ddb7b072e856).

[2026-12-13T00:25:59Z · sase-1xe.7] PROPOSED FOLLOW-UP: CLI note attachments that are all public never upload when a public store is reachable — pre_write_upload returns placement "public", but cli_attach.py, cli_crud_lifecycle.py, cli_crud_update.py and cli_crud_evidence.py only queue ("git", "large", "mixed", "public_pending"). The TUI set _QUEUEABLE_PLACEMENTS includes "public". Verified: sase bead note -W -y leaves the public remote empty and the outbox empty with no warning. Independent of the project key, so primary checkouts have it too. Not fixed here because it turns on irreversible publication and deserves its own decision.

[2026-12-13T00:26:06Z · sase-1xe.7] PROPOSED FOLLOW-UP: some attachment paths still use the current directory project for a bead owned by another project — fetch._build_fetch_context reads through the current checkout stores, so cold reads of another project bead stay unavailable; role_disabled and _configured_remote_for_role read the current checkout sidecar config; secret_scan._narrow_note_descriptors edits the current project notes; and sase bead attachment push <other-project-id> calls promote_local_only, which scans the current project beads and can copy their local-only bytes into the other project private store. Found by reading the code while fixing sase-1j7; all predate it.

[2026-12-13T00:26:14Z · sase-1xe.7] Verified: discover_shared_store(None) finds the existing private store from a managed workspace; an unregistered key gets its own error. 33 new regression tests pass, covering public and private cold-cache reads, upload discovery, canonical, alias and raw keys, an unknown project, and private bytes reaching only the private store. sase tool run check: all lint, type and docs gates pass; 65320 tests pass and 1 fails, tests/turns/test_turns_substrate.py done-writer list, which reproduces on the clean base tree and is recorded as a proposed follow-up.

## Dependencies

- **Depends on:** [sase-1xe.6](sase-1xe.6.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [sase-1xe.8](sase-1xe.8.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xe.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.7/README.md) | [sase-1xe.7](sase-1xe.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`38f74f2`](https://github.com/sase-org/sase/commit/38f74f2e599d37b608bd185f17cff2b8077c7f36) | fix(bead-attachments): find attachment stores from managed workspaces | [sase-1xe.7](sase-1xe.7.md) | 2026-12-12 19:27:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xe.7][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.7/README.md

<!-- sase:referenced-by:end -->
