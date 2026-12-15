# Bead: sase-1hc — wait\_checks writes ready.json non-atomically and read\_ready\_result treats unreadable/partial JSON as ready

[Bead Pages](../README.md) / sase-1hc

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.40.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.40.final/README.md) · **Size:** small
**Created:** 2026-10-07 13:46:46 EDT · **Closed:** 2026-10-07 21:36:59 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-kg][1] | Canceled broader task to route artifact marker writes through an atomic-replace helper; this bug is the readiness-barrier case (ready.json plus fail-open reader) that sase-kg did not cover |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kg/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/scripts/_chop_wait_checks_run.py:287 (ready.json writer); src/sase/axe/run_agent_wait_deps.py:read_ready_result`

`wait_checks` publishes readiness with a plain `open(waiting_marker.ready_path, "w")` plus
`json.dump` (`src/sase/scripts/_chop_wait_checks_run.py:287`). The parked runner checks
`os.path.exists(ready_path)` every 2 s and then calls `read_ready_result`
(`src/sase/axe/run_agent_wait_deps.py:126-143`), which **returns True on
`json.JSONDecodeError` or `OSError`**. A runner that observes the file between creation and
complete write crosses the dependency barrier on an empty or partial file.

Reproduce: write an empty file, or one containing only `{`, to a temp `ready.json` and
call `read_ready_result(path)`. It returns `True`. (Originally reproduced by research.40
`cdx`; re-confirmed by reading the code at `aebe28de84`.)

The TUI run-now writer (`src/sase/ace/tui/actions/agents/_directive_persistence.py`,
`_write_json_file`) already writes atomically via mkstemp, fsync, and `os.replace`.

Fix:

- Route the `wait_checks` writer through an atomic helper.
- Make `read_ready_result` treat malformed or unreadable content as *not ready* (keep
  polling) rather than ready.
- Keep the cancelled-marker handling.


This is a race window, not an observed production premature launch. If hit, a waiter
launches before its dependencies are confirmed, defeating the fresh-membership
confirmation. Any effort to make wait release faster (a shorter runner poll, event wake)
widens the window, so this should land first.

## Notes

[2026-10-08T01:36:59Z · sase-1hf.land] Verified by sase-1hf.land on master 3a4178b15a: publish_ready_marker in src/sase/axe/run_agent_wait_markers.py writes ready.json via mkstemp+fsync+no-clobber os.link (first writer wins, skips when waiting.json is gone), _chop_wait_checks_run publishes through it, and read_ready_result returns False for torn/empty/non-dict/unreadable markers with legacy cancelled handling kept. tests/test_atomic_ready_marker.py covers it (passes).

## References

- file:explicit:61e0e3a4fe1ed7fbfd96ac1b

## Lineage

```mermaid
flowchart TD
    n0["sase-1hc: wait_checks writes ready.json non-atomically and read_ready_result treats unreadable/partial JSON as ready [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1hf.land][1] | Check whether task sase-1hc covers the released_by ready.json test failure fixed in this landing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md

<!-- sase:referenced-by:end -->
