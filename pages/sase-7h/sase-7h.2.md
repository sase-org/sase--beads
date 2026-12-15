# Bead: sase-7h.2 — Group-aware prompt-input completion menu

[Bead Pages](../README.md) / [sase-7h](README.md) / sase-7h.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7h.2`
**Created:** 2026-07-19 12:50:51 EDT
**Plan:** [202607/agent\_group\_completion.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_group_completion.md)

## Description

'Group-aware prompt-input completion menu' section: add family/clan/tribe candidates with distinct, aligned completion rows to the ACE prompt input for %wait arguments and agent-typed xprompt arguments.

## Notes

[2026-07-19T17:22:43Z · bryanbugyi34@gmail.com] COMMIT: 24e2d424c

[2026-07-30T22:08:20Z · bryanbugyi34@gmail.com] [2026-07-19T17:20:23Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented kind-aware ACE prompt completion for tribes, newest-generation clans, families, and agents; added canonical matching, ordering, de-duplication, selected-value exclusion, aligned group rows, help/docs updates, unit coverage, and wait/fork PNG snapshots. Verification: fmt/Ruff/mypy/pyscripts/Symvision/toobig passed; 19,268 full-suite tests passed plus both new visual snapshots. Repository-wide commands retain unrelated pre-existing init-skills drift and agents_clan_panel_epic golden mismatch.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7h.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7h.2/README.md) | [sase-7h.2](sase-7h.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4d7c9aa`](https://github.com/sase-org/sase/commit/4d7c9aac3aa01947fe4e261c7cccbffa22614991) | feat(ace): add group-aware prompt target completion (sase-7h.2) | [sase-7h.2](sase-7h.2.md) | 2026-07-19 13:22:52 EDT |
