# Bead: sase-1k7 — test\_agy\_warm\_probe\_skips\_version\_spawn returns status error instead of ok under a loaded check lane, passes in isolation

[Bead Pages](../README.md) / sase-1k7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md) · **Size:** large
**Created:** 2026-10-11 19:13:26 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1il][1] | Adjacent load-only usage-probe flake in the llm_provider probe tests |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1il/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/llm_provider/test_usage_capability_cache.py::test_agy_warm_probe_skips_version_spawn`
- **Repro:** `sase tool run check (scoped lane under host load)`

Proposed by sase-1jy.4 (note #2, epic sase-1jy). Check ToolRun 681db15274b695a8d9477d2b51e843cb (2026-10-11, loaded host) failed with "AssertionError: assert 'error' == 'ok'" (triaged NEW). It passed in isolation on the clean tree, and tests/llm_provider/test_usage_capability_cache.py passed in full on master d289b664a6 in the land agent's rerun. Fail rate: 1 loaded-lane failure, 0 serial failures. Root cause not investigated; sase-1il (agy usage probe four windows under load) is an adjacent node.

## Lineage

```mermaid
flowchart TD
    n0["sase-1k7: test_agy_warm_probe_skips_version_spawn returns status error instead of ok under a loaded check lane, passes in isolation [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jy.land][1] | Confirm status and links after filing follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md

<!-- sase:referenced-by:end -->
