# Bead: sase-23y — Decide whether a GitHub issue closed or reopened by a person should notify the agent on its mirrored bead

[Bead Pages](../README.md) / sase-23y

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23l.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.land/README.md) · **Size:** small
**Created:** 2026-12-23 11:14:28 EST

## Description

Proposed by sase-23l.3 (note 3).

When a person closes or reopens a GitHub issue, `external_issue_mirror` closes or reopens
the mirrored bead. An agent working on that bead is not told, because the mirror is a
scheduled job and its writes carry the origin `host`, which never notifies. The epic's plan
asked for exactly that rule for scheduled jobs, so this needs a decision, not a fix.

If these changes should reach the agent, mark that one path `bridge` in
`src/sase/external_mirror/_issue_apply.py`. `bridge` means a person's change carried in
from another app.

**Check first:** an agent that closes the GitHub issue itself would then be told that "the
user" closed its bead. The mirror would need to know who closed the issue, or skip a close
that SASE caused.

---

\## Feature proposal

Mark the external issue mirror's closes and reopens as bridge, so the agent working on the mirrored bead has to read them, unless SASE itself caused the change.

The approved plan for sase-23l says scheduled jobs write as host, which never notifies.

## Lineage

```mermaid
flowchart TD
    n0["sase-23y: Decide whether a GitHub issue closed or reopened by a person should notify the agent on its mirrored bead [open]"]
```
