# Bead: sase-1wc — toobig: tests/llm\_provider/test\_agy\_stream.py is 1037 lines, failing just lint on master

[Bead Pages](../README.md) / sase-1wc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1w8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md) · **Size:** small
**Created:** 2026-12-01 21:36:34 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1w3][1] | Closed agy streaming epic whose land commit 650adbf3db grew test_agy_stream.py past the toobig limit |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1w3/README.md

<!-- sase:links:end -->

## Description

`just lint` fails at its final stage, `just _lint-toobig`, on master 458090dfcd:

    ERROR: VIOLATION: tests/llm_provider/test_agy_stream.py has 1037 lines (limit: 1000)

Root cause: commit 650adbf3db ("fix(agy): preserve salvage, usage, and decoder state through
teardown", the sase-1w3 land agent) added 299 lines to `tests/llm_provider/test_agy_stream.py`,
pushing it past the 1,000-line toobig limit. sase-1w3 is already closed, so nothing owns the
split. Every earlier lint stage (ruff, mypy, symvision, docs-lint, footprint, completion spec)
passes on the same tree.

Fix: split `tests/llm_provider/test_agy_stream.py` into focused sibling modules (for example
parser/event decoding vs. teardown/salvage/watchdog coverage), keeping every test and its
fixtures/import behavior intact, then rerun `just _lint-toobig` and the moved tests. Watch
`src/sase/llm_provider/_subprocess_agy_stream.py` (808 lines, info threshold) but do not split
source unless needed.

Found by the sase-1w8 land agent while verifying the composer-placeholder epic; unrelated to
sase-1w8's changes.

---

\## CI failure

- **Node:** `just _lint-toobig (tests/llm_provider/test_agy_stream.py)`

toobig compares static line counts to a fixed 1,000-line limit; the file is 1,037 lines on master, so the violation is deterministic and independent of timing or load.

## Lineage

```mermaid
flowchart TD
    n0["sase-1wc: toobig: tests/llm_provider/test_agy_stream.py is 1037 lines, failing just lint on master [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Confirm whether reported CI reds still reproduce | 1 |
| read-by | [agent:research.6j.grk][2] | Need CI-blocking and correctness bug evidence for ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md

<!-- sase:referenced-by:end -->
