# Bead: sase-23v — Review a week of would\_fail entries, then switch bead.changes.enforcement to enforce

[Bead Pages](../README.md) / sase-23v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23l.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.land/README.md) · **Size:** small
**Created:** 2026-12-23 11:13:57 EST

## Description

The plan for epic sase-23l (`plan:202612/bead_change_messages.md`, decision
`enforcement = observe`) ships `bead.changes.enforcement: observe` and asks its land
agent to file this review.

When an agent ends its turn without reading a change to its bead, it gets one extra turn.
If it still ignores the change, `observe` logs the run and lets it finish. `enforce` would
fail the run and commit nothing.

**What to do**

1. Read `~/.sase/logs/bead_changes.jsonl` on each machine that runs agents (athena,
   apollo, mac). Each `would_fail` line names the run, the session, the bead and the
   event IDs, never the text.
2. For each entry, decide whether failing the run would have been right. A false alarm is
   a change that did not matter to the agent, or one it could not have read.
3. If there are no false alarms, change the default to `enforce` in
   `src/sase/bead/changes/enforcement.py`, `src/sase/default_config.yml` and the schema,
   and update `docs/reference/work-units/bead-changes.md#enforcement`. If there are some,
   fix their cause first and look again after another week.

An empty log is only good news if agents were really being tracked: check that
`~/.sase/bead_changes/sessions/` holds records with `read` or `shown` events. When the
epic closed the log on athena did not exist yet, and one real agent (bob-cli-12c.1.3) had
been shown a change and read it.

The decision record `decisions:live-bead-not-snapshot` says what would reopen the choice.

---

\## Feature proposal

After a week of logs, check every would_fail entry in ~/.sase/logs/bead_changes.jsonl for false alarms, then make enforce the default for bead.changes.enforcement.

The plan ships observe on purpose, because nobody has measured false alarms yet. The review needs a week of real runs after the epic lands.

## Lineage

```mermaid
flowchart TD
    n0["sase-23v: Review a week of would_fail entries, then switch bead.changes.enforcement to enforce [open]"]
```
