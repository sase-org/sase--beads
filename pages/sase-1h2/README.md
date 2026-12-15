# Bead: sase-1h2 — Cold import of sase.history.prompt\_store\_mutations raises circular ImportError and breaks LaunchApproval dispatch

[Bead Pages](../README.md) / sase-1h2

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1gu.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1gu.land.md) · **Size:** small
**Created:** 2026-10-06 11:11:20 EDT · **Closed:** 2026-10-08 10:22:24 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/close_top_ten_impact_task_beads.md][1] | Rank 2. Break the prompt_store_mutations import cycle. |
| related | [bead:sase-1cf][2] | Same add_or_update_prompt write path in sase.history; a fix touching the prompt_store/mutations split may collide |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/close_top_ten_impact_task_beads.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1cf/README.md

<!-- sase:links:end -->

## Description

Proposed by epic phase sase-1gu.6 (PROPOSED FOLLOW-UP note #2); triaged by the sase-1gu land agent. Not caused by epic sase-1gu: the causal commit ad7f3a19a3 belongs to the closed epic sase-1d8.

Independent reproduction by the sase-1gu land agent on 2026-10-06 at origin/master 17c7f66bb3: `.venv/bin/python -c "import sase.history.prompt_store_mutations"` still raises the ImportError. Importing `sase.history.prompt_store` first succeeds.

---

\## Bug

- **Location:** `src/sase/history/prompt_store_mutations.py:9 <-> src/sase/history/prompt_store.py:477 (lazy callers src/sase/agent/launch_cwd_agents.py:67, launch_cwd_bead_work.py:72)`

Run from a sase checkout at origin/master 17c7f66bb3:

\```bash
.venv/bin/python -c "import sase.history.prompt_store_mutations"
\```

Result: `ImportError: cannot import name 'add_or_update_prompt' from partially initialized module 'sase.history.prompt_store_mutations' (most likely due to a circular import)`.

Root cause: `src/sase/history/prompt_store_mutations.py` line 9 does `from sase.history import prompt_store as store`, and the bottom of `src/sase/history/prompt_store.py` (line ~477) does `from sase.history.prompt_store_mutations import add_or_update_prompt, record_failed_launch_prompt, rewrite_prompt_text_exact`. If `prompt_store` is imported first, everything works. If `prompt_store_mutations` is imported first, `prompt_store` runs its trailing import against a half-built mutations module and fails. The lazy callers `src/sase/agent/launch_cwd_agents.py:67` and `src/sase/agent/launch_cwd_bead_work.py:72` do `from sase.history.prompt_store_mutations import effective_prompt_origin`. They were added in ad7f3a19a3 (2026-09-30, sase-1d8.1). In any process that has not already imported `prompt_store`, those calls hit the failing import order.

Fix direction: make the import order-independent, either by having the mutations module avoid the eager facade import at module load or by having the lazy callers import through `sase.history.prompt_store` first. Then add a regression test that imports `sase.history.prompt_store_mutations` in a fresh interpreter (subprocess) and launches through `launch_cwd_agents`.


LaunchApproval dispatch is broken whenever the dispatching process has not already imported `sase.history.prompt_store`. LaunchApproval launch-ac9ca583-8595-4bc8-90cd-42b631170bbe was answered Approve but dispatch_status=failed with this ImportError, so the approved agents never launched. That blocked the E1 (sase-1gu) acceptance probes requested through /sase_run. Any /sase_run or bead-work launch that reaches these lazy imports in a cold process can fail the same way.

## Notes

[2026-10-08T14:22:24Z · sase-1i5.2] Fixed by phase sase-1i5.2: removed the module-level 'from sase.history import prompt_store as store' from src/sase/history/prompt_store_mutations.py (now TYPE_CHECKING-only) and added call-time facade imports in the 5 writer functions, so either module can be imported first. Verified: bead repro '.venv/bin/python -c "import sase.history.prompt_store_mutations"' succeeds cold; store-first and lazy-caller-first orders (launch_cwd_agents, launch_cwd_bead_work, launch_provenance) also succeed; new tests/history/test_prompt_store_import_cycle.py 5 passed; full tests/history/ 484 passed; check lint gates green (remaining check test failures reproduce identically on clean base, noted as PROPOSED FOLLOW-UP on sase-1i5.2).

## Lineage

```mermaid
flowchart TD
    n0["sase-1h2: Cold import of sase.history.prompt_store_mutations raises circular ImportError and breaks LaunchApproval dispatch [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3u.gem][1] | profile test | 4 |
| read-by | [agent:research.3y.cdx][2] | Independently reproduce default link expansion failure reported by sase-1gs | 3 |
| read-by | [agent:research.3y.cld][3] | Audit of task beads created in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][4] | Audit recently created task beads for 48h impact ranking | 1 |
| read-by | [agent:sase-1i5.2][5] | Need repro and scope for prompt-store-cycle phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3u.gem/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i5.2/README.md

<!-- sase:referenced-by:end -->
