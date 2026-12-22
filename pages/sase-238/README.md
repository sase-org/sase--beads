# Bead: sase-238 — Show a readable pending gate name when a remote turn has no label or kind

[Bead Pages](../README.md) / sase-238

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21t.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.land/README.md) · **Size:** small
**Created:** 2026-12-22 12:22:04 EST

## Description

Proposed by sase-21t.2 #8. The fallback added by b4fe4a28b5 uses gate_id when neither label nor kind is present. Prefer an available display name such as remote-family--gate or neutral text for opaque identifiers. Preserve the underlying ID for routing and the zero-I/O header contract. Cover labeled and unlabeled local and remote turns and review the targeted fleet golden.

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/prompt_panel/_agent_pending_gate.py::_append_pending_gate_row`

Open the remote-family session in tests/ace/tui/visual/test_ace_png_snapshots_agents_fleet.py::test_agents_fleet_remote_tribe_sessions_png_snapshot. At 03b6b8beb7 the 120-column golden shows v1|origin:77:sase_inst_v1_… wrapped across seven lines under PENDING GATE. Independently reproduced by rendering a pending turn with an agent_name, gate_label=None, gate_kind=None and a composite gate_id.

Fleet users see a storage key in place of the pending action and lose much of the Context card.

## References

- file:explicit:6f7ca0935099a164b6838708

## Lineage

```mermaid
flowchart TD
    n0["sase-238: Show a readable pending gate name when a remote turn has no label or kind [open]"]
```
