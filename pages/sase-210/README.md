# Bead: sase-210 — bob-cli: guard Gmail and refs writers against #agent family adds and map agent\_request\_refused across apply\_plan consumers

[Bead Pages](../README.md) / sase-210

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** large
**Created:** 2026-12-19 09:01:26 EST

## Description

Consolidates three tightly coupled `dev-a` hardening follow-ups from phase sase-1yx.4.1.2 (forwarded on sase-1yx.4 notes #6, #7, #8) in `bob-cli`:
1. Gmail writers (`src/native/gmail/save.rs`, `link.rs`, `compose/mod.rs`, `compose/finalize.rs`) write subject/body text into vault Markdown without calling `agent_tags::refuse_added_for_agent` (prove escaping or guard them).
2. Refs writers (`highlights_ref` sync/create/meet/overwrite, `ref_tasks::insert`, and `ref_jobs/fallback.rs`, also reached by `gkeep` clip pre-pass) write external titles/annotations unguarded outside capture's `batch_text_files` check; guard direct writes and refuse at capture time for text a queued ref job will write.
3. Five `apply_plan` consumers (`task merge`, `task relate`, `randomize`, `collect_done`, `ref reparent`) currently report `ReasonCode::AgentRequestRefused` under generic codes such as `guarded_write_failed`; map it to `agent_request_refused` as `task move` and `task restore` do.

---

\## Bug

- **Location:** `bob-cli src/native/gmail/{save,link,compose/mod,compose/finalize}.rs, src/native/highlights_ref/, ref_tasks::insert, ref_jobs/fallback.rs, and apply_plan consumers (task merge/relate, randomize, collect_done, ref reparent)`

Verify in bob-cli source: `grep -rn refuse_added_for_agent src/native/gmail/ src/native/highlights_ref/` returns zero matches, and `AgentRequestRefused` is only mapped to `agent_request_refused` in `src/native/task_move/command.rs`. Running an agent-signed Gmail/refs write containing `#agent` bypasses the refusal, and agent-signed task merge/relate/randomize/collect_done/ref reparent hide `agent_request_refused`.

Weakens the 'agents cannot request agents' invariant on Gmail and refs write paths and obscures structured refusal codes on five guarded task-edit commands.

## Lineage

```mermaid
flowchart TD
    n0["sase-210: bob-cli: guard Gmail and refs writers against #agent family adds and map agent_request_refused across apply_plan consumers [open]"]
```
