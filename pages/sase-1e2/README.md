# Bead: sase-1e2 — Codex web\_\_run searches and page opens inside code-mode exec never reach tool\_calls.jsonl

[Bead Pages](../README.md) / sase-1e2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.37.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.37.final/README.md) · **Size:** large
**Created:** 2026-10-01 14:04:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15o][1] | Sibling telemetry gap: agy tool-call extraction is off, so gem research is equally invisible |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15o/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/llm_provider/_tool_call_codex.py (_normalize_codex_tool_call_event handles command_execution/file_change/function_call/named tools; nothing maps codex web__run calls nested in the code-mode exec custom tool)`

1. Find a codex researcher run that cited web sources, e.g. research.37.cdx
   (`~/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202610/01/20261001130220/`).
2. Its `tool_calls.jsonl` holds 114 `Bash` records and no WebSearch/WebFetch records.
3. Its codex rollout log (`~/.codex/sessions/2026/10/01/rollout-2026-10-01T13-03-34-*.jsonl`)
   shows `custom_tool_call` items named `exec` whose code-mode input calls
   `tools.web__run({search_query: [...]})` and `tools.web__run({open: [{ref_id: "https://..."}]})`,
   and the outputs contain fetched page text (anthropic.com, arxiv.org, nature.com, aclanthology.org).
4. Across 2026-09/10 codex rollout logs, 15 of 35 identifiable cdx-researcher sessions (70 of 1,512
   sessions overall) used `web__run`; none of it reaches SASE's tool-call telemetry.


Codex web research is invisible to SASE telemetry, so tool-usage analysis is wrong: research.37.cld
concluded from tool_calls.jsonl that codex researchers "cannot search the web" (0 of 105 runs),
which is false. Any research-swarm quality/cost measurement (contribution ledgers, eval sets,
per-researcher web-usage stats) and the Agents-tab tool-call views undercount codex. Grok and
muse already map their `web_search` tools to WebSearch; codex is the odd one out (agy has its own
gap, sase-15o).

## References

- file:explicit:f294bdeb407fecf0e85534fa

## Lineage

```mermaid
flowchart TD
    n0["sase-1e2: Codex web__run searches and page opens inside code-mode exec never reach tool_calls.jsonl [ready]"]
```
