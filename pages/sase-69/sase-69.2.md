# Bead: sase-69.2 — Issue-tracker provider hooks and bug-link model

[Bead Pages](../README.md) / [sase-69](README.md) / sase-69.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-69.2`
**Created:** 2026-07-15 20:27:18 EDT
**Plan:** [202607/artifacts\_tab.md](https://github.com/sase-org/sase--plans/blob/main/202607/artifacts_tab.md)

## Description

Add optional issue CRUD hooks to the VCS provider plugin seam in this repo, an IssueWire model, capability detection, a fake in-memory issue provider for tests, and a bug-link helper that cross-references external bug ids with epic beads and ChangeSpec BUG tags.

## Notes

[2026-07-16T00:50:16Z · bryanbugyi34@gmail.com] COMMIT: 1ebec404e

[2026-07-30T21:55:49Z · bryanbugyi34@gmail.com] [2026-07-16T00:47:24Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented IssueWire and five optional tracker hooks with VCSPluginManager dispatch, structural capability detection, an in-memory pluggy issue provider, and pure bug-to-epic/ChangeSpec linking. Added focused tests; 164 provider/link regression tests pass. Repository-wide checks also exposed unrelated baseline failures: Symvision private imports in project_inventory_counts.py and five agent cleanup/scan tests (17,440 other full-suite tests passed).

## Dependencies

- **Blocks:** [sase-69.4](sase-69.4.md) ✓ · ⧖ 2026-07-15
- **Blocks:** [sase-69.5](sase-69.5.md) ✓ · ⧖ 2026-07-15
- **Blocks:** [sase-69.6](sase-69.6.md) ✓ · ⧖ 2026-07-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-69.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-69.2/README.md) | [sase-69.2](sase-69.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e5d2995`](https://github.com/sase-org/sase/commit/e5d29958205915ef9fb218fd12785861800804ad) | feat(vcs): add issue-tracker provider seam (sase-69.2) | [sase-69.2](sase-69.2.md) | 2026-07-15 20:50:20 EDT |
