# Bead: sase-1u3 — Symvision flags LaunchPromptContext as public although it is file-local

[Bead Pages](../README.md) / sase-1u3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-a8.test\_launchable\_mru.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-a8.test_launchable_mru.0/README.md) · **Size:** small
**Created:** 2026-11-19 19:22:12 EST · **Closed:** 2026-11-20 07:48:20 EST

## Description

On HEAD a65988db8e8389696270d840d756b45ec54479f0, `sase tool run check` exits at `lint (symvision)` with a NEW finding for `LaunchPromptContext` in `src/sase/axe/run_agent_runner_setup_prompt.py`. The class is referenced only within its defining module (the `launch_context` type and factory return), so it should be private while preserving its local use. The same finding appeared in two separate `just _lint-symvision` runs; the separate `OutboxGroup` finding was triaged KNOWN and is out of scope.

---

\## CI failure

- **Node:** `lint (symvision)::LaunchPromptContext`

Two separate just _lint-symvision runs on this SHA and the requested sase tool run check all report the same unused-public symbol, making this deterministic rather than intermittent.

## Notes

[2026-11-20T12:48:20Z · sase-1tz.2.1.land] Already fixed on master: fb85972f27 (sase-1tz.2.1.5 repair) renamed the class to _LaunchPromptContext in src/sase/axe/run_agent_runner_setup_prompt.py. Verified during the sase-1tz.2.1 landing: sase tool run check 611a9c52ef59c4182f7fbcfb5bed6056 passes lint (symvision) with no LaunchPromptContext finding, and scheduled Full CI 44667422061 symvision reports only OutboxGroup (fixed by the sase-1tz.2.1 land commit).

## References

- file:explicit:8fe8de004577e2363116bde7

## Lineage

```mermaid
flowchart TD
    n0["sase-1u3: Symvision flags LaunchPromptContext as public although it is file-local [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1tz.2.1.5--2][1] | Determine whether the current OutboxGroup Symvision failure is the same defect or a duplicate report | 1 |
| read-by | [agent:sase-1tz.2.1.land][2] | Check task tracking the OutboxGroup symvision finding | 2 |
| read-by | [agent:toobig-a8.test_launchable_mru.0][3] | Review the new symvision CI-failure task before making it ready | 2 |
| read-by | [agent:toobig-aa.test_checks_agent_publication.0][4] | Check whether it already covers the OutboxGroup symvision finding | 1 |
| read-by | [agent:toobig-aa.test_commit_publication_bounded_drain.0][5] | Check whether this symvision task already covers the OutboxGroup finding | 1 |
| read-by | [agent:toobig-aa.test_skill_uses_loader.0][6] | Check whether it already covers OutboxGroup symvision finding | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.5.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-a8.test_launchable_mru.0/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-aa.test_checks_agent_publication.0/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-aa.test_commit_publication_bounded_drain.0/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-aa.test_skill_uses_loader.0/README.md

<!-- sase:referenced-by:end -->
