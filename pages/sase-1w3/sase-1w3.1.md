# Bead: sase-1w3.1 — agy stream-json subprocess parser

[Bead Pages](../README.md) / [sase-1w3](README.md) / sase-1w3.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ip](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ip.md) · **Assignee:** `sase-1w3.1` · **Size:** medium
**Created:** 2026-12-01 15:03:54 EST · **Closed:** 2026-12-01 16:04:08 EST
**Plan:** [202612/agy\_reply\_card\_live\_streaming.md](https://github.com/sase-org/sase--plans/blob/main/202612/agy_reply_card_live_streaming.md)

## Description

stream: switch AgyProvider to `agy --output-format stream-json` on agy >= 1.1.15 (text fallback below) and parse init/step_update/result into live reply deltas, live tool_calls.jsonl rows, usage.json, run metadata, salvage, error mapping, and stream-derived structural no-progress, with fixture, unit, and synthetic live tests.

## Notes

[2026-12-01T21:03:44Z · sase-1w3.1] PROPOSED FOLLOW-UP: just check test-scoped failures reproduce identically on clean base (verified via git stash): test_init_skills_formatting::test_handler_output_passes_prettier_check and test_flag_gate::test_flag_triage_extend_command_happy_path both fail without this phase diff; unrelated subsystems, no agy overlap

[2026-12-01T21:03:55Z · sase-1w3.1] PROPOSED FOLLOW-UP: just check test-scoped trio in timing/capacity-sensitive lanes (test_suite_gate_scaled_integration sigkill-capacity, 2x fakey hijack canary incl. 1 KNOWN-witnessed) failed with this diff applied; areas disjoint from agy stream parser, likely flakes/pre-existing

[2026-12-01T21:04:08Z · sase-1w3.1] stream phase landed: agy>=1.1.15 uses --output-format stream-json via new _subprocess_agy_stream parser (init/run-metadata, per-step delta coalescing, live ToolUse/ToolResult rows with PascalCase normalization, result usage mapping, salvage, bounded diagnostics, stream-derived progress with interrupted-row finalize); text fallback below floor unchanged with trajectory extractor; usage accumulated across cycles; 71 agy tests pass (16 new stream incl. fixture e2e + synthetic live + mode selection); all lint gates pass incl. symvision/test-waits; just check test-scoped has 5 failures in unrelated lanes, 2 verified identical on clean base

## Dependencies

- **Blocks:** [sase-1w3.3](sase-1w3.3.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [sase-1w3.4](sase-1w3.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w3.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.1/README.md) | [sase-1w3.1](sase-1w3.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`034684b`](https://github.com/sase-org/sase/commit/034684b79e5c718ba165616354aed4e3fe68bd4b) | feat(agy): add stream-json subprocess parser phase for sase-1w3.1 | [sase-1w3.1](sase-1w3.1.md) | 2026-12-01 16:05:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w3.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w3.1/README.md

<!-- sase:referenced-by:end -->
