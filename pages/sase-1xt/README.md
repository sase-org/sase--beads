# Bead: sase-1xt — test\_escalate\_help\_documents\_sorted\_options fails on Python 3.12, which prints option help as '-p FILE, --plan FILE'

[Bead Pages](../README.md) / sase-1xt

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** small
**Created:** 2026-12-12 20:57:44 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1yg][1] | Another standing Master Gate failure, also only on Python 3.12 |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yg/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/test_agent_escalate_cli.py::test_escalate_help_documents_sorted_options`

It failed in all six Master Gate runs checked from 49027151048 to 49052042422, and in baseline run 48986072266. The test asserts the text "-p, --plan FILE", which argparse prints only from Python 3.13. The CI shards run 3.12; the test passes locally on 3.14.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xt: test_escalate_help_documents_sorted_options fails on Python 3.12, which prints option help as '-p FILE, --plan FILE' [ready]"]
```
