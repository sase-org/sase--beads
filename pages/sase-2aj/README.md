# Bead: sase-2aj — test\_a\_run\_waits\_until\_one\_of\_its\_agents\_starts fails on UTC hosts: it patches local\_now with the host clock

[Bead Pages](../README.md) / sase-2aj

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-2af](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-2af/README.md) · **Size:** small
**Created:** 2027-01-01 00:48:28 EST

## Description

The test replaces `sase.core.time.local_now` with `datetime.now()`, which is the host's own clock. The run's timestamps are in SASE's configured time zone (America/New_York), so on a UTC host the wait reads 7h instead of 2h (5 hours of offset in winter).

Fix: the replacement should return the naive time in the configured zone, as the real `local_now` does (`datetime.now(get_timezone()).replace(tzinfo=None)`).

The line came in with 234b2ad03e. sase-19j was the same mistake in another test file.

---

\## CI failure

- **Node:** `tests/test_bead/test_standing.py::test_a_run_waits_until_one_of_its_agents_starts`

Found in ToolRun 0c63ef3276877557943fdf349b9af6b8 while checking sase-2af. It also fails on an unmodified 2cc49fd6e9 and on 451916d594. On one tree, TZ=UTC fails and TZ=America/New_York passes.

## Lineage

```mermaid
flowchart TD
    n0["sase-2aj: test_a_run_waits_until_one_of_its_agents_starts fails on UTC hosts: it patches local_now with the host clock [open]"]
```
