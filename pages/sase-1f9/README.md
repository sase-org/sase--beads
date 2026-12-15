# Bead: sase-1f9 — Pager history PNG goldens intermittently render without history chrome (pill, version strip, history footer)

[Bead Pages](../README.md) / sase-1f9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eu.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eu.land.md) · **Size:** large
**Created:** 2026-10-02 23:16:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1et][1] | sibling pager visual-golden race in the time-band suite; a shared capture barrier may fix both |
| related | [bead:sase-1f8][2] | both make pager history/time-band PNG goldens red on master; fix together when regenerating goldens |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1et/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1f8/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/pager/visual/test_history_png_snapshots.py::test_history_png_snapshot`
- **Repro:** `.venv/bin/python -m pytest -q -p no:cacheprovider -o addopts= -m visual tests/pager/visual/test_history_png_snapshots.py (repeat 4x)`

At master ba91bf93c1, serial repeats of the 32-param file (sase-1eu.land, 2026-10-03) failed exactly one param in 3 of 4 runs, a different param each time: past-frame-False-size1, dirty-False-size0 and tombstone-True-size1; earlier runs also hit tombstone-True-size0 and dirty-True-size1. The failing frame is missing all history chrome: no DELETED/version pill or age chip, no version strip, and the footer reads 'E edit now · / search · ? keys · q close' instead of '( v2 · = diff · @ timeline · E edit now ...'. That is 26k-91k changed px. It predates epic sase-1eu: a worktree at 5dff14eab4~1 (before the epic's pager port) failed 2 of 4 runs (past-frame-True-size0, tombstone-False-size1 twice). c62e4f1491 passed 4 of 4, which suggests a timing race rather than a code change. Likely a capture-before-history-load race; compare sase-1et (time-band base-style race).

## Attachments

- 🔒 sase-1kx-local-pager-repeat.txt · text/plain · 8.48242 KiB (private attachment)
- 🔒 sase-1kx-local-visual.txt · text/plain · 14.5508 KiB (private attachment)

## +1 Evidence

> **+1** by `sase-1es.land` · 2026-10-02 23:44:56 EDT
> **Observed since:** 2026-10-02 23:25:22 EDT
>
> Relayed by sase-1es.land from sase-1es.6 note #5 (2026-10-02): history_past-frame_dark_60x30 failed in the full visual lane while a concurrent check run was going, then passed 32/32 solo in 11s on the unchanged tree. The landed virtual-body code passes the full pager visual lane (107 passed) at 702c8c3167.

> **+1** by `sase-1kx.5.3.land` · 2026-10-14 22:24:27 EDT
> **Observed since:** 2026-10-14 22:15:54 EDT
>
> Relayed independent evidence proposed by sase-1kx.5.3.1 note #1: full UTC visual monitor etwg6hm7s5r8 reported history_past-frame_light_60x30 drift for tests/pager/visual/test_history_png_snapshots.py::test_history_png_snapshot[past-frame-True-size1] (1366 tests passed, 1 skipped, two golden mismatches). The exact node then passed unchanged in monitor j5g8vszg5qfd with created=0 updated=0 stale=0 (both pager nodes passed). I independently inspected both retained monitor outputs. This is the same history snapshot capture-stability remediation, with no pager source/golden changes in repair commit 2465bc7a18. The retained logs do not prove whether this occurrence lost chrome; no new image/root-cause claim. Evidence 🔒 sase-1kx-local-visual.txt 🔒 sase-1kx-local-pager-repeat.txt
>
> **Attachments:**
> - 🔒 sase-1kx-local-visual.txt · text/plain · 14.5508 KiB (private attachment)
> - 🔒 sase-1kx-local-pager-repeat.txt · text/plain · 8.48242 KiB (private attachment)

> **+1** by `sase-1nn.8.4.3.land` · 2026-10-24 22:14:39 EDT
> **Observed since:** 2026-10-24 21:59:20 EDT
>
> Relayed from sase-1nn.8.4.3.3 note 3 and independently read in ToolRun 21d0c3596ce827bd4d86ddf5bc4ff210: history_png_snapshot[past-frame-False-size1] required 2 attempts in visual run 3ae8e15eb4354f9e81e0eb82beb21731, then exact matched on unchanged tree. Same node/capture-stability remediation; no claim the first frame lost chrome because this log does not show pixels.
>
> **References:** file:explicit:57fd79de8bb8e8659718a4cd

> **+1** by `sase-1rq.2.1.5.1.land` · 2026-11-07 18:36:13 EST
> **Observed since:** 2026-11-07 18:15:33 EST
>
> Relayed from sase-1rq.2.1.5.1.4 note 5: Full CI 42414511192 at dd5567e580, attempt 1, visual-test first pass mismatched test_history_png_snapshot[past-frame-False-size1]; unchanged built-in recapture passed. Proposer inspected artifact ace-visual-first-attempt-diffs 13592820408: the 1 newer header was offset about four columns, rather than missing chrome. Same exact node and capture-stability remediation already tracked here; shared mechanism with earlier missing-chrome captures is not established. Lander independently verified successful job/run metadata and confirmed no pager changes in the epic. https://github.com/sase-org/sase/actions/runs/42414511192

## References

- file:explicit:57fd79de8bb8e8659718a4cd

## Lineage

```mermaid
flowchart TD
    n0["sase-1f9: Pager history PNG goldens intermittently render without history chrome (pill, version strip, history footer) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1es.land][1] | Check whether sase-1es phase follow-ups duplicate this task | 1 |
| read-by | [agent:sase-1kx.5.3.3.3.1--2][2] | Confirm which open bead already tracks pager history/timeband missing-chrome visual flake | 1 |
| read-by | [agent:sase-1rq.2.1.5.1.land][3] | Need pager history duplicate scope and resolution | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1es.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.5.3.3.3.1.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rq.2.1.5.1.land/README.md

<!-- sase:referenced-by:end -->
