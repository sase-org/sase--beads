# Bead: sase-1zf — test\_matrix\_closed\_epic\_via\_links\_panel flakes in Master Gate: closed-epic follow lands on id:alpha-open

[Bead Pages](../README.md) / sase-1zf

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6x.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6x.cld/README.md) · **Size:** large
**Created:** 2026-12-16 09:14:14 EST

## Description

Unowned intermittent Master Gate failure found while measuring which failures keep master red.

---

\## Flake report

- **Test:** `tests/ace/tui/test_link_follow_entry_points.py::test_matrix_closed_epic_via_links_panel`
- **Repro:** `just test (Master Gate sharded fast suite, Python 3.12)`

Failed in 5 of the last 45 failed Master Gate runs on master (about 11%), spread over three days, so it is a steady intermittent failure rather than one bad SHA:

- 49800484973 (a7bc52cf64, 2026-12-16 12:49Z)
- 49422538369 (936e015faa, 2026-12-14 23:45Z)
- 49409207885 (534c897997, 2026-12-14 22:29Z)
- 49218498047 (a7e4255880, 2026-12-14 05:19Z)
- 49186774661 (cbbcdae59a, 2026-12-14 00:42Z)

Assertion (tests/ace/tui/test_link_follow_entry_points.py:357):

    AssertionError: assert 'id:alpha-open' == 'id:alpha-1 id:alpha-1.*'

Following a closed epic from the Links panel sometimes lands on the open-bead query (`id:alpha-open`) instead of the epic plus its children (`id:alpha-1 id:alpha-1.*`). The likely cause is fixture bead-store or selection state that differs under the sharded parallel suite. The test file last changed 2026-11-16 (f8fc0bbf85).

Locally on athena (Python 3.14) the node passed in isolation (`pytest tests/ace/tui/test_link_follow_entry_points.py -k matrix_closed_epic`: 1 passed). Not reproduced serially. With sase-1v2 (also 5 of 45), this is one of the two most frequent intermittent reasons Master Gate stays red once the three deterministic failures (sase-1yg, sase-1xs, sase-1xt) are fixed.

## Lineage

```mermaid
flowchart TD
    n0["sase-1zf: test_matrix_closed_epic_via_links_panel flakes in Master Gate: closed-epic follow lands on id:alpha-open [open]"]
```
