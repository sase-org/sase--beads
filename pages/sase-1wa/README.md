# Bead: sase-1wa — Recorded reasoning\_effort for no-effort providers (agy, qwen) is an unhonored default: detail shows '@ xhigh' and TUI restart emits an effort agy rejects

[Bead Pages](../README.md) / sase-1wa

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.79.cld` · **Size:** medium
**Created:** 2026-12-01 18:18:34 EST · **Closed:** 2026-12-02 10:35:05 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1st][1] | sase-1st's per-model agy effort capability maps are the primitive this fix needs; agy effort passthrough changes what 'honored' means |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1st/README.md

<!-- sase:links:end -->

## Description

\## What is wrong

For providers with no reasoning-effort mechanism (`agy` and `qwen` pass `supported={}` to
`effort_cli_args`), a config-default effort is "logged and skipped" at invoke time, yet
launch metadata still records it as `agent_meta.reasoning_effort`. Readers then treat the
recorded value as the effective effort:

1. **Display lies.** `sase.llm_provider.model_label.model_value_text` (agent detail panel,
   `sase agent show`) renders `AGY(gemini-3.8-flash-high) @ xhigh`, although the run used the
   slug's baked-in `high` and the size-alias decision (`decisions:size-alias-effort-ladder`)
   says agy carries no `@effort` suffix.
2. **Restart can fail.** `sase.ace.tui.models.artifact_files._restart_model_directive` turns the
   recorded value into `%model:agy/gemini-3.8-flash-high@xhigh` for prompts without a model
   directive. A directive effort is explicit, and `effort_cli_args(..., explicit=True,
   supported={})` raises `LLMInvocationError: Antigravity (agy) does not support
   reasoning-effort level 'xhigh'`.

\## Evidence (apollo, master 650adbf3db)

- Scan of the 9,894 newest ace-run records: every agy record (201 gemini-3.8-flash-high,
  59 gemini-4-neon-xhigh, 39 gemini-4-hydrogen-xhigh) has `reasoning_effort = "xhigh"`.
- `_restart_model_directive(SimpleNamespace(model='gemini-3.8-flash-high', llm_provider='agy', reasoning_effort='xhigh'))`
  returns `%model:agy/gemini-3.8-flash-high@xhigh`.
- `effort_cli_args(LLMInvocationOptions(reasoning_effort='xhigh', explicit=True), provider_label='Antigravity (agy)', supported={})`
  raises `LLMInvocationError`.

The end-to-end restart failure was not exercised (it needs a live agy launch); the three
links above were each reproduced.

\## Root cause and likely fix

The writer records the *resolved requested* effort without consulting the provider's
supported levels, and there is no registry-level capability readers could consult. Expose
each provider's honored effort levels (the keys of its existing `_EFFORT_CLI_ARGS` map) via
provider metadata. Then either record only honored effort (keep the request as a separate
audit field) or have readers suppress unhonored effort. Restart must never emit an effort the
provider cannot honor. Coordinate with sase-1st, which plans per-model agy effort capability
maps. Found while researching a model column for the capacity inspector
(`research:202612/capacity_inspector_model_column__cld.md`), which needs the same truth rule.

---

\## Bug

- **Location:** `src/sase/llm_provider/model_label.py:model_value_text; src/sase/ace/tui/models/artifact_files.py:_restart_model_directive; launch meta reasoning_effort writer`

_restart_model_directive(SimpleNamespace(model='gemini-3.8-flash-high', llm_provider='agy', reasoning_effort='xhigh')) -> '%model:agy/gemini-3.8-flash-high@xhigh'; effort_cli_args(LLMInvocationOptions('xhigh', explicit=True), provider_label='Antigravity (agy)', supported={}) raises LLMInvocationError.

Agent detail/sase agent show misreport agy effort; TUI restart of an agy agent whose prompt has no %model directive can fail at invoke with LLMInvocationError.

## Notes

[2026-12-02T15:35:05Z · sase-1wd.land] Verified the sase-1wd.1 implementation in 65e1d742a0 and current 9c3ca52d9b: every built-in declares honoured effort, unknown capabilities fail open, model_value_text suppresses agy/qwen effort, and restart directives omit unsupported effort. Focused capability, metadata display, and restart tests passed as part of 106 passing landing tests (6.64s). No writer migration is needed under the approved reader-side policy.

## Lineage

```mermaid
flowchart TD
    n0["sase-1wa: Recorded reasoning_effort for no-effort providers (agy, qwen) is an unhonored default: detail shows '@ xhigh' and TUI restart emits an effort agy rejects [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.79.final][1] | Verify the bugs cld filed during capacity-model research exist before citing them in the consolidated report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.79.final/README.md

<!-- sase:referenced-by:end -->
