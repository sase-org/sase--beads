# Bead: sase-1yh — %repeat silently drops session=, tribe=, and clan= from %id

[Bead Pages](../README.md) / sase-1yh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** small
**Created:** 2026-12-14 11:57:52 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ya][1] | Same rebuild of each %repeat round's prompt in repeat_launcher.py; the fixes may collide |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ya/README.md

<!-- sase:links:end -->

## Description

`%repeat` rebuilds each round's `%id` from the base name alone, so it silently drops the `session=`, `tribe=`, and `clan=` keywords. Only `bead=` survives.

Planning with `plan_launch_slots()` (which starts nothing) shows it:

- `%r:2 %id(f1, session=foo) +sase do x` plans `%i:f1.1` and `%i:f1.2`
- `%r:2 %id(f1, tribe=foo) +sase do x` plans the same two prompts
- `%r:2 %id(f1, clan=foo) +sase do x` plans the same two prompts
- `%r:2 %id(f1, bead=sase-1xx) +sase do x` correctly keeps `bead=`

The stubbed launcher spawns exactly these prompts, so launches are affected, not just the preview.

**Root cause.** In `src/sase/agent/repeat_launcher.py`, `_extract_repeat_identity()` reads only `repeat_name` and `bead_id` from the planned slots, and `_repeat_id_directive()` writes only those two back.

**Wanted.**

- `tribe=` and `clan=` carry over to every round, or fail with a clear error where they cannot.
- `session=` raises a `DirectiveError`, because a session continues one agent. `_reject_session_fanout()` in `src/sase/macro/_directive_alt_naming.py` already says this for `%{...}` groups and side-by-side project tags.

---

\## Bug

- **Location:** `src/sase/agent/repeat_launcher.py (_extract_repeat_identity, _repeat_id_directive)`

Run plan_launch_slots("%r:2 %id(f1, tribe=foo) +sase do x") and print each slot.prompt: both rounds read %i:f1.N with no tribe.

Repeated agents start outside the session, tribe, or clan the user named, with no warning.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yh: %repeat silently drops session=, tribe=, and clan= from %id [ready]"]
```
