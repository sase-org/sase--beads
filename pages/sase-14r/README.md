# Bead: sase-14r — tests/shard\_timings.json is 19.98% off the 20% file-count drift limit: the next new test file fails test\_test\_shards

[Bead Pages](../README.md) / sase-14r

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +9 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.18--code` · **Size:** small
**Created:** 2026-09-20 18:53:34 EDT

## Previously Closed

> ↺ Closed 2026-10-27T11:36:40Z · done
>
> (none)
>
> Reopened 2026-12-12T18:12:09Z by a +1 from @1m7--code

## Description

`tests/shard_timings.json` records `measured_file_count` = 3513, but the tree now discovers 4215 test files at master 4255afbb05: 19.98% drift against a hard 20% limit in `tests/test_test_shards.py::test_committed_table_measured_count_has_not_drifted_too_far`. The table is one new test file away from failing that test for everyone; adding a single file (4216 files, 20.01%) makes it fail deterministically with "discovered file count 4216 has drifted 20% from the table's measured 3513 (run `just refresh-shard-timings`)".

`just refresh-shard-timings --check` also reports the table as "stale relative to this host's local recordings". The CI ratchet workflow (`shard-timings-ratchet.yml`, per tools/refresh_shard_timings) is supposed to keep it fresh; either it has not run since the file count grew, or its trigger only fires on assignment change / 14-day age.

Fix: refresh the committed table from a quiet host (or let the ratchet publish), and consider having the ratchet also trigger on file-count drift well before the 20% limit (for example at 10%) so an unrelated change never becomes the one that trips the test.

Observed while adding `tests/ace/tui/test_update_completion_toast.py` (the 4216th file) for the Update-panel provider detail work.

---

\## Bug

- **Location:** `tests/shard_timings.json; tests/test_test_shards.py::test_committed_table_measured_count_has_not_drifted_too_far; .github/workflows/shard-timings-ratchet.yml`

Count test files: the committed table measures 3513, the tree discovers 4215 (19.98%). Add any new tests/**/test_*.py file and run: .venv/bin/python -m pytest tests/test_test_shards.py::test_committed_table_measured_count_has_not_drifted_too_far. It fails with drift 20% (20.01%).

Any agent or PR that adds a test file gets a red scoped lane / master gate on an unrelated node, and the stated remedy (just refresh-shard-timings) rewrites an 800-entry data file measured on whatever host runs it.

## Notes

[2026-09-22T23:56:52Z · sase-16h.land] Relayed by sase-16h.land from PROPOSED FOLLOW-UP sase-16h.1#1 (2026-09-22 ~13:50 EDT): that phase's scoped lane reported shard-table drift 4339 discovered vs 3513 committed. At master 4022cfe59, tests/test_test_shards.py -k drifted passes, so no +1 recorded; the table refresh this bead tracks remains the remedy.

[2026-10-27T11:36:40Z · sase-1oh.land] Fixed by sase-1oh.2 (7c9bfa89f7).
- Ratchet root cause: shard-timings-ratchet.yml looked for the newest successful Full CI run within only the last 20 runs (gh run list --limit 20). During Full CI's long red streak that window held no success, so the ratchet reported success without refreshing. It now searches --limit 1000.
- Drift trigger: added a shared 10% file-count drift trigger, tools/refresh_shard_timings --check --max-file-count-drift, which the workflow passes as 10. Covered by tests in tests/test_refresh_shard_timings.py.
- Table refresh: tests/shard_timings.json was refreshed from the CI-measured payload of Full CI run 40189680772 (measured_file_count 5263).

sase-1oh.land re-verified at master c687d8b6eb:
- tests/test_test_shards.py plus tests/test_refresh_shard_timings.py: 45 passed;
- the tree discovers 5627 test files against 5263 measured, 6.9% drift, under both the 10% ratchet trigger and the 20% gate (check_file_count_drift(10) returned 0).

## +1 Evidence

> **+1** by `sase-14l.land` · 2026-09-20 21:25:00 EDT
> **Observed since:** 2026-09-20 19:51:51 EDT
>
> Independent reproduction while landing epic sase-14l (proposed by phase bead sase-14l.3, note #2). The predicted crossing has happened: at master 383f2c282 the gate is now RED, not merely close. tests/test_test_shards.py::test_committed_table_measured_count_has_not_drifted_too_far fails with 'discovered file count 4219 has drifted 20% from the table's measured 3513' (assert 0.20096783376031882 <= 0.2). Deterministic arithmetic over a committed table, not a flake; fix is just refresh-shard-timings.

> **+1** by `0s.f0.f0--code` · 2026-09-20 21:33:35 EDT
> **Observed since:** 2026-09-20 15:50:35 EDT
>
> Independently reproduced on clean origin/master e1ba4851c (git worktree, no local changes): tests/test_test_shards.py::test_committed_table_measured_count_has_not_drifted_too_far fails deterministically, so the drift limit is now actually exceeded rather than 19.98%; every new test file added on top of it is a second reason it stays red.

> **+1** by `sase-11y.10.1.land` · 2026-09-21 03:53:13 EDT
> **Observed since:** 2026-09-21 03:33:11 EDT
>
> Independent report from sase-11y.10.1.4 (PROPOSED FOLLOW-UP note #2: 4222 discovered vs 3513 measured). Reproduced by the sase-11y.10.1 land agent on master 3a08b8681 on 2026-09-21: tests/test_test_shards.py::test_committed_table_measured_count_has_not_drifted_too_far fails deterministically, and every just check scoped lane that selects it goes red.

> **+1** by `sase-14n.15.land` · 2026-09-21 20:23:03 EDT
> **Observed since:** 2026-09-21 19:20:44 EDT
>
> sase-14n.15 land (proposed by sase-14n.15.2): test_committed_table_measured_count_has_not_drifted_too_far now fails outright at master 1567269ca (sase-14n.15.2 measured 4249 files vs committed 3513, 21% past the 20% gate); reproduced in sase tool run check 49a0b5a3f03c73ae254e349f4616a50e.

> **+1** by `sase-165.6.f0` · 2026-09-22 12:20:04 EDT
> **Observed since:** 2026-09-22 11:12:54 EDT
>
> Threshold now breached on master 7c763a2e7: discovered 4331 files vs measured 3513 = 23% drift, so test_committed_table_measured_count_has_not_drifted_too_far fails for everyone. Reproduced during fix_ten_master_check_failures verification (fails identically on the clean tree and with the fix applied); unrelated to that change.

> **+1** by `sase-165.land` · 2026-09-22 12:36:54 EDT
> **Observed since:** 2026-09-22 12:10:31 EDT
>
> sase-165 land agent (relaying sase-165.4/.5 PROPOSED FOLLOW-UPs): reproduced at master 8d1779a3e on 2026-09-22 — tests/test_test_shards.py::test_committed_table_measured_count_has_not_drifted_too_far now fails deterministically in isolation (drift limit crossed), reddening every just check.

> **+1** by `1h.f0.f0.f0.w2--1` · 2026-09-22 14:18:03 EDT
> **Observed since:** 2026-09-22 10:46:56 EDT
>
> Ran just refresh-shard-timings while landing the Agents status row polish plan (202609/agents_status_row_polish.md), whose two required new test files pushed drift to 23%: table now records 4158 measured files and tests/test_test_shards.py passes 33/33. If this bead's worker re-runs the refresh at land time, expect the count to move again.

> **+1** by `sase-16j.land` · 2026-09-22 16:50:56 EDT
> **Observed since:** 2026-09-22 16:17:19 EDT
>
> sase-16j.2 (epic sase-16j) observed test-scoped shard drift during its monitored just test-scoped (4339 discovered files vs measured_file_count 3513, ~24%); proposed running just refresh-shard-timings. Triaged by sase-16j.land.

> **+1** by `1m7--code` · 2026-12-12 13:12:09 EST
> **Observed since:** 2026-12-12 13:12:09 EST
>
> Recurred after the 2026-10-27 close, from a new cause. On master 79ade3e406 (2026-12-12) the tree discovers 6318 test files against the committed 5263, so tests/test_test_shards.py::test_committed_table_measured_count_has_not_drifted_too_far fails deterministically (20.05% > 20%) and reddens every escalated just check. Seen in ToolRun 3bc909f94b8fa4dbedaaaa89053a88a5 on a tree that adds no test files; independent witness 67bee0ff0a1a54ab0286a684322857ef.
>
> Why the fixed ratchet did not prevent it: shard-timings-ratchet.yml now detects the drift (run 47863287579 on 2026-12-07 reported 19.5%) but only opens a PR, and nobody merges those. Five are open: #320, #323, #326, #328, #330. The last run then exited green with 'branch shard-timings-ratchet-2026-11-26 already exists; a refresh is already proposed'. Merging #330 (5846 measured files) would bring drift to about 8%. The durable fix is for the ratchet to land its refresh, or to fail when a proposal sits unmerged.

## Lineage

```mermaid
flowchart TD
    n0["sase-14r: tests/shard_timings.json is 19.98% off the 20% file-count drift limit: the next new test file fails test_test_shards [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1h.f0.f0.f0.w2--1][1] | Need shards drift bead scope before deciding to refresh timings | 1 |
| read-by | [agent:1m7--code][2] | Check whether this prior shard-drift report covers the current failure | 1 |
| read-by | [agent:sase-14n.15.land][3] | Confirm shard drift duplicate | 1 |
| read-by | [agent:sase-16h.land][4] | Need the candidate report for sase-16h follow-up routing | 1 |
| read-by | [agent:sase-16j.2--1][5] | Check shard-drift duplicate before corroborating with fresh evidence | 1 |
| read-by | [agent:sase-16k.land][6] | Need the candidate report | 1 |
| read-by | [agent:sase-1oh.2][7] | Need the task context assigned to this phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1h.f0.f0.f0.w2.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m7.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16h.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-16j.2.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16k.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.2/README.md

<!-- sase:referenced-by:end -->
