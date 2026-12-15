# Bead: sase-6l.2 — LLM execution-provider override + fakey demo scenario

[Bead Pages](../README.md) / [sase-6l](README.md) / sase-6l.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6l.2`
**Created:** 2026-07-17 11:29:46 EDT
**Plan:** [202607/readme\_demo\_gif\_overhaul.md](https://github.com/sase-org/sase--plans/blob/main/202607/readme_demo_gif_overhaul.md)

## Description

See "Phase `override`": add a provider-agnostic SASE_LLM_EXEC_PROVIDER env knob at the invoke_agent provider-lookup choke point so launches execute under fakey while displaying the requested provider/model, record the executing provider in run artifacts, audit launch preflights, and add a bundled long-streaming fakey `demo` scenario with tests.

## Notes

[2026-07-17T16:21:12Z · bryanbugyi34@gmail.com] COMMIT: f19cb4320

[2026-07-30T22:02:19Z · bryanbugyi34@gmail.com] [2026-07-17T16:18:33Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented SASE_LLM_EXEC_PROVIDER dispatch at invoke_agent; preserved requested provider/model metadata; recorded exec_llm_provider in agent_meta.json and done.json; selected retry policy and invocation metrics by executing provider; added bundled @demo long-streaming fakey scenario; documented the env knob; added unit and real-subprocess e2e coverage. Verification: focused/adjacent 78-test suite passed; committed-plan validation passed; full suite reached 18,060 passed/7 skipped with only an unrelated load-sensitive TUI soak timeout, which passed in isolation; all just check format/lint/mypy/symvision/toobig stages passed, while SASE validation remains blocked by pre-existing missing generated sase_artifact files in the external chezmoi state.

## Dependencies

- **Blocks:** [sase-6l.4](sase-6l.4.md) ✓ · ⧖ 2026-07-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6l.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6l.2/README.md) | [sase-6l.2](sase-6l.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f8a8922`](https://github.com/sase-org/sase/commit/f8a892234fa7192492c9c7b3bf1247f49950ed3f) | feat(llm): support execution provider overrides (sase-6l.2) | [sase-6l.2](sase-6l.2.md) | 2026-07-17 12:21:15 EDT |
