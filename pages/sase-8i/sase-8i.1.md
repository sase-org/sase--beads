# Bead: sase-8i.1 — Durable attempt-labeled clan summary diagnostics

[Bead Pages](../README.md) / [sase-8i](README.md) / sase-8i.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8i.1` · **Size:** small
**Created:** 2026-07-21 10:39:30 EDT
**Plan:** [202607/race\_free\_epic\_clan\_summaries.md](https://github.com/sase-org/sase--plans/blob/main/202607/race_free_epic_clan_summaries.md)

## Description

'Durable attempt-labeled clan summary diagnostics' section: capture each summary-script run's stderr and outcome into a per-launch artifact file so fallbacks are never silent again, working around the runner-stdout overwrite that destroyed prior diagnostics.

## Notes

[2026-07-21T15:02:15Z · bryanbugyi34@gmail.com] COMMIT: ad7ec4bc1

[2026-07-30T22:12:49Z · bryanbugyi34@gmail.com] [2026-07-21T15:00:23Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented durable clan summary diagnostics. resolve_clan_summary_script now captures stderr privately, appends stderr to the agent log after completion, writes attempt-labeled records to clan_summary_stderr.log under the launch artifacts dir with outcome/argv/env-key names, includes stderr tails in warnings, and preserves empty agent-log creation for clean script runs. Directive extraction threads artifacts_dir into the resolver. Added focused and smoke coverage for success-with-stderr, clean success, failure, timeout, malformed quoting, missing script, env-key redaction, and existing agent-log behavior. Validation: focused clan summary tests and epic summary smoke tests pass; just check passes fmt/lint/SASE/committed-plan stages but the full visual lane has an unrelated deterministic mismatch in tests/ace/tui/visual/test_ace_png_snapshots_commits.py::test_commits_persistent_filter_small_terminal_png_snapshot.

## Dependencies

- **Blocks:** [sase-8i.2](sase-8i.2.md) ✓ · ⧖ 2026-07-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8i.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8i.1/README.md) | [sase-8i.1](sase-8i.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a75a477`](https://github.com/sase-org/sase/commit/a75a477d8b9511cdf9b16685828d9d94dfd8b037) | fix: persist clan summary stderr diagnostics (sase-8i.1) | [sase-8i.1](sase-8i.1.md) | 2026-07-21 11:02:21 EDT |
