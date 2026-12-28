# Bead: sase-26l — Alias override test name says the launch override wins, but it asserts that the temporary override wins

[Bead Pages](../README.md) / sase-26l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-262.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-262.1.land/README.md) · **Size:** small
**Created:** 2026-12-28 04:20:00 EST

## Description

Proposed by phase `sase-262.1.8` (note 1) and confirmed while landing epic `sase-262.1`. The test is from August (2fcca46eb3), so the epic did not cause it.

`test_launch_default_setting_override_beats_machine_temporary_override` in `tests/llm_provider/test_alias_override_resolution.py` checks the opposite of its name. It sets a temporary override to `codex/o3` and a launch override of the default-model setting to `claude/sonnet`, then asserts that the result is `codex/o3`. So the temporary override wins.

The assertion matches the resolver and the docs. Only the name is wrong, and it misled the phase that was documenting who wins.

**Suggested fix.** Rename the test to say that the temporary default setting wins. Add the case nobody covers: with a temporary default setting active, a `large=` keyword has no effect on a launch that names no model, because the setting wins before `@large` is reached.

---

\## Bug

- **Location:** `tests/llm_provider/test_alias_override_resolution.py::test_launch_default_setting_override_beats_machine_temporary_override`

Read the test. The launch override is claude/sonnet, the temporary override is codex/o3, and the expected result is codex/o3.

## Lineage

```mermaid
flowchart TD
    n0["sase-26l: Alias override test name says the launch override wins, but it asserts that the temporary override wins [open]"]
```
