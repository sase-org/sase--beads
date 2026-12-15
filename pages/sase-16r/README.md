# Bead: sase-16r — Screenshot memory notes: document fix-tui-screenshots partial-success update contract (sase-169)

[Bead Pages](../README.md) / sase-16r

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-169.land` · **Size:** small
**Created:** 2026-09-22 21:27:47 EDT · **Closed:** 2026-09-26 08:10:22 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-12x][1] | Pending edit to the same tui_screenshot.md note (resvg dependency); coordinate edits |
| related | [bead:sase-16q][2] | Pending edit to the same lint_and_test.md note (different caveat); coordinate so edits do not collide |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-12x/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16q/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-169.5; routed by sase-169.land. lint_and_test.md (PNG Snapshot Tests) and tui_screenshot.md (Golden Maintenance) predate epic sase-169 and do not describe update mode's exit-0 partial status, WARNING block/skipped list, -n translation, lock waiting, or strict --check.

---

\## Memory update

- **Path:** `lint_and_test.md`

Proposed by phase bead sase-169.5 (PROPOSED FOLLOW-UP note #1) and routed by the sase-169 land agent. Epic sase-169 changed the `just fix-tui-screenshots` contract (commits 7f019258b, 716291a9f, 890058e80, 4be75a3d4). The epic plan deliberately left `sase/memory/` untouched because the user did not request memory changes, and it asked for this memory bead instead.

Update two sections:

1. `lint_and_test.md`, section "PNG Snapshot Tests".
2. `tui_screenshot.md`, section "Golden Maintenance".

Both sections should state:

- Update mode (`just fix-tui-screenshots`, `just update-visual-snapshots`, and the update stage of local `just check-full`) salvages per node and per golden. When it leaves goldens untouched (unrecovered failing nodes, unstable captures, concurrent edits, or stale removal skipped on incomplete evidence), it still exits 0, with status `partial`.
- After a `partial` run, agents must read the WARNING block, or the manifest's `skipped` list and `pruning_skipped_reason`. They must not treat the skipped goldens as current, and must not read `counts:` alone as "nothing to update".
- `-n N` / `--numprocesses N` after `--` is accepted and becomes the governed `SASE_PYTEST_WORKERS` request. `-n` inside `PYTEST_ADDOPTS` is still rejected.
- A second run in the same checkout waits for the maintenance lock (bounded, default 2 hours) instead of refusing at once.
- `--check` (`just test-visual`, CI's `visual-test` job) stays strict: it never writes and exits 1 on required drift.

Source of truth: `docs/development.md` (screenshot-maintenance paragraphs), the Justfile comments above `fix-tui-screenshots`, and `_HELP_EPILOG` in `tests/ace/tui/visual/_visual_maintenance_cli.py`.

## Notes

[2026-09-26T11:15:46Z · sase-1ae.1] Reconcile audit (epic sase-1ae, phase reconcile): audited correction — the partial-success update contract must be documented in BOTH sase/memory/lint_and_test.md (PNG Snapshot Tests) and sase/memory/tui_screenshot.md (Golden Maintenance): update-mode clean/applied/exit-0 partial, skipped goldens unchanged and not known-current, WARNING/manifest skipped and pruning_skipped_reason locations, -n N translation to governed SASE_PYTEST_WORKERS, rejection in PYTEST_ADDOPTS, bounded maintenance-lock wait, and strict nonwriting --check. Coordinate with the sase-12x edit to the same tui_screenshot.md note. See consolidated audit (research:202609/memory_bead_backlog_audit/memory_bead_backlog_audit.md, section A).

[2026-09-26T12:10:22Z · sase-1ae.2] Applied audit A1.3+A2.2: exit-0 clean/applied/partial, skipped goldens not known current, WARNING/manifest skipped+pruning_skipped_reason, -n to SASE_PYTEST_WORKERS, PYTEST_ADDOPTS rejection, bounded 2h lock wait, strict --check. Verified against Justfile:517,596,768 and tests/ace/tui/visual/_visual_maintenance_cli.py:79,168-268, _visual_maintenance_manifest.py, _visual_maintenance_lock.py. Regenerated via sase memory init; sase validate green.

## Lineage

```mermaid
flowchart TD
    n0["sase-16r: Screenshot memory notes: document fix-tui-screenshots partial-success update contract (sase-169) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.grk][1] | Audit remaining pending memory beads for valid update recommendations | 1 |
| read-by | [agent:research.d.mus][2] | Auditing open memory beads for valid memory update recommendations | 1 |
| read-by | [agent:sase-1ae.2][3] | reference phase needs task state | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ae.2/README.md

<!-- sase:referenced-by:end -->
