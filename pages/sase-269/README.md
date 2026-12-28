# Bead: sase-269 — Drop SASE\_TELEGRAM\_BOT\_USERNAME: nothing reads it, but docs and the job doctor require it

[Bead Pages](../README.md) / sase-269

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-25a.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 19:43:48 EST

## Description

Proposed by `sase-25a.1.7` (note #4); filed by `sase-25a.1.land`, which already corrected the docs for machines in the shared group.

`credentials.get_bot_username()` in the linked `sase-telegram` repository has no caller, and nothing else reads `SASE_TELEGRAM_BOT_USERNAME`. Still, the README, `docs/inbound.md`, `docs/group.md` and `default_config.yml` there call it required, and `sase axe job doctor` in this repository warns when it is missing (`_TELEGRAM_ENV_VARS` in `src/sase/axe/chop_doctor.py`).

Fix: delete the function and its tests, drop the variable from those docs, and remove it from `_TELEGRAM_ENV_VARS`. Existing configs that still set it keep working.

---

\## Bug

- **Location:** `sase-telegram src/sase_telegram/credentials.py:get_bot_username; sase src/sase/axe/chop_doctor.py:_TELEGRAM_ENV_VARS`

grep -rn get_bot_username src in sase-telegram shows only its definition.

People who set up a private chat have to configure a value that does nothing.

## Lineage

```mermaid
flowchart TD
    n0["sase-269: Drop SASE_TELEGRAM_BOT_USERNAME: nothing reads it, but docs and the job doctor require it [open]"]
```
