# Bead: sase-1x5 — Claude helper guard misses root-only sase commands behind wrapper prefixes (timeout, env, nice, bash -c)

[Bead Pages](../README.md) / sase-1x5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1x4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1x4.land.md) · **Size:** medium
**Created:** 2026-12-12 03:43:55 EST · **Closed:** 2026-12-12 21:47:58 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1x4.9][1] | sase-1x4.9 added agent escalate / sase_escalate to the same guard deny lists; the bypass applies to them |
| related | [bead:sase-1xn][2] | Command forms outside the wrapper list that fix covers. |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1x4/sase-1x4.9.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xn/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/llm_provider/_claude_helper_guard.py:_match_denied_argv / _denied_bash_command`

Feed the stdlib guard one PreToolUse payload per command (helper context = non-empty `agent_id`):

\```bash
for c in 'sase questions -q x' 'timeout 60 sase questions -q x' 'env FOO=1 sase pipe -p x' \
         'nice -n 5 sase agent escalate -r x' 'bash -c "sase final submit"'; do
  python3 -c 'import json,sys; print(json.dumps({"agent_id":"h","tool_name":"Bash","tool_input":{"command":sys.argv[1]}}))' "$c" \
    | python3 -I src/sase/llm_provider/_claude_helper_guard.py; echo " <- $c"; done
\```

Only the bare `sase questions -q x` is denied; the four wrapped forms exit 0 silently.
Root cause: `_match_denied_argv` strips leading `VAR=value` tokens, then requires
`os.path.basename(argv[0]) == "sase"`, so any wrapper command (`timeout`, `env [-i] [VAR=..]`,
`nice`, `nohup`, `command`, `exec`, `stdbuf`, `time`) or a nested shell string (`bash -c`, `sh -c`)
hides the root-only form. Fix: peel known wrapper commands and their options/positional
arguments before matching, and re-run `_denied_bash_command` on the `-c` string of a nested shell.
Add guard tests for each wrapper.


Native Claude helpers can run root-only turn-ending commands (`sase final submit`, `sase pipe`,
`sase questions`, `sase plan propose`, `sase agent escalate`, `sase run`, ...) by prefixing a wrapper,
breaking `decisions:helpers-return-roots-declare`. Observed for real during the sase-1x4 landing:
a review helper ran `timeout ... sase agent escalate -r x` against the root's SASE_ARTIFACTS_DIR and
the guard did not stop it (the command refused at the top rung, so nothing was staged).

## Notes

[2026-12-13T02:47:58Z · sase-1xe.land] Phase 5, e12a3b14ea: all five reported commands are denied for helpers

## Lineage

```mermaid
flowchart TD
    n0["sase-1x5: Claude helper guard misses root-only sase commands behind wrapper prefixes (timeout, env, nice, bash -c) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cdx][1] | Confirm the final ten ranked bug tasks remain unfinished before publication | 2 |
| read-by | [agent:research.6j.cld][2] | Evaluating bug task beads for ranked fix list | 2 |
| read-by | [agent:research.6j.final][3] | Checking coordination notes with in-flight sase-1x4 escalation landing before recommending helper-guard fix | 1 |
| read-by | [agent:research.6j.mus][4] | Review task beads for real bugs for epic ranking | 1 |
| read-by | [agent:sase-1xe.5][5] | Underlying bug bead for helper_guard phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.5/README.md

<!-- sase:referenced-by:end -->
