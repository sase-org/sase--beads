# Bead: sase-2a2 — Judge standing runs on an up-to-date checkout, so a landed fix doesn't wait for sase update

[Bead Pages](../README.md) / sase-2a2

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.land/README.md) · **Size:** large
**Created:** 2026-12-31 11:23:58 EST

## Description

A standing run gets its verdict only once the project's primary checkout contains every
commit the run landed (`_missing_commit` in `src/sase/axe/standing_settle.py`). That
rule is right: an older checkout still shows the old problem. But nothing brings the
primary checkout up to date on a schedule. Until somebody runs `sase update` or pulls,
the run stays open, and one open run at a time means that nothing else starts.

Seen on athena on 2026-12-30/31:

- `sase-29s` landed its split (232a048ee4) at 23:27 and was settled at 07:08 the next
  morning, right after `sase update` moved the primary. For those hours `toobig_split`
  only logged "sase-29k: a run is already open", and at 05:30 the six-hour notice said
  "does not have commit 232a048ee4 of the run yet".
- `bob-cli-1bj` (release_watch) waited for 81f43ef6e0 in the bob-cli primary, although
  that check reads GitHub and not the checkout.

So overnight the file-size task can fix one file, however many are over the limit.

Things to decide while planning:

- Fast-forwarding a clean primary is the short way, but athena's installed sase is an
  editable install of that checkout, so this would update running code.
- A host-owned clone or worktree leaves the primary alone. The start check has to read
  it too, or the next tick would find the fixed file again. Triggers such as
  `git.commits_since` and `target.workspace_dir` are read from the primary today.
- A job whose check does not read the checkout could say so and skip the wait.

Proposed by phase sase-26h.1.6 (note 2) and confirmed on live runs while landing
sase-26h.1.

---

\## Feature proposal

Standing checks and rechecks should read a checkout that SASE keeps up to date, so that a run is judged soon after its commits land.

The approved plan of sase-26h.1 chose to wait until the primary checkout has the commits. Refreshing that checkout, or reading another one, changes what every job check and trigger reads and needs its own design.

## Lineage

```mermaid
flowchart TD
    n0["sase-2a2: Judge standing runs on an up-to-date checkout, so a landed fix doesn't wait for sase update [open]"]
```
