# Bead: sase-1xn — Claude helper guard misses root-only sase commands behind shell keywords, global options, and unlisted launchers

[Bead Pages](../README.md) / sase-1xn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** small
**Created:** 2026-12-12 20:57:03 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1x5][1] | Command forms outside the wrapper list that fix covers. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1x5/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/llm_provider/_claude_helper_guard.py (_peel_wrappers, _match_denied_argv)`

Send a PreToolUse payload with an agent_id and one of these commands; all are allowed on master 1471ad454f: "if sase final submit x; then :; fi", "{ sase pipe x; }", "! sase run", "sase -p final submit x", "sase -F flag final submit x", "setsid sase final submit x", "echo x | xargs sase pipe".

A native helper can still run a turn-ending command by accident. Keywords and sase global options are small additions to the two functions named above. The guard stays a guardrail, not a sandbox.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xn: Claude helper guard misses root-only sase commands behind shell keywords, global options, and unlisted launchers [ready]"]
```
