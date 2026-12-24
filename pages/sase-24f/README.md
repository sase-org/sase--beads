# Bead: sase-24f — Add note can omit the stop choice while the primary store lacks the monitor agent’s claim

[Bead Pages](../README.md) / sase-24f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-24c.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.land/README.md) · **Size:** medium
**Created:** 2026-12-24 04:39:33 EST

## Description

Reported by sase-24c.1.1 note #2 and sase-24c.1.4 note #3. The pre-4927c68f45 Beads pane already passed its issue to interrupt_choice, whose _assigned_monitor trusts the recorded assignee. note_outlook can also find a tracked session, and publishing a note can merge the claim later. Investigate freshness before offering a stop. Keep the UI nonblocking and require an authoritative current assignment and the exact chosen monitor. Never guess from a name or observation alone. Cover stale, absent and changed assignees and remove the manual fixture pull where possible.

---

\## Bug

- **Location:** `src/sase/bead/changes/interrupt.py (_assigned_monitor, interrupt_choice), src/sase/ace/tui/actions/_bead_note_store.py (find_bead_for_note)`

On 23ab0a3f65, in an isolated test checkout omit the explicit git pull from the world fixture in tests/ace/tui/test_agents_bead_note_e2e.py. Run the ticked case with pytest. Once the lookup settles, the line says worker sees this when its monitor finishes, but the checkbox stays hidden. The same pull is in tests/fakey/test_bead_change_e2e.py. Phase 1 also observed that a bead sync with nothing to push did not pull the claim.

Until the local store learns the claim, a person can save a note but cannot request the same immediate interruption the CLI offers on publication.

## Lineage

```mermaid
flowchart TD
    n0["sase-24f: Add note can omit the stop choice while the primary store lacks the monitor agent’s claim [open]"]
```
