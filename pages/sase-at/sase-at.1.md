# Bead: sase-at.1 — ViewReport action contract and report loader

[Bead Pages](../README.md) / [sase-at](README.md) / sase-at.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-at.1` · **Size:** medium
**Created:** 2026-07-29 10:54:59 EDT · **Closed:** 2026-07-29 11:51:24 EDT
**Plan:** [202607/notification\_release\_report.md](https://github.com/sase-org/sase--plans/blob/main/202607/notification_release_report.md)

## Description

contract: add the generic notification report contract, the fail-closed loader that resolves a live report file or an inline snapshot, ViewReport registration in the badge/icon/toast tables, and the fix that stops action-less notifications from raising an unsupported-action warning.

## Dependencies

- **Blocks:** [sase-at.2](sase-at.2.md) ✓ · ⧖ 2026-07-29
- **Blocks:** [sase-at.3](sase-at.3.md) ✓ · ⧖ 2026-07-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-at.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-at.1/README.md) | [sase-at.1](sase-at.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`73cc28b`](https://github.com/sase-org/sase/commit/73cc28b7c5e6df26486971d62e2a4ac55debcf26) | feat(notifications): add generic report action contract | [sase-at.1](sase-at.1.md) | 2026-07-29 11:13:58 EDT |
