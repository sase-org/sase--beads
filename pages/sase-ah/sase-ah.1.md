# Bead: sase-ah.1 — Resolve the publication project from the committed repository path

[Bead Pages](../README.md) / [sase-ah](README.md) / sase-ah.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-ah.1` · **Size:** medium
**Created:** 2026-07-28 14:19:14 EDT · **Closed:** 2026-07-28 15:51:11 EDT
**Plan:** [202607/agent\_publication\_reliability.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_publication_reliability.md)

## Description

target-resolution: resolve the post-commit publication target by matching the commit's repository path against the repo inventory (including workspace clones) so sidecar and linked-repo commits publish to the host project, and stop the auxiliary publication step from failing a commit that already landed.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ah.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ah.1/README.md) | [sase-ah.1](sase-ah.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4fc555d`](https://github.com/sase-org/sase/commit/4fc555db0a6b86ccd1f5437c49fdfa668495e169) | fix(commit): resolve publication targets by repository path (sase-ah.1) | [sase-ah.1](sase-ah.1.md) | 2026-07-28 14:38:03 EDT |
