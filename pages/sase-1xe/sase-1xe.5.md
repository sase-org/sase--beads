# Bead: sase-1xe.5 — Helper guard sees through wrapper commands (sase-1x5)

[Bead Pages](../README.md) / [sase-1xe](README.md) / sase-1xe.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6j.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6j.plan.md) · **Assignee:** `sase-1xe.5` · **Size:** medium
**Created:** 2026-12-12 10:09:02 EST · **Closed:** 2026-12-12 17:01:25 EST
**Plan:** [202612/ready\_bug\_beads\_sequential\_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)

## Description

helper_guard: deny root-only sase commands behind known wrappers and nested shell strings in the Claude helper guard, without blocking commands that only mention them (sase-1x5).

## Notes

[2026-12-12T22:01:09Z · sase-1xe.5] TASK RESOLVED: sase-1x5 — The Claude helper guard now denies all five commands from the bead. It peels timeout/env/nice/nohup/stdbuf/command/exec/time (stacked, with options), re-checks bash/sh/zsh -c and eval strings plus stdin text given to a shell, reads backticks, and splits only on unquoted separators. Evidence: new tests in tests/llm_provider/test_claude_helper_guard.py failed on the old guard and pass now; on 94,053 unique Bash commands from local transcripts, the 107 newly denied ones are all real timeout-wrapped runs and the 3 newly allowed ones only mention a denied form inside a heredoc.

[2026-12-12T22:01:15Z · sase-1xe.5] PROPOSED FOLLOW-UP: Claude helper guard still misses root-only sase commands behind shell keywords, sase global options, and unlisted launchers — in src/sase/llm_provider/_claude_helper_guard.py, forms such as "if sase final submit x; then", "for ...; do sase final submit x; done", "{ sase pipe x; }", "! sase run", "sase -p final submit x", "sase -F flag final submit x", and xargs/setsid/uv run prefixes are still allowed. They were allowed before this phase too and are outside its named wrapper list. The keyword and global-option cases are small additions to _peel_wrappers and _match_denied_argv.

[2026-12-12T22:01:25Z · sase-1xe.5] Verified: all five sase-1x5 commands are denied for a helper; root calls, read-only forms, and quoted/heredoc/comment mentions stay allowed. New guard tests failed on the old code and pass now; sase tool run check passed (run 6c336e41d5ac6b06c698cbb8933e4d39).

## Dependencies

- **Depends on:** [sase-1xe.4](sase-1xe.4.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [sase-1xe.6](sase-1xe.6.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xe.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.5/README.md) | [sase-1xe.5](sase-1xe.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e12a3b1`](https://github.com/sase-org/sase/commit/e12a3b14ea50b527057a8eae2969fed9ea7728eb) | fix(claude): see through wrappers in the helper guard | [sase-1xe.5](sase-1xe.5.md) | 2026-12-12 17:02:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xe.5][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.5/README.md

<!-- sase:referenced-by:end -->
