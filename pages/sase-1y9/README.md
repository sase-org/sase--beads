# Bead: sase-1y9 — A prompt with two # workspace refs silently uses one and ignores the other

[Bead Pages](../README.md) / sase-1y9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** medium
**Created:** 2026-12-14 09:59:04 EST

## Description

Listed as a follow-up in the sase-1xx plan; confirmed by the land agent on 370040eb26.

Epic sase-1xx kept prompts with only `#` refs as they were on purpose. The code tries each workflow's pattern in turn, so it is not even the first ref that wins: in `#git:home #gh:bob-cli do x` the `#gh:` ref is used. Raise the one-target error for two different `#` refs beside each other at the start of a prompt. Decide whether `#gh:a #gh:b` should instead mean one agent per project, like `+a +b`.

---

\## Bug

- **Location:** `src/sase/agent/multi_prompt_vcs.py extract_vcs_ref; sase-core project_tag/check.rs`

`plan_launch_slots('#gh:bob-cli #gh:sase do x')` gives one agent in bob-cli and no error.

The second project is silently skipped.

## Lineage

```mermaid
flowchart TD
    n0["sase-1y9: A prompt with two # workspace refs silently uses one and ignores the other [ready]"]
```
