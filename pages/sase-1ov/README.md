# Bead: sase-1ov — test\_agent\_load\_cli JSON tests hardcode machine=athena without pinning local\_machine\_label

[Bead Pages](../README.md) / sase-1ov

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.ak--1` · **Size:** small
**Created:** 2026-10-27 09:41:55 EDT · **Closed:** 2026-10-31 05:14:56 EDT

## Description

Sibling test_json_shape_carries_report_provenance_and_metadata fails the same way. Pin local_machine_label like tests/test_machine_capacity_report.py, or assert against the live label.

---

\## CI failure

- **Node:** `tests/test_agent_load_cli.py::test_cli_json_flag_emits_exact_report`

Fails whenever local_machine_label() is not athena. tests/test_machine_capacity_report.py pins athena with an autouse monkeypatch; test_agent_load_cli.py does not. Reproduced twice on apollo: ToolRun d243f53ccbb10c66be61de95c7d973bd and a focused pytest on unmodified master c687d8b6eb. Sibling test_json_shape_carries_report_provenance_and_metadata fails the same way.

## Notes

[2026-10-31T09:14:56Z · sase-1q2.land] Resolved by sase-1q2.3 commit 3f9fe9c107: tests/test_agent_load_cli.py now asserts payload machine == local_machine_label() (lines 201, 224). Master Gate 41185361724 at eec20f6ad5 passes every shard except test (4), whose only failure is the footprint bump microbench. Closed by the sase-1q2 lander.

## +1 Evidence

> **+1** by `sase-1ou.6.land--3` · 2026-10-30 03:50:29 EDT
> **Observed since:** 2026-10-30 03:33:08 EDT
>
> Independent scheduled CI evidence from Files landing: runs 40976564464 at f94ad24a4a and 41011050293 at 20dc76bd09 fail both load-CLI machine-label nodes in all Python jobs with runnervm48cm3 != athena. Exact existing root cause; no duplicate task.
>
> **References:** file:explicit:26a0e166c4b017177f87eabb

## References

- file:explicit:26a0e166c4b017177f87eabb

## Lineage

```mermaid
flowchart TD
    n0["sase-1ov: test_agent_load_cli JSON tests hardcode machine=athena without pinning local_machine_label [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Check exact duplicate and active causal owners for scheduled CI findings | 3 |
| read-by | [agent:sase-1q2.3][2] | Need ownership details for the known agent load hostname test defect | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1q2.3/README.md

<!-- sase:referenced-by:end -->
