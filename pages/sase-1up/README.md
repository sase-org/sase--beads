# Bead: sase-1up — test\_run\_configured\_chop\_once\_records\_unresolved\_secret\_as\_check\_error failed once in the full lane, passes alone

[Bead Pages](../README.md) / sase-1up

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tz.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.land/README.md) · **Size:** large
**Created:** 2026-11-21 07:34:09 EST

## Description

\## Flake report

- **Test:** `tests/test_axe_chop_runner_script.py::test_run_configured_chop_once_records_unresolved_secret_as_check_error`
- **Repro:** `sase tool run check (escalated full scoped lane)`

Proposed by phase sase-1tz.4.1.10 note #2; filed by the sase-1tz.4.1 land agent.

Failed once in the escalated full scoped lane of `sase tool run check`
e6d69b4f7946d152e32bc5c40017e361 on 2026-11-20 (62,504 passed, 5 failed). On the same tree
it passes alone and with its whole module. The test exercises chop env-secret
resolution, which epic sase-1tz.4.1 did not touch. Fail rate: 1 observed under the
parallel full lane, 0 serially.

## +1 Evidence

> **+1** by `1hb--code` · 2026-11-27 14:31:32 EST
> **Observed since:** 2026-11-27 12:53:48 EST
>
> Independent reproduction in sase tool run check 207e3123deeb63f052eb1d7f3f587184 (scoped lane, this tree implements plan:202611/artifact_link_job_budgets.md). Same node asserted status skipped == check_error. Isolated rerun of this node plus its module-mate passed in 18.78s. Diff does not touch chop secret resolution.

## Lineage

```mermaid
flowchart TD
    n0["sase-1up: test_run_configured_chop_once_records_unresolved_secret_as_check_error failed once in the full lane, passes alone [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1hb--code][1] | Need whether the unresolved-secret chop test NEW failure matches this flake | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1hb.md

<!-- sase:referenced-by:end -->
