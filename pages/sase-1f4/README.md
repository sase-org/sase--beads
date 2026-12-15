# Bead: sase-1f4 — Record the imported git source revision on tui\_startup rows without a subprocess

[Bead Pages](../README.md) / sase-1f4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ez.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ez.land.md) · **Size:** small
**Created:** 2026-10-02 22:37:18 EDT · **Closed:** 2026-10-20 15:18:00 EDT

## Description

\## Feature proposal

Add a `source_revision` field to `tui_startup.jsonl` records (`src/sase/ace/tui/actions/_startup_telemetry.py`, next to `sase_version` from `_cheap_sase_version()`). It should identify the git commit of the editable checkout the TUI process imported.

Do it without a subprocess. Read `<checkout>/.git/HEAD` and resolve the ref through `.git/<ref>` or `packed-refs`, following a `.git` file for worktrees. Capture the value once at import or construction time, so it reflects the imported snapshot rather than the checkout's current HEAD (tui_perf.md rule 15), and record `null` for non-git installs. Optionally add it to `tui_memory_heartbeat` rows too, so `tools/tui_freeze_report` can label each `app_instance_id` with its code revision.


Proposed by sase-1ez.1 (gc-telemetry, note #1). Epic sase-1ez's plan made this optional ("if it is cheap"). The phase only considered a `git` subprocess, rejected it as non-cheap on the startup path, and recorded `sase_version` instead. Per-instance identity, the thing the epic needed, is already covered by `app_instance_id`. Identifying which code an editable-install TUI imported is a separate observability improvement for later acceptance forensics.

## Notes

[2026-10-20T19:18:00Z · sase-1nf.12] Startup tui_startup.jsonl rows now carry source_revision from a subprocess-free .git/HEAD reader (loose ref, packed-refs, detached, worktree gitdir, commondir); captured once at import via imported_source_revision(); non-git installs record null. Covered by tests/ace/tui/util/test_imported_revision.py and test_startup_telemetry; sase tool run check fa0dbd8c2ef41d91c90c9d481e6d41b3 passed.

## Lineage

```mermaid
flowchart TD
    n0["sase-1f4: Record the imported git source revision on tui_startup rows without a subprocess [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1nf.12][1] | Need original sase-1f4 scope this phase closes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.12/README.md

<!-- sase:referenced-by:end -->
