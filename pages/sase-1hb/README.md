# Bead: sase-1hb — waits-lane fs trigger globs month shards, so done.json/waiting.json writes never fire wait\_checks or bead\_claim\_checks

[Bead Pages](../README.md) / sase-1hb

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.40.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.40.final/README.md) · **Size:** small
**Created:** 2026-10-07 13:46:37 EDT · **Closed:** 2026-10-07 21:37:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hd][1] | Both slow wait_checks: the blind trigger delays when it runs, and the dead-waiter scan makes each run ~29s; a fast pulse-driven cadence needs both fixed |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hd/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/default_config.yml waits routine (wait_checks, bead_claim_checks fs trigger glob */artifacts/ace-run/*); src/sase/axe/chop_policy_snapshots.py:_fs_watch_token`

The shipped `waits` routine gives `wait_checks` and `bead_claim_checks` an `fs` trigger on
`{path: projects, glob: "*/artifacts/ace-run/*"}` with `max_quiet: "120s"`
(`src/sase/default_config.yml:1326-1376`). `_fs_watch_token`
(`src/sase/axe/chop_policy_snapshots.py`) records only a shallow
`name:mtime:size:child_count` per glob match. Canonical runs are day-sharded
(`ace-run/YYYYMM/DD/<timestamp>/`), so the glob matches **month shards** (plus hidden lock
files), and `done.json` / `waiting.json` writes never change the token.

Reproduce on athena (2026-10-07):

1. `stat -c '%n %y' ~/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202610 ~/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202610/07`
   gives month 00:13:32 vs day 13:37:33. Runs completing all day never move the watched mtime.
2. Of the 11 newest `~/.sase/axe/lumberjacks/waits/chops/wait_checks/runs/*.json`, 8 were
   `skipped: watched paths unchanged and within max_quiet`.
3. The glob matches 2,365 entries, of which at least 2,334 are hidden
   `..monitor-start-*`, `..gate-shell-*`, and `..gate-turn-*` lock files. The job therefore
   fires only on `max_quiet` or incidental lock churn.
4. October runner logs (`~/.sase/workflows/202610/*.txt`): 304 dependency waits were
   released by "runner fallback (ready.json not observed)" vs 68 via `ready.json`.

`tests/test_axe_default_chop_triggers.py` hides the bug by creating the run directory
directly under the month shard. `docs/axe.md` still says an idle tick re-scans "when a
project gains a new agent artifact".

Suggested fix (research recommendation, Phase 1 step 2):

- Add `{path: projects, glob: "*/artifacts/.ace_refresh_pulse"}` to both triggers.
  `write_done_marker_and_update_index` already touches that pulse.
- Make `write_waiting_marker` touch it too.
- Drop or narrow the `ace-run/*` entry.
- Fix the test fixture to use the real `YYYYMM/DD/<run>` layout, and fix the docs.

Do not deepen the glob: that would stat all of history every tick.


`wait_checks` is effectively a 120 s-backstop job, so about 82% of October dependency
waits were released by the parked runner's 60 s fallback. Measured release latency is
p50 ~21–33 s, p90 ~58 s after the dependency session finished, against an advertised
10 s lane. Every fallback pass is also a ~5 s full project index build per parked runner
per minute.

## Notes

[2026-10-08T01:37:06Z · sase-1hf.land] Verified by sase-1hf.land on master 3a4178b15a: wait_checks (now in the agent_waits routine) and bead_claim_checks watch {path: projects, glob: '*/artifacts/.ace_refresh_pulse'} with max_quiet 120s; write_waiting_marker and the TUI wait editor touch the project pulse for dependency-carrying markers only; trigger tests use the real ace-run/YYYYMM/DD/<run> layout; docs/axe.md describes the pulse. The done.json writer audit is recorded on sase-1hf.2 note #1.

## References

- file:explicit:61e0e3a4fe1ed7fbfd96ac1b

## Lineage

```mermaid
flowchart TD
    n0["sase-1hb: waits-lane fs trigger globs month shards, so done.json/waiting.json writes never fire wait_checks or bead_claim_checks [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1hf.land][1] | Confirm sase-1hf landing covers this task's full scope before closing it | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md

<!-- sase:referenced-by:end -->
