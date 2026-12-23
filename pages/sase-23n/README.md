# Bead: sase-23n — sase pipe --name accepts an already-taken session member name and fails only at adoption

[Bead Pages](../README.md) / sase-23n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-23m.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.research.sase-23m.final/README.md) · **Size:** small
**Created:** 2026-12-22 20:15:27 EST

## Description

`sase pipe --name TOKEN` stages successfully even when `<session>--TOKEN` already exists. The collision only surfaces when the host adopts the handoff, after the agent's turn has ended, so the agent can no longer pick another name.

Root cause: `_handle_pipe_after_guard` in `src/sase/main/pipe_handler.py` checks the token only with `_validate_pipe_name_token` (character set and reserved names). Availability is first checked at adoption, where `src/sase/axe/run_agent_exec_pipe_staged.py` calls `resolve_agent_session_attach_plan`, which raises `AgentSessionAttachError(reason="name_taken")`.

Suggested fix: resolve `<session>--TOKEN` availability before staging and fail with the taken name plus a free alternative (or advice to omit `--name`). Keep the adoption check as the final guard, because a name can still be taken between staging and adoption.

Found while researching the `#grill` macro (sase-23m). All five recorded `#grill` runs used `--name review`. Plan feedback rebuilds the next prompt from `state.original_prompt`, which survives the pipe, so a grilled plan that gets feedback can ask for `--name review` a second time.

---

\## Bug

- **Location:** `src/sase/main/pipe_handler.py: _handle_pipe_after_guard / _validate_pipe_name_token`

Read-only: resolve_agent_session_attach_plan(AgentSessionAttachDirective(parent='kg', suffix='--review'), project_name='gh_bobs-org__bob-cli') raises AgentSessionAttachError name_taken because kg--review exists, while _validate_pipe_name_token('review'), the only name check made at staging, accepts it.

A second handoff with the same name in one session is held after the turn ends instead of starting its successor. The held end state was read from code, not triggered live.

## Lineage

```mermaid
flowchart TD
    n0["sase-23n: sase pipe --name accepts an already-taken session member name and fails only at adoption [open]"]
```
