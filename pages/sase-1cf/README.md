# Bead: sase-1cf — add\_or\_update\_prompt drops a failed prompt-history save silently (no log at error level, no toast)

[Bead Pages](../README.md) / sase-1cf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ca.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ca.land.md) · **Size:** small
**Created:** 2026-09-28 19:18:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1h2][1] | Same add_or_update_prompt write path in sase.history; a fix touching the prompt_store/mutations split may collide |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1h2/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/history/prompt_store_mutations.py:add_or_update_prompt`

`src/sase/history/prompt_store_mutations.py::add_or_update_prompt` calls `_apply_prompt_mutations(mutations, current_timestamp)` and discards its `bool` result. `_apply_prompt_mutations` returns `False` when `store.save_shard(...)` fails: `save_shard` in `src/sase/history/prompt_store.py` catches the write error and returns `False`. No caller logs or toasts that failure. Callers include `_prompt_bar_mount.py:171` (cancelled drafts), `launch_cwd_single.py:137`, and `launch_cwd_fanout.py:86/251`.

Repro (code-level): make the prompt-history shard dir unwritable (for example `chmod -w ~/.sase/prompt_history/<shard dir>` in a sandboxed SASE_HOME), then launch or cancel a prompt from ACE. `add_or_update_prompt` returns normally and nothing is recorded, logged at error level, or shown to the user.

Fix direction (listed in the approved sase-1ca plan's follow-up candidates as "error toasts when a prompt-history save returns False"): return the save result, or raise, from `add_or_update_prompt`, then have TUI callers toast an error and log it through the `sase` logger.


A prompt the user submitted or cancelled can silently fail to reach prompt history, the last-resort recovery surface for prompts that were never stashed. The user finds out only when the prompt is missing later.

## Lineage

```mermaid
flowchart TD
    n0["sase-1cf: add_or_update_prompt drops a failed prompt-history save silently (no log at error level, no toast) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->
