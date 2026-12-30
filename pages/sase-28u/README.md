# Bead: sase-28u — Clean up stray log folders under ~/.sase/projects and stop the commands that still create them

[Bead Pages](../README.md) / sase-28u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.land/README.md) · **Size:** medium
**Created:** 2026-12-30 05:47:26 EST

## Description

Requested by the reviewer decision `stray_logs = yes` on plan:202612/cross_project_memory_reads.md (epic sase-27k.1).

These folders under `~/.sase/projects/` are not enabled projects. They were created when an audited command took the project name from the current directory's name. Counts on athena, 2026-12-30:

| Folder | memory_reads rows | skill_uses rows | Has a .sase spec |
| --- | ---: | ---: | --- |
| bryan | 42 | 1 | no |
| bob | 3 | 3 | no |
| bob-mac-capture | 13 | 65 | yes |
| bob-plugins | 6 | 74 | yes |
| dotfiles | 7 | 46 | no |
| project | 0 | 0 | no |

Merge or archive the rows. Do not just delete them: they are the only audit record of those reads. Look at the two `.sase` specs before touching their folders. Other machines may have their own stray folders.

Do this part first, or the folders come back: epic sase-27k.1 changed only `sase memory read` to file rows under the project the agent was launched for. `skill_uses.jsonl` (`skills/use_log.py`), `artifact_reads.jsonl` (`artifact_read_log.py`) and `bead_views` (`bead/bead_views.py`) still use `project_memory_name(cwd)`. Reuse `resolve_launch_project_key` in `src/sase/agent/launch_project.py`. The readers of those logs, such as `ace/tui/skill_uses.py`, need the same change, with the old name kept as a fallback for older agents.

---

\## Feature proposal

Merge or archive the audit rows in the stray folders bryan, bob, bob-mac-capture, bob-plugins, dotfiles and project, after skill uses, artifact reads and bead views also file rows under the agent's launch project.

Epic sase-27k.1 changed memory reads only, and its plan leaves the cleanup of old rows to a separate reviewed task.

## Lineage

```mermaid
flowchart TD
    n0["sase-28u: Clean up stray log folders under ~/.sase/projects and stop the commands that still create them [open]"]
```
