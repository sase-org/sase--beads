# Bead: sase-1o1 — Agent-delta authored\_local\_request nests fork ancestry and grows toward the 256 KiB capture cap, dead-ending long monitor sessions

[Bead Pages](../README.md) / sase-1o1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.a8` · **Size:** large
**Created:** 2026-10-24 11:55:33 EDT · **Closed:** 2026-11-12 19:16:31 EST

## Description

\## What is wrong

`persist_agent_delta` (`src/sase/continuation_capture/agent_delta.py`) records the prepared prompt's `authored_local_request`, which is the *`#fork`-expanded* step prompt (`authored_local_request=step_prompt` in `src/sase/macro/workflow_executor_steps_prompt_prepare.py`). For a session member launched with `#fork:<prev>`, that text begins with `# Previous Continuation` and contains the parent's whole replay. Replay (`src/sase/history/chat_fork/continuation/_render.py::_render_agent_delta`) then renders that authored text as the parent's `### User` block, so each member's authored request nests all prior ancestry and grows linearly with session length.

The Rust validator caps the field: `validate_agent_delta` -> `validate_non_empty_text(.., "authored_local_request", MAX_TEXT_BYTES)` with `MAX_TEXT_BYTES = 256 * 1024` (`sase-core crates/sase_core/src/continuation/schema.rs`). Once a session's expanded prompt passes 256 KiB, agent-delta capture fails with `authored_local_request is too large`, the member gets no continuation node, and its next monitor result settles `not-launchable` ("monitor result is missing its exact starter parent node"), the same dead-end seen in bob-cli-bc.4 (that one was triggered by ANSI control bytes instead).

\## Evidence (2026-10-24)

- bob-cli-bc.4 session: authored_local_request bytes per member --1..--5 = 11109, 19896, 29312, 34905, 43360; raw prompts were only 3-7 KB each. Every authored request starts with `# Previous Continuation`.
- Session `50` (sase) reached 126,224 bytes at member `50--g`; `sase-1m3.7.1.5--6` reached 113,506 bytes. 2,117 October prepared prompts scanned: none over 200 KiB yet, so this is latent, at roughly half the cap.
- The continuation prompt budget is 800,000 bytes (`continuation_budget_prompt_budget_bytes`), well above the 256 KiB authored cap, so budget reduction does not keep long sessions under it.

\## Repro

Run a monitor-driven agent session (agent -> `sase monitor start` -> follow-up -> ...) for enough members that the materialized follow-up prompt exceeds 256 KiB. Then check `<artifacts>/continuation/capture_errors.jsonl` for `authored_local_request is too large` and the next monitor's `done.json` for `monitor_followup_outcome: not-launchable`.

\## Decide during planning

Either capture only the local (pre-fork-expansion) request and have replay walk the parent chain instead of relying on nested authored text, or bound the authored field (for example, store it by text ref like segments are, or compact covered ancestry). Keep fork replay output stable, and add a long-session regression test.

---

\## Bug

- **Location:** `src/sase/continuation_capture/agent_delta.py::persist_agent_delta (authored_local_request from prepared step_prompt); sase-core continuation/schema.rs validate_agent_delta MAX_TEXT_BYTES`

Run a monitor-driven session until the expanded follow-up prompt passes 256 KiB; capture_errors.jsonl then records 'authored_local_request is too large' and the next monitor settles not-launchable. Today: bob-cli-bc.4 authored bytes grew 11109 -> 43360 over 5 members; session 50 reached 126224.

Long agent sessions silently lose their continuation node and the next monitor follow-up is blocked (not-launchable) until manual sase monitor resume.

## Notes

[2026-11-13T00:16:31Z · sase-1sd.land] Fixed by epic sase-1sd phase .4: sase commit 1087ccd7f1 carries the local pre-fork authored request through launch provenance (workflow_executor_steps_prompt_prepare, agent_delta, prompt), so captures stop re-nesting fork ancestry. A 20-cycle regression (test_launch_local_capture_chain.py) keeps the authored field under 262144 bytes. Sase-core fae59b46 reports authored-request byte limits. An over-cap starter now gets an explicit 'authored_local_request is too large' error that requires a bounded checkpoint via sase monitor resume -k FILE (monitor/resume.py, _settlement_followup.py, docs monitor-operations.md). The lander verified the source.

## Lineage

```mermaid
flowchart TD
    n0["sase-1o1: Agent-delta authored_local_request nests fork ancestry and grows toward the 256 KiB capture cap, dead-ending long monitor sessions [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cdx][1] | Independently assess high-impact task candidates and current evidence | 1 |
| read-by | [agent:research.4a.cdx][2] | Evaluate high-impact security, data preservation, capacity, and interaction candidates for independent top-seven report | 1 |
| read-by | [agent:research.4a.cld][3] | Evaluate candidate task beads for next-7 impact ranking research | 1 |
| read-by | [agent:research.4a.final][4] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:sase-1sd.land][5] | Need task bead status for epic landing | 1 |
| read-by | [agent:sase-1t2.11.1.land][6] | Need the candidate report to judge duplicate of epic sase-1t2.11.1 follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.11.1.land/README.md

<!-- sase:referenced-by:end -->
