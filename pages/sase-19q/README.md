# Bead: sase-19q — sase revive-log --since crashes: \_resolve\_since strips tzinfo but event timestamps are tz-aware

[Bead Pages](../README.md) / sase-19q

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.2k.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2k.final/README.md) · **Size:** small
**Created:** 2026-09-25 17:32:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-19j][1] | Sibling timezone-mismatch defect (configured-tz vs host/naive datetimes); fixes touch similar datetime conventions |
| related | [bead:sase-1wy][2] | Both affect sase revive-log usefulness: 19q crashes --since queries; this bead adds the missing refusal events those queries would count |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-19j/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wy/README.md

<!-- sase:links:end -->

## Description

`sase revive-log --since <range>` always crashes with a naive-vs-aware datetime comparison.

Root cause (read in source on master d62a459a2):
- `src/sase/logs/run_log.py::_parse_event_timestamp` was changed to return tz-aware datetimes in the configured timezone (its docstring says since/until bounds come from `parse_daterange` as aware configured-tz datetimes).
- `src/sase/logs/revive_log_cli.py::_resolve_since` still does `start.replace(tzinfo=None)`, so it passes a naive `since` into `iter_revive_events`, and `ts < since` raises.

Fix: stop stripping tzinfo in `_resolve_since` (keep the aware bound), and add a CLI-level regression test for `--since`.

Found while auditing the 2026-09-25 core schema-skew outage: revive history could not be queried for the post-mortem.

---

\## Bug

- **Location:** `src/sase/logs/revive_log_cli.py::_resolve_since (vs src/sase/logs/run_log.py::_parse_event_timestamp / iter_revive_events)`

Run `sase revive-log --since -1d` -> TypeError: can't compare offset-naive and offset-aware datetimes at run_log.py iter_revive_events (`ts < since`).

Every --since query of the revive audit log fails, so revive/retry history is unavailable for incident post-mortems.

## Lineage

```mermaid
flowchart TD
    n0["sase-19q: sase revive-log --since crashes: _resolve_since strips tzinfo but event timestamps are tz-aware [ready]"]
```
