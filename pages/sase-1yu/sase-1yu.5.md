# Bead: sase-1yu.5 — Notification, bead note, receipt line, and CLI status text

[Bead Pages](../README.md) / [sase-1yu](README.md) / sase-1yu.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6w.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6w.plan.md) · **Assignee:** `sase-1yu.5` · **Size:** medium
**Created:** 2026-12-15 13:01:32 EST · **Closed:** 2026-12-15 18:11:02 EST
**Plan:** [202612/expected\_commit\_policy.md](https://github.com/sase-org/sase--plans/blob/main/202612/expected_commit_policy.md)

## Description

notify-and-records: notify on loud statuses, note the assigned bead, and add a commit-expectation line to the FINAL receipt, sase agent show, and sase final status.

## Notes

[2026-12-15T23:06:32Z · sase-1yu.5] HANDOFF (notify-and-records, for sase-1yu.4/.9): new sase.finalizers.commit_expectation_surfaces (commit_expectation_line/tone/json, the shared wording: "NO COMMIT (<kind>): <detail>", "NO COMMIT (unexplained): <cause>", "no commit (optional)", "met · N commits") and commit_expectation_publish (one loud-status notification, sender "commit-expectation", action JumpToAgent; one bead note per explained/unexplained assignment via the machine bead-store lane), deduped by a "published" block in the per-assignment ledger (claim_commit_expectation_publication). settlement gained commit_expectation_record_from_payload (use it with artifact_files_cache.read_json for cheap TUI reads) and latest_commit_expectation_record (follows the ledger to the settling turn). The sase-1yu.4 epic-symbol rows (CommitExpectationRecord, read_commit_expectation_record) were removed because these surfaces now consume both symbols. docs/reference/tui/agent-statuses.md sits exactly at the 6,000-word reference cap after the receipt sentence, so chip docs should go on the new docs/reference/agents/commit-expectation.md page.

[2026-12-15T23:06:45Z · sase-1yu.5] PROPOSED FOLLOW-UP: add -j/--json to sase agent show — the phase asked for a commit-expectation line in "the text and JSON output of sase agent show", but sase agent show has no JSON mode at all; this phase added the text line only (sase final status got both text and a top-level commit_expectation JSON block).

[2026-12-15T23:06:54Z · sase-1yu.5] PROPOSED FOLLOW-UP: supersede a stale NO COMMIT bead note when a later turn of the same assignment re-settles met — publication is at-most-once per assignment, so a stopped monitor that settles unexplained and is later resumed into a commit leaves the earlier "NO COMMIT (unexplained)" note standing; consider appending one superseding note (or skipping the note until no further turn can resume the chain).

[2026-12-15T23:07:00Z · sase-1yu.5] PROPOSED FOLLOW-UP: none new for the check flake — sase tool run check 6e3bca65 failed only tests/ace/tui/test_countdown_tick_gc.py::test_countdown_tick_repaint_leaves_no_strip_or_fifocache_garbage under the escalated full lane (66287 passed); it passes isolated on this tree and is already tracked by ready flake task sase-1vx.

[2026-12-15T23:07:19Z · sase-1yu.5] VERIFIED (notify-and-records): behind expected_commit_policy, settlement now publishes each non-pending outcome once per assignment — loud statuses (blocked/incomplete/unexplained) send one "commit-expectation" notification (JumpToAgent); explained/unexplained outcomes append one "NO COMMIT (<kind>): <detail> (agent <name>)" note to the assigned bead through the machine bead-store lane (new commit_commit_expectation_note); claims live in the assignment ledger "published" block, so replays, retries, and re-settled turns never repeat. Surfaces: ⊛ FINAL receipt line (amber ⚠ loud, dim ○ neutral, nothing for met/pending/unstamped; read via the stat-keyed artifact-file cache), "Commit expectation:" line in sase agent show, COMMIT EXPECTATION line plus top-level commit_expectation JSON block in sase final status (newest settlement via the ledger). Docs: new reference/agents/commit-expectation.md (incl. sase var list --key NO_COMMIT_REASON), receipt sentence in agent-statuses.md (kept at the 6,000-word cap), sase final status help. Tests: tests/test_commit_expectation_publish.py, tests/test_commit_expectation_surfaces.py, tests/ace/tui/widgets/test_commit_expectation_receipt.py (both flag states). sase tool run check 6e3bca65: every lint/docs/validation stage green; 66287 tests passed, 1 failure = known full-lane flake sase-1vx (passes isolated). Close routed through the host commit (bead_action close).

[2026-12-15T23:11:02Z · sase-1yu.5] Closed by explicit `sase stitch create -B close` after create_commit landed 752223b858 ("feat(finalizers): surface settled commit expectations on every surface"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-1yu.5` if more work remains.

## Dependencies

- **Depends on:** [sase-1yu.3](sase-1yu.3.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yu.9](sase-1yu.9.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yu.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.5/README.md) | [sase-1yu.5](sase-1yu.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`752223b`](https://github.com/sase-org/sase/commit/752223b858b505cebd93f3d171fd2536a86e51d8) | feat(finalizers): surface settled commit expectations on every surface | [sase-1yu.5](sase-1yu.5.md) | 2026-12-15 18:09:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yu.3][1] | Check whether dependent phases are running concurrently and what record shape they expect | 1 |
| read-by | [agent:sase-1yu.5][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yu.9][3] | Check sibling phase notes for acceptance-phase handoffs | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.9/README.md

<!-- sase:referenced-by:end -->
