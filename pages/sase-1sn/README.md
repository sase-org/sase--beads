# Bead: sase-1sn — Structured prompt-step outputs, \_data, loop text, and step outputs still reach host $(cmd) in human-launched workflows

[Bead Pages](../README.md) / sase-1sn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1sb.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.land.md) · **Size:** large
**Created:** 2026-11-12 17:22:50 EST · **Closed:** 2026-11-19 15:36:59 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1sb.1][1] | sase-1sb.1 added the _raw/_response placeholder protection and the agent-authorship gate this task must extend without regressing prompt_part macro expansion |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sb/sase-1sb.1.md

<!-- sase:links:end -->

## Description

Discovered by sase-1sb.land on 2026-11-12 while verifying phase sase-1sb.1 (cmdsub-provenance) of epic sase-1sb. sase-1sb.1 did not cause this gap; its fix only partly covers the same class.

\## What is wrong

sase-1sb.1 (commit d0dc942c16) protects workflow model output from host-side `$(cmd)` execution only under the `_raw` and `_response` keys. `src/sase/macro/workflow_executor_utils.py::_wrap_model_output_values` replaces those values with placeholders, and `render_prompt_template` swaps each placeholder for a `wrap_disabled_region` block. Other context values derived from model output or untrusted repo state are interpolated into prompt templates as-is. For a human-launched workflow (`SASE_PROMPT_AUTHORSHIP=human`), `preprocess_prompt_late` (src/sase/llm_provider/preprocessing.py step 2) then runs `process_command_substitution` on them:

1. Prompt steps with an `output:` schema: `src/sase/macro/workflow_executor_steps_prompt.py` (~line 248) stores the parsed dict directly (`output = data`). No `_raw` key exists, so every structured field the model wrote (e.g. `{{ review.summary }}`) is unprotected.
2. `_data` (a non-dict structured response) is unprotected.
3. Loop `join: text` (`src/sase/macro/workflow_executor_loops.py` ~line 139) concatenates child `_raw` values into a plain string under the loop step's name.
4. bash/python step outputs that echo model text or agent-writable repo state. For example, `src/sase/macros/sync.yml` interpolates `{{ setup.branch_name }}` into its prompt, and git branch names may contain `$(...)` without spaces.

\## Repro (side-effect free, run on master 2b53bb0c7f)

Render with `render_prompt_template`, apply `protect_disabled_regions` and `protect_fenced_blocks` exactly as `preprocess_prompt_late` does, then call `process_command_substitution`, using `$(echo EXECUTED_X)` as the payload. Results:
- `{{ review._raw }}` with `_raw` = `LGTM $(echo EXECUTED_RAW)`: not executed (protected).
- `{{ review.summary }}` (structured field): executed.
- `{{ review._data }}`: executed.
- `{{ loop_step }}` (joined text): executed.

\## Design constraints for the fix

- Do not wrap every step output in a disabled region. `src/sase/macros/with_q_and_a.yml` and `with_feedback.yml` interpolate `{{ render.combined }}` (python-step output holding the user's prompt) into a `prompt_part`, and macros in it must still expand.
- The current placeholder mechanism is fail-closed but breaks Jinja semantics on protected values. Inside prompt templates, `{% if "LGTM" in step._raw %}` sees the placeholder (always false), and transforming filters such as `| upper` emit a mangled placeholder. Extending placeholders to structured fields would break `{% if review.verdict == "approve" %}`-style prompt templates.
- One option consistent with the epic's `agent_cmdsub = provenance` decision: render prompt templates with real values, detect (for example via `jinja2.meta.find_undeclared_variables`) whether the template references any prior step output or `_response`, and run that step's late preprocessing with `agent_authored=True`. Thread this through every `render_prompt_template` caller (prompt prepare, parallel, embedded, embedded_expand, workflow_runner, mentor). Another option: perform command substitution on the authored template before interpolation, never on rendered data.
- Cover each channel above with marker-file or echo-substitution regressions, plus a test that a template using model output in a Jinja conditional still renders correctly.

---

\## Bug

- **Location:** `src/sase/macro/workflow_executor_utils.py::_wrap_model_output_values / render_prompt_template; src/sase/macro/workflow_executor_steps_prompt.py; src/sase/macro/workflow_executor_loops.py`

On master 2b53bb0c7f: `render_prompt_template("A: {{ review.summary }}", {"review": {"summary": "LGTM $(echo EXECUTED_FIELD)"}})`, then `protect_disabled_regions` / `protect_fenced_blocks` / `process_command_substitution` as in `preprocess_prompt_late`. The output contains `LGTM EXECUTED_FIELD`, so the command ran. The same happens for `_data` and loop `join: text` values. Only `_raw` stays protected.


Security: text written by a model (or an agent-writable branch name) can run arbitrary host-side shell commands outside every permission gate whenever a human launches a workflow whose later prompt step interpolates it.

## Notes

[2026-11-19T20:36:59Z · sase-1tc.land] Fixed by epic sase-1tc phase sase-1tc.1 (child epic sase-1tc.1.1): efc66a420b, 81656950c6, 1e83f12981, 4b9513e3f4 plus sase-core 1191f9a6 (contained in pin cb76eb28). Authored $(cmd) now executes once at the source boundary before interpolation; structured output fields, _data, loop join text, branch-name step outputs, _raw and _response stay literal data while Jinja still sees typed values. Evidence (sase-1tc.1 note #2, sase-1tc.1.1 note #8): test_cmdsub_source_provenance 32 passed, test_workflow_routes_provenance 15, test_cmdsub_provenance_landing 7, focused macro suites 89. Lander sase-1tc.land re-read the source-boundary code at afb070580a; render_prompt_template callers unchanged since 4b9513e3f4 except the pure 226c12c4c8 split. A launch-time cwd side effect of efc66a420b is tracked as remaining work on epic sase-1tc, not on this bead.

## Lineage

```mermaid
flowchart TD
    n0["sase-1sn: Structured prompt-step outputs, _data, loop text, and step outputs still reach host $(cmd) in human-launched workflows [closed]"]
```
