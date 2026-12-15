# Bead: sase-1yc — Warn when a one-branch group such as %{+bob-cli} also starts an agent in home

[Bead Pages](../README.md) / sase-1yc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** small
**Created:** 2026-12-14 09:59:26 EST

## Description

Listed as a follow-up in the sase-1xx plan; confirmed by the land agent: `%{+bob-cli} do x` plans two agents, one of them in home.

---

\## Feature proposal

When a one-branch group holds only a project, warn before launch and suggest plain `+bob-cli`. An error would also do if no one uses this form on purpose.

The sase-1xx plan kept the meaning of `%{X}` and left the warning for later.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yc: Warn when a one-branch group such as %{+bob-cli} also starts an agent in home [ready]"]
```
