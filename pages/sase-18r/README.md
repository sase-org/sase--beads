# Bead: sase-18r — just check fails at lint (test waits): tests/test\_sase\_core\_wheel\_cache\_tool.py:490 fixed sleep missing pragma

[Bead Pages](../README.md) / sase-18r

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-18i.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-18i.land.md) · **Size:** small
**Created:** 2026-09-24 22:18:30 EDT · **Closed:** 2026-10-26 13:53:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-zh][1] | Same _lint-test-waits gate and failure class (fixed-sleep-missing-pragma) in a different test file |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-zh/README.md

<!-- sase:links:end -->

## Description

`just check` fails at `lint (test waits)` (`just _lint-test-waits`, `tools/check_test_wait_helpers`) with:

\```
tests/test_sase_core_wheel_cache_tool.py:490: fixed-sleep-missing-pragma
\```

Line 490 is the `time.sleep(0.01)` inside the `while not counter.exists() and time.monotonic() < deadline:` poll loop. The gate says positive literal test sleeps must carry an inline `# sase-test-wait: <reason>` pragma or be replaced by an observable wait. The file was last touched by adebe400d ("cache xprompt lsp build artifacts").

Found while verifying an unrelated plan-approval tale at master 4858f20a2. It fails deterministically and is independent of the tale's diff, which touches no test-wait code. `just check` stops earlier at the mypy gate on a separate bug, so run `just _lint-test-waits` directly to see this one.

---

\## CI failure

- **Node:** `lint (test waits): tests/test_sase_core_wheel_cache_tool.py:490 fixed-sleep-missing-pragma`

Deterministic static lint finding on a literal time.sleep(0.01) with no pragma; tools/check_test_wait_helpers reports the same file:line on every run and no local change touches test-wait code.

## Notes

[2026-10-26T17:53:16Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The poll sleep now carries '# sase-test-wait: polls for fake cargo start marker' (tests/test_sase_core_wheel_cache_tool.py:536); tools/check_test_wait_helpers exits 0 on HEAD.

## +1 Evidence

> **+1** by `sase-18g.land` · 2026-09-24 23:09:52 EDT
> **Observed since:** 2026-09-24 21:28:45 EDT
>
> Independent repro by sase-18g.land: just _lint-test-waits at eb6407355 reports tests/test_sase_core_wheel_cache_tool.py:490 fixed-sleep-missing-pragma; unrelated to the sase-18g diff.

## Lineage

```mermaid
flowchart TD
    n0["sase-18r: just check fails at lint (test waits): tests/test_sase_core_wheel_cache_tool.py:490 fixed sleep missing pragma [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-9m.agent_artifact_run_trash.0][1] | Need to judge whether the hijack e2e test-waits failure is a semantic duplicate | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9m.agent_artifact_run_trash.0/README.md

<!-- sase:referenced-by:end -->
