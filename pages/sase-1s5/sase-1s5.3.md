# Bead: sase-1s5.3 — State repair finds dismissed bundles by exact run identity and never reads an incomplete lookup as live

[Bead Pages](../README.md) / [sase-1s5](README.md) / sase-1s5.3

**Status:** ○ open · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.cy--6` · **Assignee:** `sase-1s5.3` · **Size:** medium
**Created:** 2026-11-08 06:51:28 EST
**Plan:** [202611/health\_watch\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/health_watch_fixes.md)

## Previously Closed

> ↺ Closed 2026-11-09T12:21:12Z · done
>
> (none)
>
> Reopened 2026-11-09T15:50:31Z by `sase bead open`

## Description

dismissal-evidence-lookup: add exact agent-name/source-run-id filters (with supporting indexes) to sase-core's dismissed-bundle summary query, make sase's _locate_dismissed_bundles_for_run use them, stop filesystem_observations_for_run from silently dropping a failed dismissal lookup, move sase's sase-core pin, and verify that apollo's published active/waiting rows for dismissed runs converge (F11).

## Notes

[2026-11-08T13:34:44Z · sase-1s5.3] BEFORE (Apollo, gh_bobs-org__bob-cli): report-only --repair-states examined 11 runs, found 11 unresolved and 0 live/changed, with each diagnostic saying the dismissed index lookup is incomplete; pass_complete=false and no publication occurred.

[2026-11-08T13:34:52Z · sase-1s5.3] PROPOSED FOLLOW-UP: Fix tests/test_core_rust.py::test_require_rust_extension_raises_when_missing: full just check and isolated rerun fail identically because dotted monkeypatch target resolution uses importlib.import_module after it is patched; existing bead sase-1rq.2.1.4.1.5.2 already tracks this failure.

[2026-11-09T12:20:50Z · 1a8--code] F11 AFTER (athena report-only): installed CLI `sase agent sync --repair-states -p gh_sase-org__sase` BEFORE: examined=42, changed=0, current=5, live=5, unresolved=32, 32 `dismissed index lookup is incomplete` diagnostics, pass_complete=false. AFTER this checkout's `.venv/bin/sase` (post just rust-install): first window examined=42, changed=5 (five `*-plan` runs -> dismissed: 000--plan, 001.f1--plan, 001--plan, 002--plan, 003--plan), current=5, live=0, unresolved=32 now `missing_evidence` (not incomplete), 0 incomplete diagnostics, pass_complete=false. Continued 20 `--state-after` windows: 0 incomplete throughout; additional dismissed conversions every window; live 0–5 per window (max 5 in window 12: examined=31, changed=2, live=5). Pass bar met: no incomplete lookups, matching dismissed bundles reported as changing to dismissed, live no more than genuinely running agents. Production apply still gated on apollo reinstall.

[2026-11-09T12:21:12Z · 1a8--code] Landed exact-run dismissed-bundle identity filters in sase-core (agent_names/source_run_ids plus indexes, query_summaries short-circuit and OR clause) and sase lookup (query_summaries kwargs, _locate_dismissed_bundles_for_run identity filters, failed lookup never treated as live). sase-core `sase tool run check` passed (tool run b668b0fca39ce236f349e14ccb6291cf). sase state-repair tests 44 passed. sase `sase tool run check` 79e0489f49df5b7ac8563b5128076ef3: only NEW failure is pre-existing tests/test_core_rust.py::test_require_rust_extension_raises_when_missing (attached to sase-th). F11 athena report-only: BEFORE 32 incomplete diagnostics / live=5 / changed=0; AFTER 0 incomplete, first window changed=5 to dismissed, live=0, 20 more windows 0 incomplete, live 0–5. epic-symbols none. just symvision clean. Apollo F11 measurement follows in the reinstall gate turn.

[2026-11-09T14:21:23Z · 1ab--code] F11 apollo reinstall gate custom-92df387c failed: just install-dev ran without -y in a terminal-less gate command (installer non-TTY refusal, exit 2). Replacement gate staged with -y; installer/skill/docs guidance fixed to name -y.

[2026-11-09T15:35:17Z · 1ad--code] F11 apollo reinstall: gate custom-61fd7f53 installed apollo at 2026-11-09 09:38 EST (sase 99db9e6, sase-core 5c0e49c, gateway restarted), but the gate failed invalid_command_output because remote git checkout/pull output reached stdout, so its F11 follow-up never ran. Fix: the gate executor now accepts a last-line JSON result.

[2026-11-09T15:50:36Z · 1ah] F11 AFTER (apollo): sampled 2026-11-09 15:42–15:48 UTC, more than 15 minutes after the 14:38 UTC reinstall. The project registry confirms gh_bobs-org__bob-cli; the literal gh_bobs-org__bob-cli-cli key was not found, so the report-only command used the registered key. `sase agent sync --repair-states -p gh_bobs-org__bob-cli -j`: examined=11, changed=0, live=0, unresolved=11, failed=0, pass_complete=false; diagnostics were missing_evidence/preserved completed, with no dismissed-index-incomplete diagnostics. Current agent inventory had 2 genuinely RUNNING agents, so live=0 is within that count. Archive and inbox searches did not find bob-cli-hg.14--mon. Scheduler service proc was running, but its post-install output had no agent_state_refresh lines; the checks routine and other routines repeatedly exited 1, with No space left on device notification failures, so no changed>0 refresh tick was observed. From 14:53 UTC onward, 46/46 retained gateway presentation builds were INFO and outcome=ok, with zero timed_out_waiters and no HTTP 504 signal; one WARN build with timed_out_waiters=1 occurred at 14:38:03 UTC shortly after restart. F11 did not converge; no scheduler restart or athena reinstall was done.

[2026-11-20T20:23:30Z · sase-1tz.4.1.11] state_refresh_memo (sase-1tz.4.1.11) adds a scheduled-only unresolved-verdict memo keyed by project/owner/source_run_id. It fingerprints the published state and timestamps, size and mtime of agent_meta.json, done.json, waiting.json, and pending_question.json, plus artifact/dismissed index generations; the persisted evidence fingerprint also hashes the dismissed observations. An unchanged preflight skips filesystem and dismissed-bundle observation; changed evidence is re-evaluated. The implementation leaves _locate_dismissed_bundles_for_run, filesystem_observations_for_run, and verdict classification untouched, so this phase does not alter the exact-identity lookup work here.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1s5.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1s5.3.md) | [sase-1s5.3](sase-1s5.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1a8--code][1] | Need phase 3 notes before F11 AFTER and close | 3 |
| read-by | [agent:research.4a.mus][2] | research next-7 ranking: dismissal lookup phase scope | 1 |
| read-by | [agent:research.8p.cld][3] | fact check agent restore failure modes for blog | 1 |
| read-by | [agent:sase-1tz.4.1.11][4] | Need the adjacent phase boundary and notes before coordinating the state refresh memo | 1 |
| read-by | [agent:sase-1tz.4.1.land][5] | Land sase-1tz.4.1: confirm relationship and summary notes from its phases | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1a8.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.8p.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.11/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.land/README.md

<!-- sase:referenced-by:end -->
