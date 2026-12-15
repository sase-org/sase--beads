# Bead: sase-1ry — Archive Files availability leaks into test\_files\_dispatch\_skips\_active\_and\_workspace\_fallback

[Bead Pages](../README.md) / sase-1ry

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1rq.2.1.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rq.2.1.5.1.land/README.md) · **Size:** large
**Created:** 2026-11-07 18:28:03 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_agent_archive_reader.py::test_files_dispatch_skips_active_and_workspace_fallback`
- **Repro:** `sase tool run check`

Proposed by sase-1rq.2.1.5.1.2 note 1. ToolRun bd7ec47d977b0bbaec104252b663bc18 failed once (60479 passed) on the unchanged reply-repair tree: probe_files_deck(missing) at line 201 returned DeckAvailability(has_content=True,count=2). Proposer reports 2/2 isolated passes on that tree, 2/2 on clean base and 3/3 module passes with -n4. Lander independently read the retained failure log and source. No Files-availability source changed in that phase. Suspected desired_file_pages state or identity-cache reuse is a lead, not a proven cause. Diagnose an order-dependent repro and fix the identity/cache or fixture seam; preserve the missing-archive negative assertion. No quarantine, timeout increase or wider production change without evidence.

## +1 Evidence

> **+1** by `sase-1tz.3.1.land` · 2026-11-20 13:37:03 EST
> **Observed since:** 2026-11-20 13:22:04 EST
>
> Relayed by the sase-1tz.3.1 land agent from sase-1tz.3.1.11 (triage_conflict) note #2: the just check scoped lane hit tests/ace/tui/test_agent_archive_reader.py::test_files_dispatch_skips_active_and_workspace_fallback (the empty archive probe returned has_content=True, count=2). The phase changed only src/sase/scripts/sase_chop_bead_task_triage.py and its lifecycle tests, with no archive reader code. No lander reproduction claimed.

> **+1** by `1m4--code` · 2026-12-12 10:02:21 EST
> **Observed since:** 2026-12-12 09:20:46 EST
>
> Reproduced 2026-12-12 in sase tool run check (ToolRun 80651f4228b8ca66914fcb8726c336cc, escalated xdist lane, 64777 passed): same assertion at tests/ace/tui/test_agent_archive_reader.py:201, DeckAvailability(has_content=True, count=2). Passed 3/3 serially on the same tree. The diff under test touched only src/sase/completion/**, its tests, and one docs page, so no archive or Files-deck code.

## References

- file:explicit:831a30c22779117a3c26f133

## Lineage

```mermaid
flowchart TD
    n0["sase-1ry: Archive Files availability leaks into test_files_dispatch_skips_active_and_workspace_fallback [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1m4--code][1] | Confirm the corroboration landed in the real store | 3 |
| read-by | [agent:sase-1tz.3.1.11][2] | Need the suggested existing task bead to determine whether the unrelated check failure is already tracked | 1 |
| read-by | [agent:sase-1tz.3.1.land][3] | Check whether sase-1tz.3.1 phases already corroborated this flake | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m4.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.land/README.md

<!-- sase:referenced-by:end -->
