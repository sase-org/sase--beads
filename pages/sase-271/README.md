# Bead: sase-271 — A prepared completion that hits a rebase conflict reports an internal error instead of the conflict

[Bead Pages](../README.md) / sase-271

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.8.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.land/README.md) · **Size:** medium
**Created:** 2026-12-28 21:42:43 EST

## Description

A verify monitor can carry a prepared completion, so that the host commits after a passing check without another model turn. If master moved and the rebase conflicts, `sase stitch create` returns `EXIT_CODE_CONFLICT`. The commit finalizer then calls `resolve_commit_conflict`, which asks the provider for a repair turn. In this mode the provider is `_NoModelProvider`, which only raises.

The recovery agent therefore gets "no-model host completion must not invoke a provider" as the reason, which does not name the conflict or the file. The phase that hit this also reported that the rebase was still in progress in the workspace.

`controller_run` and `controller_cycle` know about `no_model`, but `commit_dispatch.py` is not told.

Suggested fix: pass the mode down. On a conflict without a model, stop with a typed reason such as `commit_conflict` that names the repository and the conflicted files, and define whether the rebase is aborted or kept for the recovery agent. Add a test with a real conflict.

Reported by sase-252.1.8.1.6 (note 3). It hit a one-line conflict in `src/sase/footprint/catalog.jsonl` against ca13106c9f after monitor kznze7 passed. I confirmed the call path in the code while landing sase-252.1.8.1, but did not reproduce the conflict myself.

---

\## Bug

- **Location:** `src/sase/finalizers/commit_dispatch.py (call to resolve_commit_conflict); src/sase/monitor/host_completion_execute.py::_NoModelProvider`

Start a verify monitor with a prepared completion. While it runs, push a commit to master that conflicts with the prepared change. When the check passes, the host commit fails with 'no-model host completion must not invoke a provider'.

The recovery agent is not told that there is a conflict or where, and may find a rebase in progress. No work is lost.

## Lineage

```mermaid
flowchart TD
    n0["sase-271: A prepared completion that hits a rebase conflict reports an internal error instead of the conflict [open]"]
```
