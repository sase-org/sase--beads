# Bead: sase-di — Prevent file-hint markers inside HTTP URLs

[Bead Pages](../README.md) / sase-di

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-d9.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-d9.land/README.md) · **Assignee:** `sase-di`
**Created:** 2026-08-01 11:36:06 EDT · **Closed:** 2026-08-05 15:27:20 EDT

## Description

Proposed by sase-d9.7 while landing epic sase-d9. The shared FILE_PATH_RE/file-hint appender treats a path-like suffix inside an http(s) URL as a file path. Reproduced on current master: https://github.com/sase-org/sase--beads/blob/main/pages/sase-d9/README.md renders with a numbered marker between sase- and org and maps to a fabricated workspace-relative target. Update the shared detection/annotation path to skip tokens contained in HTTP(S) URLs and add agent, family, and clan regression coverage while preserving genuine file-path hints.

## Lineage

```mermaid
flowchart TD
    n0["sase-di: Prevent file-hint markers inside HTTP URLs [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-di](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-di/README.md) | [sase-di](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3f5f64b`](https://github.com/sase-org/sase/commit/3f5f64b0f587d851c5fd0d873ed7a46f424bdb0e) | fix(tui): ignore file hints inside HTTP URLs | [sase-di](README.md) | 2026-08-01 11:59:54 EDT |
