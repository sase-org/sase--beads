# Bead: sase-1w3.2 — Plain-reader burst buffering fix

[Bead Pages](../README.md) / [sase-1w3](README.md) / sase-1w3.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ip](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ip.md) · **Assignee:** `sase-1w3.2` · **Size:** small
**Created:** 2026-12-01 15:03:54 EST · **Closed:** 2026-12-01 16:03:12 EST
**Plan:** [202612/agy\_reply\_card\_live\_streaming.md](https://github.com/sase-org/sase--plans/blob/main/202612/agy_reply_card_live_streaming.md)

## Description

reader: replace stream_process_output's select() plus buffered readline() loop with bounded descriptor reads so every line of a multi-line burst reaches live_reply.md immediately, with a burst regression test.

## Notes

[2026-12-01T21:03:02Z · sase-1w3.2] PROPOSED FOLLOW-UP: tests/test_bead/test_flag_gate.py::test_flag_triage_extend_command_happy_path fails identically on the clean base tree (verified via stash); unrelated to the reader change, needs triage as a task bead

[2026-12-01T21:03:12Z · sase-1w3.2] Rewrote stream_process_output on descriptor-level JsonlPipe reads so multi-line bursts reach live_reply.md immediately; burst regression test fails on old code and passes on new; just check lint gates all pass, one unrelated pre-existing test failure recorded as follow-up

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w3.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.2/README.md) | [sase-1w3.2](sase-1w3.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`359628c`](https://github.com/sase-org/sase/commit/359628c4bbcbc3d377f9a1f6e9946091f40c47e6) | fix(llm\_provider): dispatch multi-line subprocess bursts without readline stall | [sase-1w3.2](sase-1w3.2.md) | 2026-12-01 16:04:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w3.2][1] | check notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.2/README.md

<!-- sase:referenced-by:end -->
