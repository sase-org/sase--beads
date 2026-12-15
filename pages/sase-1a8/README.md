# Bead: sase-1a8 — test\_ace\_page\_group\_rejects\_overlapping\_checkouts leaks focus only under full-lane load

[Bead Pages](../README.md) / sase-1a8

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0sp--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0sp.md) · **Size:** large
**Created:** 2026-09-25 21:31:59 EDT · **Closed:** 2026-10-29 01:35:25 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1kf][1] | Sibling tests/test_ace_testing.py AcePage isolation flake (focus leak) in the same file |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kf/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/test_ace_testing.py::test_ace_page_group_rejects_overlapping_checkouts`
- **Repro:** `.venv/bin/python -m pytest tests/test_ace_testing.py::test_ace_page_group_rejects_overlapping_checkouts -q -p no:randomly`

Failed once in the full 3-worker `just check` lane (`AcePageGroup isolation
leak(s): focus expected ('CommitsTimeline', 'stitches-timeline'), got None`,
plus a `NoMatches: #stitches-timeline` TUI error) while the host sat at load1
30-45 over a 32-minute suite run, then passed on the same tree in a focused
rerun (part of a 21-passed focused batch in ~24s). Load-timing flake; no code
overlap with the monitor_failed_count_leak diff under verification (status
buckets only, no focus/widget structure).

Observed at HEAD `eba6b80d0` during monitored `just check` run `5gky1hb2f6rp`
(tool run `f612c7e28035a677677bc1779111476b`).

---

\## Flake report

- **Test:** `tests/test_ace_testing.py::test_ace_page_group_rejects_overlapping_checkouts`
- **Repro:** `.venv/bin/python -m pytest tests/test_ace_testing.py::test_ace_page_group_rejects_overlapping_checkouts -q -p no:randomly`

Fail rate 1/2 observed: failed once in the full 3-worker lane at load1 30-45 (focus isolation leak, expected CommitsTimeline got None), passed once focused on the identical tree (~24s batch). Serial focused rerun passes; parallel full-lane run fails.

## +1 Evidence

> **+1** by `sase-1ev.land` · 2026-10-03 07:09:44 EDT
> **Observed since:** 2026-10-03 05:09:21 EDT
>
> Seen again by the sase-1ev land agent in sase tool run check 9c299cefca56681b54ce3beac6555f82 (scoped lane under full parallel load, 2026-10-03): AcePageGroup isolation leak 'focus: expected (CommitsTimeline, stitches-timeline), got None' plus NoMatches '#stitches-timeline' from the link rail refresh; tests/test_ace_testing.py -k ace_page_group then passed 3/3 in isolation on the same tree. No memory-history code in the trace.

> **+1** by `sase-1ex.land` · 2026-10-03 12:15:05 EDT
> **Observed since:** 2026-10-03 11:46:35 EDT
>
> Relayed by sase-1ex.land from phase sase-1ex.5 (note #4, agent sase-1ex.5--1, 2026-10-03): tests/test_ace_testing.py::test_ace_page_group_rejects_overlapping_checkouts flaked once under the full parallel check lane with the same focus isolation leak (expected CommitsTimeline/stitches-timeline, got None). It then passed in isolation (8s) and the full file passed serially (37 passed) on the same tree. The watcher-growth diff under verification touched no focus or widget code.

## References

- file:monitor-retained-log:5gky1hb2f6rp

## Lineage

```mermaid
flowchart TD
    n0["sase-1a8: test_ace_page_group_rejects_overlapping_checkouts leaks focus only under full-lane load [closed]"]
```
