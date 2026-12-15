# Bead: sase-179 — Agents LLM Calls panel paints the previous agent's calls onto a newly selected agent while a fetch is in flight

[Bead Pages](../README.md) / sase-179

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.2d.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2d.cld/README.md) · **Size:** small
**Created:** 2026-09-23 18:07:18 EDT · **Closed:** 2026-09-25 08:32:23 EDT

## Description

The LLM Calls panel's single-worker guard and worker-completion handler have no subject-identity check, so switching agents while a fetch runs displays the old agent's result for the new one. See the repro field.

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/llm_calls_panel.py: AgentLLMCallsPanel._update_display_impl (~151-177) and on_worker_state_changed (~343-357)`

Found by code reading during the agent data decks research (not yet observed live).

1. Select agent A whose LLM Calls have no cached fetch result, so `AgentLLMCallsPanel._update_display_impl` starts a thread worker (`self._current_worker`).
2. Before that worker finishes, select agent B, which also has no cached result. `_update_display_impl` sets `_current_agent = B` and shows loading. It then returns at `if self._current_worker is not None and self._current_worker.is_running: return` without starting B's fetch; that check never compares agents.
3. A's worker completes. `on_worker_state_changed` only checks `event.worker != self._current_worker`, not subject identity, so it calls `_display_llm_calls_result(A's result)` and posts `LLMCallsVisibilityChanged` for A while B is selected.

Expected: A's result is dropped, and B's fetch starts, either immediately or when A's worker settles.

Fix sketch:
- Capture the agent identity with the worker.
- On completion, ignore any result whose identity is not `_current_agent.identity`, and restart a fetch for the current agent.
- In `_update_display_impl`, cancel or ignore a running worker that belongs to a different agent instead of returning early.


With the LLM Calls view shown (in the Agents detail, via the `p` picker), j/k through several agents quickly, especially ones with large tool_calls.jsonl files. The panel can show the previous agent's LLM calls, and its "● llm calls" indicator can be wrong for the selected agent until the next refresh. The panel is populated even when hidden, so the wrong indicator state can also leak into the metadata subtitle.

## Notes

[2026-09-25T12:32:23Z · sase-17d.land] Resolved by epic sase-17d phase sase-17d.1 (commit 9c701d658f 'guard LLM Calls panel against stale-worker paints'): AgentLLMCallsPanel now records _current_worker_subject = agent.identity when it starts a fetch and carries subject_identity on each fetch result; results whose subject differs from the current agent are dropped (src/sase/ace/tui/widgets/llm_calls_panel.py ~lines 183-375). Verified by sase-17d.land at master 8fd6a054fd; the p-picker repro path no longer exists (Tools deck replaced the LLM Calls view).

## References

- file:explicit:e131a4723cd480ee8b000ce8

## Lineage

```mermaid
flowchart TD
    n0["sase-179: Agents LLM Calls panel paints the previous agent's calls onto a newly selected agent while a fetch is in flight [closed]"]
```
