# Bead: sase-ub — Document every contextual duplicate app-key pair

[Bead Pages](../README.md) / sase-ub

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-u6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-u6.land.md) · **Size:** small
**Created:** 2026-08-26 13:03:21 EDT · **Closed:** 2026-09-18 12:14:03 EDT

## Description

PROPOSED BY phase bead sase-u6.2 note 1. docs/configuration.md says its shared-key table lists exactly the allowed contextual app-action pairs, but the runtime allowlist also contains agents_revive/beads_launch_work and agents_revive/reword. The table therefore documents 8 of 10 current pairs and misstates the accepted configuration surface. Add both missing rows and keep the table aligned with _CONTEXTUAL_APP_DUPLICATES.

---

\## Bug

- **Location:** `docs/configuration.md:1200`

Compare the shared-key table at docs/configuration.md:1200-1209 with _CONTEXTUAL_APP_DUPLICATES at src/sase/ace/tui/keymaps/registry.py:92-107; two agents_revive pairs are absent.

Users and maintainers cannot discover two intentionally supported duplicate app bindings, and the documentation claim that the table is exact is false.

## Lineage

```mermaid
flowchart TD
    n0["sase-ub: Document every contextual duplicate app-key pair [closed]"]
```
