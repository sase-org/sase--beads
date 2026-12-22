# Bead: sase-23h — sase plan propose can stall about 90 s on link-event persistence after moving the draft, so a tool timeout leaves nothing staged

[Bead Pages](../README.md) / sase-23h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23e](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23e/README.md) · **Size:** large
**Created:** 2026-12-22 16:06:31 EST

## Description

Found while diagnosing sase-23e. On apollo, run 20261222143129 (`research.bob-cli-13l.plan`), the first `sase plan propose` was killed by the provider's 2-minute tool timeout. The second took 9.0 s.

Timeline (UTC, 2026-12-22), from that run's tool_calls.jsonl, commit_results.json, and staging files:
- 20:17:02 `sase plan validate … && sase plan propose …` starts.
- 20:17:07 staging reservation written (pid 578551).
- 20:17:20 link event created (`created_at` in the committed event file).
- 20:18:49 and 20:18:53 the two "chore(artifact-links): persist link events" commits land (plans, then research).
- about 20:19:02 the command is killed. No staged record exists.
- 20:19:36 rerun; staged at 20:19:45. It had to reclaim the stale reservation.

So about 90 s passed between creating the link event and committing it. The cause is not known: no phase timing was recorded, so lock wait, fetch, and push cannot be told apart.

Why it matters: `handle_plan_propose_command` moves the draft into the plan archive, then publishes links, then writes the staged handoff. A kill during link publication leaves the draft gone from the workspace and nothing staged. This agent noticed and restored it. An agent that does not would end its turn with the plan never proposed.

Possible directions: write the staged handoff before link publication, or bound link publication and let the outbox finish it; and record phase timings either way.

---

\## Bug

- **Location:** `src/sase/main/plan_propose_handler.py: publish_plan_archive_links runs between archive_plan_draft and _write_staged_handoff`

Run sase plan propose while link-event persistence is slow (observed about 90 s on apollo), and kill it at 120 s: the draft is archived, a stale staging reservation remains, and no staged handoff exists.

A plan can be silently left unproposed when the provider's tool timeout is shorter than link publication.

## Lineage

```mermaid
flowchart TD
    n0["sase-23h: sase plan propose can stall about 90 s on link-event persistence after moving the draft, so a tool timeout leaves nothing staged [open]"]
```
