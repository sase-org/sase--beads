# Bead: sase-1xs — test\_contention\_shards fails on every push: ShardScheduling rejects the new pytest-xdist group\_names argument

[Bead Pages](../README.md) / sase-1xs

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** small
**Created:** 2026-12-12 20:57:38 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1yg][1] | Another standing Master Gate failure |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yg/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/test_contention_shards.py::test_a_real_sharded_xdist_run_imports_and_runs_every_file_exactly_once`

It failed in all six Master Gate runs checked from 49027151048 to 49052042422, and in baseline run 48986072266. The log shows: TypeError: ShardScheduling.add_node_collection() takes 3 positional arguments but 4 were given. The pytest-xdist installed in CI now passes group_names. It passes in a local venv with an older xdist. The real sharded contention lane uses the same scheduler, so it is likely affected too.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xs: test_contention_shards fails on every push: ShardScheduling rejects the new pytest-xdist group_names argument [ready]"]
```
