# Bead: sase-1w3 — Live Reply-card streaming for Antigravity (agy) runs

[Bead Pages](../README.md) / sase-1w3

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ip](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ip.md) · **Assignee:** `sase-1w3.land`
**Created:** 2026-12-01 15:03:54 EST · **Closed:** 2026-12-01 17:38:58 EST
**Plan:** [202612/agy\_reply\_card\_live\_streaming.md](https://github.com/sase-org/sase--plans/blob/main/202612/agy_reply_card_live_streaming.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/agy_reply_card_live_streaming.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1wc][2] | Closed agy streaming epic whose land commit 650adbf3db grew test_agy_stream.py past the toobig limit |
| related | file:explicit:3bc65282f02451a54bf8daa3 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/agy_reply_card_live_streaming.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wc/README.md

<!-- sase:links:end -->

## Description

A running agy agent, Gemini 4 Neon included, shows live progress on the Agents tab while it works: thinking summaries every few seconds and the streamed answer in the Reply card, plus live tool-call rows and token usage. Today the card says "Waiting for agent response..." until exit. The returned answer must stay clean, with no thoughts mixed in.

## Notes

[2026-12-01T22:01:39Z · sase-1w3.land] LANDING AUDIT at 5c1291d83d (2026-12-01): Read the epic, all four child scopes and every note, original plan, and all four epic commits (359628c4bb, 034684b79e, d022b4a3e5, 5c1291d83d). Verified numeric stream capability gate, legacy fallback isolation, live tool rows/metadata, display-only tail and cap=900/full raw thinking, provider-neutral artifacts, docs, synthetic live tests and phase 3 real acceptance evidence. Governing decisions adapters-normalize-harnesses, rust-core-required, single-turn-agents, and check-full-is-explicit are honored. Fresh origin/master equals HEAD; no non-epic commits since first epic commit or starting 550d2d5db0, so no integration drift. 38 focused stream/tail/plain/UTF8 tests pass. No parent bead and no epic-symbol entries.
REMAINING EPIC WORK, not follow-up tasks: (1) raw stdout salvage calls _resolve_agy_content after live output handles close and raises ValueError: I/O operation on closed file; (2) missing result drops per-step usage, reproduced with 7 input/3 output/2 cached tokens returning all zero; (3) plain reader watchdog branch swaps its active JsonlPipe decoder for TextIOWrapper and drops a buffered unterminated reply, reproduced with partial reply returning empty stdout/rc0 after a controlled settled teardown. Existing tests miss these cases. A medium tale will repair these and perform this epic closeout itself. Keep the epic open. The original plan also requires closing linked bug sase-15o after verifying the stream replacement; leave that for the repair tale closeout.
FOLLOW-UP TRIAGE (complete; retain all outcomes in the final close note): sase-1w3.1 #1 formatter failure independently reproduced -> +1 on existing sase-1ui. The same note and sase-1w3.2 #1 FlagTriage failure independently reproduced and root-caused to literal until=2026-12-01 now in the past -> new small CI task sase-1w5, ready. sase-1w3.1 #2 capacity claim was not a timing flake: retained ToolRun 8539fbb21e2974eeb8d879e4c4e88299 and independent focused run fail at socket.bind with AF_UNIX path too long -> new small CI task sase-1w6, ready; distinct from closed sase-cf capacity-timeout issue, related to repaired federation precedent sase-1i6. The same #2 two fakey finalizing_latch failures match the exact before-model-start symptom/path report in sase-1t4 -> +1 with explicit caveat that outer pytest log lacks the inner FinalizerPlanError; no new flake claim/task. sase-1w3.4 #1 provider-neutral tool-only Reply placeholder -> new large feature task sase-1w7, ready (current source has static Waiting placeholder despite tool activity).
DECLINED proposals: sase-1w3.4 #2 ACP spike: no demonstrated need remains after live stream/thought acceptance; persistent-session architecture conflicts with the current single-turn decision, so do not create a speculative protocol project merely to reproduce the now-working display. #3 stdin stream-json transport: contingent on a stable documented upstream input schema, which the proposal supplies no evidence for; preserve argv guard and revisit on concrete upstream evidence. #4 SQLite extractor deletion: the approved below-1.1.15 fallback still consumes it, so deletion now would violate this epic compatibility contract; reconsider only with an explicit support-floor change. Existing effort task sase-1st is already excluded by the plan; no duplicate.
Evidence snapshot: file:explicit:3bc65282f02451a54bf8daa3. Searched typed/all task scopes plus all tasks created in the last week, surveyed active epics and checked plausible flag-controls epic sase-rt; no causal active epic owns the new independent date/socket defects or optional Reply polish. No just check-full was run.

[2026-12-01T22:38:58Z · sase-1w3.land] LANDING CLOSE for sase-1w3 at 5c1291d83d plus this turn's salvage/usage/teardown repairs. thought_cap=cap remains selected (display ~900 chars, full raw text in codex_thinking.jsonl, thoughts never enter returned answers, usage, or progress).

PHASES
- sase-1w3.1 stream (034684b79e): agy>=1.1.15 uses --output-format stream-json; live reply deltas, tool_calls.jsonl, usage.json, run metadata, salvage, stream-derived structural progress; text fallback below the floor.
- sase-1w3.2 reader (359628c4bb): descriptor-level JsonlPipe reads so multi-line bursts reach live_reply.md immediately.
- sase-1w3.3 thoughts (d022b4a3e5): fail-soft AgyThinkingTail; real Neon-low acceptance: ToolUse at 6.6s, first thought at 6.8s, final answer exactly `Acceptance complete.` with no thought text.
- sase-1w3.4 docs (5c1291d83d): provider and TUI references updated; four out-of-scope notes recorded.

REPAIRS (this turn)
- Salvage/content resolution now runs while live_reply and timestamps handles are still open; real-subprocess regression asserts returned plain text, live_reply.md, timestamp row, and the flag-ignored diagnostic. Empty-result delta salvage is covered.
- Fallback usage is finalized at EOF when no authoritative result usage exists; per-step usage counted only on STATE_DONE; result usage remains authoritative. Missing-result / result-without-usage / result-with-usage / ACTIVE+DONE count-once / provider continuation accumulation / exit-0 FAILED result retry+usage-limit matchers all pass.
- Plain reader and jsonl share `advance_reaped_pipe_settle`; watchdog teardown keeps unterminated lines and split UTF-8 (`café`) through the same decoder/tail. `drain_reaped_streams` is gone.

DRIFT
- Fresh origin/master equals 5c1291d83d; no non-epic commits since first epic commit or starting tree 550d2d5db0. No parent bead. `sase bead epic-symbols sase-1w3` listed none; `just symvision` is clean.

TESTS
- Focused: tests/llm_provider/test_agy_stream.py, test_completion_watchdog_streams.py, thinking-tail suite (89+8 passing).
- `sase tool run check` 8b936bcd2460c5d536611f5cb737af71 succeeded (lint gates + scoped tests, 626s). No just check-full.

sase-15o CLOSED: stream mode bypasses the 1.0.10 SQLite allowlist; live tool rows and stream-derived progress are the replacement (cite 034684b79e).

FOLLOW-UP DISPOSITIONS (complete; none block this epic)
- Formatter prettier failure independently reproduced → +1 on existing sase-1ui.
- FlagTriage `until=2026-12-01` now in the past → new small CI task sase-1w5, ready.
- Capacity claim not a timing flake: ToolRun 8539fbb21e2974eeb8d879e4c4e88299 and independent focused run fail at socket.bind with AF_UNIX path too long → new small CI task sase-1w6, ready; distinct from closed sase-cf; related to repaired federation precedent sase-1i6.
- Two fakey finalizing_latch failures match sase-1t4 before-model-start symptom/path → +1 with caveat that outer pytest log lacks the inner FinalizerPlanError; no new flake claim/task.
- Provider-neutral tool-only Reply placeholder → new large feature task sase-1w7, ready.
DECLINED: ACP spike (no remaining need after live stream/thought acceptance; persistent-session architecture conflicts with single-turn-agents). stdin stream-json transport (no documented upstream input schema; keep argv guard). SQLite extractor deletion (approved below-1.1.15 fallback still consumes it). Existing effort task sase-1st already excluded; no duplicate.

Governing decisions honored: adapters-normalize-harnesses, rust-core-required (Python adapters only), single-turn-agents, check-full-is-explicit.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1w3.1](sase-1w3.1.md) | agy stream-json subprocess parser | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [sase-1w3.2](sase-1w3.2.md) | Plain-reader burst buffering fix | ✓ closed | small | 2026-12-01 | 1 | 1 |
| [sase-1w3.3](sase-1w3.3.md) | Display-only agy thinking tail | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [sase-1w3.4](sase-1w3.4.md) | agy streaming docs refresh and follow-ups | ✓ closed | small | 2026-12-01 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1w3: Live Reply-card streaming for Antigravity (agy) runs [closed]"]
    n1["sase-1w3.1: agy stream-json subprocess parser [closed]"]
    n2["sase-1w3.2: Plain-reader burst buffering fix [closed]"]
    n3["sase-1w3.3: Display-only agy thinking tail [closed]"]
    n4["sase-1w3.4: agy streaming docs refresh and follow-ups [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n1 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w3.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.1/README.md) | [sase-1w3.1](sase-1w3.1.md) | 1 |
| [bbugyi200.athena.sase-1w3.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.2/README.md) | [sase-1w3.2](sase-1w3.2.md) | 1 |
| [bbugyi200.athena.sase-1w3.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w3.3.md) | [sase-1w3.3](sase-1w3.3.md) | 1 |
| [bbugyi200.athena.sase-1w3.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.4/README.md) | [sase-1w3.4](sase-1w3.4.md) | 1 |
| [bbugyi200.athena.sase-1w3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w3.land.md) | [sase-1w3](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`359628c`](https://github.com/sase-org/sase/commit/359628c4bbcbc3d377f9a1f6e9946091f40c47e6) | fix(llm\_provider): dispatch multi-line subprocess bursts without readline stall | [sase-1w3.2](sase-1w3.2.md) | 2026-12-01 16:04:46 EST |
| sase | [`034684b`](https://github.com/sase-org/sase/commit/034684b79e5c718ba165616354aed4e3fe68bd4b) | feat(agy): add stream-json subprocess parser phase for sase-1w3.1 | [sase-1w3.1](sase-1w3.1.md) | 2026-12-01 16:05:59 EST |
| sase | [`d022b4a`](https://github.com/sase-org/sase/commit/d022b4a3e5dcba63aa7daafebda1b97e3470690e) | feat(agy): add display-only thinking tail | [sase-1w3.3](sase-1w3.3.md) | 2026-12-01 16:34:56 EST |
| sase | [`5c1291d`](https://github.com/sase-org/sase/commit/5c1291d83dffdcac990ae3d994100984f97c233e) | docs(agy): document streaming artifacts and thinking | [sase-1w3.4](sase-1w3.4.md) | 2026-12-01 16:50:03 EST |
| sase | [`650adbf`](https://github.com/sase-org/sase/commit/650adbf3db8f2b7887a7fda2aa770d2cbb2f3984) | fix(agy): preserve salvage, usage, and decoder state through teardown | [sase-1w3](README.md) | 2026-12-01 17:42:31 EST |
| sase--plans | [`sase--plans@4bb59a3`](https://github.com/sase-org/sase--plans/commit/4bb59a3f8a2b0f23c52ebaebd100282a5aaf5108) | docs: mark agy streaming landing plans done | [sase-1w3](README.md) | 2026-12-01 17:43:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w3.1][1] | Need parent epic scope | 1 |
| read-by | [agent:sase-1w8.land][2] | Check whether the agy streaming epic that introduced the toobig violation is still active | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md

<!-- sase:referenced-by:end -->
