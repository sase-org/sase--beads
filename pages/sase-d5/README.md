# Bead: sase-d5 — Stop full test suite from leaking opencode temp entry

[Bead Pages](../README.md) / sase-d5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-cc](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-cc/README.md) · **Assignee:** `sase-d5`
**Created:** 2026-08-01 08:14:15 EDT · **Closed:** 2026-08-01 10:53:19 EDT

## Description

While verifying sase-cc, the full just test run's system temp leakage guard reported one new unmanaged entry: /var/tmp/sase-45aeffea/opencode. Identify which test or code path creates the opencode directory outside pytest tmp_path/tmp_path_factory or get_sase_managed_tmpdir(), then route it through managed temporary storage so the suite leaves watched temp directories clean.

## Lineage

```mermaid
flowchart TD
    n0["sase-d5: Stop full test suite from leaking opencode temp entry [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-d5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-d5/README.md) | [sase-d5](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`fa0f427`](https://github.com/sase-org/sase/commit/fa0f427e73cf38a873a1882e4eb9e505089f1a34) | fix(agent-clis): isolate subprocess temporary files | [sase-d5](README.md) | 2026-08-01 09:04:54 EDT |
