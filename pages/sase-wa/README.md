# Bead: sase-wa — test\_plan\_file\_mode\_archives\_prompt\_link hardcodes month '202608' in a prompt path fixture

[Bead Pages](../README.md) / sase-wa

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-w2.4` · **Size:** small
**Created:** 2026-09-03 17:24:42 EDT · **Closed:** 2026-09-18 14:52:08 EDT

## Description

Discovered as a pre-existing failure while running just check/just test-scoped for unrelated plan 202609/v2_adoption_unwedges_v1.md; not caused by that plan's diff.

---

\## Bug

- **Location:** `tests/test_bead/test_cli_work_from_plan_store.py::test_plan_file_mode_archives_prompt_link_per_expect_prompt_snapshot`

.venv/bin/python -m pytest 'tests/test_bead/test_cli_work_from_plan_store.py::test_plan_file_mode_archives_prompt_link_per_expect_prompt_snapshot[True]' -x -q

The test's Resolver.prompt_url asserts prompt_ref == "prompts/202608/rollout.md" and archive_plan_file now derives the current month's prompt path (prompts/202609/rollout.md, since today is 2026-09-03), so the assertion inside the resolver fails and is wrapped into PlanFileWorkError. Fix: derive the expected month dynamically (e.g. from a frozen/injected clock or datetime.now(UTC).strftime("%Y%m")) instead of the hardcoded literal '202608'.

## Lineage

```mermaid
flowchart TD
    n0["sase-wa: test_plan_file_mode_archives_prompt_link hardcodes month '202608' in a prompt path fixture [closed]"]
```
