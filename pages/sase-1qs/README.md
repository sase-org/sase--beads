# Bead: sase-1qs — dispatch.md still names the Agents load: gauge renamed to the cap chip

[Bead Pages](../README.md) / sase-1qs

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1om.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1om.land.md) · **Size:** xsmall
**Created:** 2026-11-01 15:20:05 EST

## Description

Proposed by phase sase-1om.7 (PROPOSED FOLLOW-UP note #1) of epic sase-1om. The epic's decisions forbade edits to memory notes other than the decisions it selected, so the stale line survived the rename. Landing agent sase-1om.land confirmed it on master a19243cdf6: sase/memory/dispatch.md line 60 says remote load never joins the controller Agents `load:` gauge. The header chip is now `⌂<machine> cap N/M` (src/sase/ace/tui/widgets/agent_load_indicator.py). It always describes the local machine, and on a remote machine tab its tooltip notes that remote capacity is not shown.

---

\## Memory update

- **Path:** `dispatch.md`

In the Viewer parity notes, replace 'Remote load never joins the controller Agents `load:` gauge, which counts only the controller's own runners.' with 'Remote load never joins the controller Agents `cap` chip (`⌂<machine> cap N/M`), which always describes the local machine's runner capacity, including while a remote machine tab is showing.' Then run sase memory init.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qs: dispatch.md still names the Agents load: gauge renamed to the cap chip [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1qt.land--4][1] | Refresh current backlog and epic ownership review | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->
