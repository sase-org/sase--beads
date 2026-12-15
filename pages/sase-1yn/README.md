# Bead: sase-1yn — Give UTC timestamps, file hashing, and run\_git one shared home each

[Bead Pages](../README.md) / sase-1yn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6p.plan--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6p.plan.md) · **Size:** large
**Created:** 2026-12-14 18:42:10 EST

## Description

Follow-up from the path-containment cleanup. The three parts are independent, so the plan may split them.

When this family lands, add its retired names to `RETIRED_NAMES` in `tools/check_shared_utilities`, so new copies fail `just lint`. Reserve a name only if no legitimate helper shares it; otherwise match the function shape.

Background, counts, and proposed homes: research:202612/thirteen_is_relative_to_helpers/thirteen_is_relative_to_helpers__final.md, Part 3. The counts marked "report" come from it at sase e563d84c4a.

---

\## Feature proposal

Give three families of copied host helpers one shared home each:

1. **UTC timestamps.** `core/time.py` has no UTC API, so `src/` has at least 24 "UTC now" helpers (report: 34-40, in five or more formats) and 31 parsers. Add the UTC helpers there. Some parsers also read a time without a zone as UTC, for example `_sidecar_auto_sync_schedule.py:112` and `artifact_cli/trash.py:329`, while `core/time.py:parse_local` reads it as configured local time. Check whether a stored value can really lack a zone before changing any of them; that was not checked.
2. **File hashing.** The report counts 4 chunked sha256-file helpers and 22 one-line digests. Keep `notification_gates/durability.py`, which refuses to follow a final symlink on purpose, out of any generic opener.
3. **`run_git` wrappers.** `src/` has 30 functions named `run_git` or `_run_git`. Eleven never mention a timeout, so a stuck git can hang the caller: `bead/conflict_resolver_git.py`, `main/_init_chezmoi_deploy.py`, `main/init_memory/project_deploy.py`, `main/init_workspace_handler.py`, `post_write_operations.py`, `workflows/commit/rebase_gate_coordinator.py`, `workspace_provider/_git_objects_git.py`, `workspace_provider/plugins/bare_git_init.py`, `bare_git_submit.py`, `bare_git_workspace.py`, and `workspace_provider/reset_replay.py`. Share only the lowest-level runner and keep the domain wrappers thin. Some wrappers skip lock retry on purpose, because they only read.


The cleanup covered only path-containment helpers. These families have different semantics and callers, so each needs its own review.

## References

- research:202612/thirteen\_is\_relative\_to\_helpers/thirteen\_is\_relative\_to\_helpers\_\_final.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1yn: Give UTC timestamps, file hashing, and run_git one shared home each [ready]"]
```
