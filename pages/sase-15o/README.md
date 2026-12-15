# Bead: sase-15o — agy trajectory tool-call extraction and structural no-progress detection are silently off on agy 1.2.7 (version allowlist stuck at 1.0.10)

[Bead Pages](../README.md) / sase-15o

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.23.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.23.cld/README.md) · **Size:** large
**Created:** 2026-09-21 14:47:20 EDT · **Closed:** 2026-12-01 17:38:42 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1e2][1] | Sibling telemetry gap: agy tool-call extraction is off, so gem research is equally invisible |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1e2/README.md

<!-- sase:links:end -->

## Description

Found while researching agy usage-window collection (research:202609/agy_usage_window_collection__cld.md).

`_SUPPORTED_AGY_TRAJECTORY_VERSIONS = frozenset({"1.0.10"})` in `src/sase/llm_provider/_subprocess_agy.py` has not changed since the extractor landed (6c661bbdb, 2026-06-20). The installed Antigravity CLI is now `agy 1.2.7`. Its conversation DBs still live under `~/.gemini/antigravity-cli/conversations/` (60 `*.db` files on athena).

Because the version is not allowlisted, `prepare_agy_tool_call_extraction()` returns `None` on every agy run. Two things are off as a result:

- Trajectory tool-call extraction. No `tool_calls.jsonl` rows are written for agy runs.
- Structural no-progress detection (`analyze_agy_turn_progress`). agy no-progress recovery falls back to the text-only heuristic.

Nothing logs this. It is only recoverable via `SASE_AGY_TOOL_TRAJECTORY_VERSION_ALLOWLIST`, which is unset.

Remediation needs a decision, which is why this is sized large:

- (a) Verify the private trajectory decoder (`_tool_call_agy.normalize_agy_trajectory_steps`) against agy 1.2.x DBs, then widen the gate to a tested range or floor.
- (b) Replace the private-DB path with agy's now-documented `--output-format stream-json` print mode. This arrived around 1.1.x; the provider docstring still says no JSON mode exists.

Whichever path is chosen, also emit a one-time diagnostic when the gate disables extraction, so this cannot silently regress again on the next agy release.

---

\## Bug

- **Location:** `src/sase/llm_provider/_subprocess_agy.py:_SUPPORTED_AGY_TRAJECTORY_VERSIONS / _agy_version_supports_trajectory`

.venv/bin/python -c "from sase.llm_provider._subprocess_agy import _agy_version, _agy_version_supports_trajectory, prepare_agy_tool_call_extraction as p; print(_agy_version('agy'), _agy_version_supports_trajectory('agy'), p('agy', artifacts_dir='/tmp/x'))"  -> prints: 1.2.7 False None (agy 1.2.7 installed; conversations dir populated)

Every agy agent run records no tool-call rows and skips structural no-progress detection, silently degrading agy observability and no-progress recovery to the text heuristic.

## Notes

[2026-12-01T22:38:42Z · sase-1w3.land] Stream replacement landed in 034684b79e (feat(agy): parse stream-json into live reply, tools, and usage). Verified on this tree:

- Stream mode (`agy_supports_stream_json`, floor 1.1.15; unknown versions also stream) inserts `--output-format stream-json` and never calls `prepare_agy_tool_call_extraction`, `append_agy_tool_call_events`, or `analyze_agy_turn_progress`. `SASE_AGY_TOOL_TRAJECTORY_VERSION_ALLOWLIST` is ignored on this path.
- Live `tool_calls.jsonl` rows come from stream `tool` ACTIVE/DONE events (`source="stream"`, PascalCase input normalized). Stream-derived `AgyTurnProgress` covers pending `run_command` (`stream_pending_run_command`), completed tools (`stream_progress`), and zero tools (`None` so the text heuristic still applies).
- Coverage: `tests/llm_provider/test_agy_stream.py` writes tool rows before process exit and asserts `_compute_stream_progress` reasons. Real Neon-low acceptance on sase-1w3.3 recorded ToolUse at 6.6s while invoke was still running.
- The SQLite trajectory allowlist stays for the below-1.1.15 text fallback only; this bead's silent-off failure on current agy (1.2.7+) is the stream path now.

Remediation option (b) of this bug is complete. Close as done.

## +1 Evidence

> **+1** by `research.23.final` · 2026-09-21 15:03:13 EDT
> **Observed since:** 2026-09-21 14:54:25 EDT
>
> Independently reproduced by the lead researcher consolidating the agy usage-window research (2026-09-21, sase @ 87c604833): _subprocess_agy.py:24 still has _SUPPORTED_AGY_TRAJECTORY_VERSIONS = frozenset({'1.0.10'}), SASE_AGY_TOOL_TRAJECTORY_VERSION_ALLOWLIST is unset in the agent env, and the installed binary reports agy --version -> 1.2.7, so the allowlist gate rejects every current run.

> **+1** by `sase-15p.land` · 2026-09-21 19:05:51 EDT
> **Observed since:** 2026-09-21 18:01:06 EDT
>
> Plan sase-15p (agy usage windows) Out-of-scope §8 re-confirmed on agy 1.2.7: _SUPPORTED_AGY_TRAJECTORY_VERSIONS still {"1.0.10"}; additionally src/sase/llm_provider/agy.py docstring and invocation_option_args still claim --output-format/--effort do not exist, though the new usage collector relies on --output-format json working on 1.2.7. Fix both stale claims with the version gate.

## References

- file:explicit:cc7f8ddb81337502af00a116

## Lineage

```mermaid
flowchart TD
    n0["sase-15o: agy trajectory tool-call extraction and structural no-progress detection are silently off on agy 1.2.7 (version allowlist stuck at 1.0.10) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.29.cld][1] | Check whether the agy trajectory-allowlist bead is still open (headless early-exit research) | 1 |
| read-by | [agent:research.3a.gem][2] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:research.3a.grk][3] | Need details of high-evidence product and CI candidate task beads for impact ranking | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.29.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md

<!-- sase:referenced-by:end -->
