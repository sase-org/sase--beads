# Bead: sase-1sc — Retire local\_config\_command\_trust

[Bead Pages](../README.md) / sase-1sc

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `local_config_command_trust`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1sb.2.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.2.1.3.md) · **Size:** small
**Created:** 2026-11-12 01:37:27 EST

## Flag

- **Key:** `local_config_command_trust`
- **Remove by date:** `2027-02-10`
- **Remove by release:** `v0.21.0`
- **Due states:** `live`, `soon`, `due`

## Description

Require human acknowledgment of project-local commands before hooks run

---

\## Feature flag `local_config_command_trust` · sunset

- **On:** local command-bearing contributions require current digest trust before hooks run
- **Off:** local commands run without trust checks in compatibility mode

**Remove when:** users have migrated local command configuration and acknowledgment, revocation and refresh behavior are established

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Lineage

```mermaid
flowchart TD
    n0["sase-1sc: Retire local_config_command_trust [open]"]
```
