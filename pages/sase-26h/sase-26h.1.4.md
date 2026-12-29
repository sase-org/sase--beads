# Bead: sase-26h.1.4 — Task types and the sase standing command

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.4` · **Size:** medium
**Created:** 2026-12-27 23:42:09 EST · **Closed:** 2026-12-28 12:31:02 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Previously Closed

> ↺ Closed 2026-12-28T08:29:35Z · done
>
> (none)
>
> Reopened 2026-12-28T15:00:23Z by `sase bead open`

## Description

beads-cli: add the standing and run task types, sase standing list, new, pause and resume, folded runs in bead output, the reference page, and the sase memory edits.

## Notes

[2026-12-28T06:56:22Z · sase-26h.1.4] PROPOSED FOLLOW-UP: Already tracked by sase-22r — tests/core/test_disk_footprint_inventory.py fails identically at lines 227, 396 and 575 in this workspace and a clean archive of 763fc926e3. The host Git mirror cache inflates 140 bytes to 5307957388 and hides two unattributed rows. All 15 tests pass with an isolated XDG_CACHE_HOME.

[2026-12-28T08:29:35Z · sase-26h.1.4] Implemented the standing and run types, human-only standing controls, local scheduler inventory, bounded run history, folded lists and sweep exclusions. ChopConfig now carries standing through project expansion. Verified 414 focused tests including nine real-store standing cases, agent refusals and an active run older than the newest 20 requests. Check 1413cc9df88135778855382775edd8f1 ran the full test suite with 72,394 passed, 21 skipped and only the three known sase-22r disk inventory failures reproduced on clean 763fc926e3 and recorded above. Regenerated both docs indexes after the formatting failure and passed fmt-docs-check, docs-gen-check, fmt-md-check, docs-lint and docs-check on rerun. No epic symbols remain.

[2026-12-28T14:58:20Z · sase-26h.1.4] CLOSED-BEAD LAUNCH: agent sase-26h.1.4 launched against this closed bead; status left closed.
Launch submitted 2026-12-28T14:56:36.920650Z; run 20261228095638.
Prior close: 2026-12-28T08:29:35Z · done.

[2026-12-28T17:31:02Z · sase-26h.1.4] The earlier implementation never landed: commit a0263937d9 existed only in recovery ref refs/sase/recovery/20261228T145800Z-master-3d21a9571c. Replayed it onto master b48b5960fc. Source is unchanged; only generated docs indexes, the footprint catalog and the CLI snapshot were regenerated. sase tool run check 31b592562b1e640de4a4a52657515ae5 passed, including the full suite, on cb5a3708e2. After moving to b48b5960fc, every lint, docs and validation stage passed again, plus 5130 affected tests (4 skipped). The full suite was not repeated on that base. Live sase standing ran with the installed plugins (0 open tasks), and pause was refused inside an agent. No epic symbols remain.

## Dependencies

- **Depends on:** [sase-26h.1.2](sase-26h.1.2.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-26h.1.5](sase-26h.1.5.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-26h.1.8](sase-26h.1.8.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.4/README.md) | [sase-26h.1.4](sase-26h.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d8dad2f`](https://github.com/sase-org/sase/commit/d8dad2f9969528c6d6ee53bc6765a8f5cff689c9) | feat(standing): manage standing tasks and display scheduled run history | [sase-26h.1.4](sase-26h.1.4.md) | 2026-12-28 12:32:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26h.1.4][1] | Check all notes for landing evidence | 2 |
| read-by | [agent:sase-26h.1.8][2] | Sibling phase handoff notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.8/README.md

<!-- sase:referenced-by:end -->
