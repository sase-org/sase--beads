# Bead: sase-ck — Fix fast-path create attribution regression test

[Bead Pages](../README.md) / sase-ck

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.qg.f0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.qg.f0.md)
**Created:** 2026-07-31 13:09:23 EDT · **Closed:** 2026-08-01 07:18:14 EDT

## Description

Discovered while verifying the glyph-only compact bead-row change. The command `uv run pytest tests/main/test_bead_fast_path.py::test_bead_create_dispatch_records_acting_agent_as_created_by -q` fails reproducibly: the created task has `created_by == ""` instead of `globalize_owned_agent_name("q8--code")`. This appears unrelated to the glyph-only output change; the only touched line in `tests/main/test_bead_fast_path.py` is a docstring for the list defer test.

## Notes

[2026-08-01T11:18:14Z · qv] Closed during open task-bead audit on master d462e97bb. The exact regression node uv run pytest tests/main/test_bead_fast_path.py::test_bead_create_dispatch_records_acting_agent_as_created_by -q passed. The relevant attribution/routing fixes 4fd54a967 and 3a98c68df predate this audit, so the reported failure is stale on current master.

## Lineage

```mermaid
flowchart TD
    n0["sase-ck: Fix fast-path create attribution regression test [closed]"]
```
