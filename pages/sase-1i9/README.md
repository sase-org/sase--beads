# Bead: sase-1i9 — test\_hint\_mode\_renders\_timestamp\_file\_hints\_before\_body\_hints fails: rendered turn omits the prompt.py file hint

[Bead Pages](../README.md) / sase-1i9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1i4.land` · **Size:** large
**Created:** 2026-10-08 11:20:25 EDT · **Closed:** 2026-11-01 22:39:03 EST

## Previously Closed

> ↺ Closed 2026-10-26T17:55:38Z · done
>
> Verified fixed on current master during backlog triage
>
> Reopened 2026-10-27T13:41:48Z by a +1 from @ak--1

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hy][1] | Adjacent raw-prompt hint failure on a different node and symptom |
| related | [bead:sase-1i4][2] | Found during sase-1i4 landing; the scope diff does not import this test |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hy/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1i4/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_display_raw_prompt_hints.py::TestAgentRawPromptHintMode::test_hint_mode_renders_timestamp_file_hints_before_body_hints`

Fails every serial run, not only under xdist. Observed in sase tool run check 3acd4d900f214c6830bc663849aed9dd, then again with .venv/bin/python -m pytest on this single node on 092fd1db05, and earlier on a10a6c6035 with the scope-sweep diff stashed. The assertion wants '[3] src/prompt.py' in the rendered turn. The render is AGENT PROMPT "Launch from [3] at src/raw.py" plus AGENT CHAT "Final response body", with no prompt.py hint line. tests do not import sase.agent.scope_sweep. This is a different node and a different symptom from sase-1hy (that one is test_hinted_raw_prompt_moves_to_identity_and_keeps_its_markers adding a duplicate file hint). Discovered while landing sase-1i4, not from a child PROPOSED FOLLOW-UP.

## Notes

[2026-10-26T17:55:38Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. TestAgentRawPromptHintMode::test_hint_mode_renders_timestamp_file_hints_before_body_hints passes on HEAD, as does the full tests/ace/tui/widgets/test_agent_display_raw_prompt_hints.py (part of the 35-passed hint-pipeline run).

[2026-11-02T03:39:03Z · sase-1qt.land] RESOLVED sase-1i9 - TestAgentRawPromptHintMode::test_hint_mode_renders_timestamp_file_hints_before_body_hints (test_agent_display_raw_prompt_hints.py) passes. Evidence: phase sase-1qt.1 recorded the node passing on athena (single-node run) and on apollo inside the 118-passed after-run, with the prompt-selection fix sase d26baecb05 + sase-core 45c6a260 in place (apollo before-state of the same files: 7 failed / 23 passed); this closeout turn re-ran test_agent_display_raw_prompt_hints.py on the current tree with the other prompt-render, cache, git-lock and import-budget files (231 passed). Closed normally as related evidence, not as a seed.

FOLLOW-UP DISPOSITIONS (lander FOLLOW-UP TRIAGE, carried into this close): (1) sase-1qt.1 note 4 wheel-cache proposal DECLINED as a cache bug: cache key 86beb74a9a2d2d03ad7707e25660b915fd68d290bdf38141e327d120e4664d50 metadata names a CLEAN core b0a63dc3 (wheel sha256 9f33941aa12e...), which predates agent_prompt_select in 45c6a260, so the missing binding is expected; the cache refuses dirty trees and rechecks source identity after build, and no incorrect exact-identity hit was shown. (2) sase-1qt.2 notes 2 and 3 are ONE drain-accounting test-order issue (cold 9 failed/3 passed, 12/12 with sase.core.git_lock_facade preloaded), retained and routed as a DISCOVERED ISSUE to active global-state epic sase-j7 (.2/.4); no duplicate task was created. (3) The import-budget proposal (sase-1qt.2 note 3, referenced by notes 4/5) is RESOLVED as this epic's own integration work: cleanup contributed +3,036 eager bytes and clan navigation +2,269 against the unchanged 12,162,484 cap; fixed by deferring the agents_sync tree, now 11,893,483 bytes (epic note #3). Phase .3 proposed no follow-up; adjacent sase-15e and sase-15f stay separately owned and untouched.

## +1 Evidence

> **+1** by `ak--1` · 2026-10-27 09:41:48 EDT
> **Observed since:** 2026-10-27 09:41:48 EDT
>
> Independent post-close reproduction on 2026-10-27 during just check ToolRun d243f53ccbb10c66be61de95c7d973bd at master c687d8b6eb. TestAgentRawPromptHintMode::test_hint_mode_renders_timestamp_file_hints_before_body_hints still fails: render has AGENT PROMPT 'Launch from [3] @src/raw.py' and no '[3] src/prompt.py' line. Also still red: test_ordinary_agent_reply_hints_logical_plan_references ('No prompt file found.'). Close at 2026-10-26T17:55:38Z does not hold.

## Lineage

```mermaid
flowchart TD
    n0["sase-1i9: test_hint_mode_renders_timestamp_file_hints_before_body_hints fails: rendered turn omits the prompt.py file hint [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:99--5][1] | Compare this existing task with the failed just check nodes from the deck-focus verification | 1 |
| read-by | [agent:research.30.cld][2] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-1qt.land--4][3] | Prepare approved epic closeout notes | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.99.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->
