# Bead: sase-7t.4 — Telegram kill-selection callback data hardening

[Bead Pages](../README.md) / [sase-7t](README.md) / sase-7t.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7t.4`
**Created:** 2026-07-19 19:47:09 EDT
**Plan:** [202607/chop\_lifecycle\_fixes\_v2.md](https://github.com/sase-org/sase--plans/blob/main/202607/chop_lifecycle_fixes_v2.md)

## Description

'Telegram kill-selection callback data hardening' section: replace raw agent names in /kill inline-keyboard callback data with short persisted keys so long clan member names cannot exceed Telegram's 64-byte limit, and keep one bad button from crashing the whole tg_inbound cycle.

## Notes

[2026-07-19T23:55:13Z · bryanbugyi34@gmail.com] COMMIT: 5f76632

[2026-07-30T22:10:32Z · bryanbugyi34@gmail.com] [2026-07-19T23:54:02Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented short generated /kill selection callback keys backed by one persisted, replaceable pending-action map; callbacks resolve keys to full agent names, expired selections fail clearly, and individual button encoding failures are logged and skipped. Added long-name round-trip, bad-button isolation, expiry, and callback-key codec coverage. Verified sase-telegram with just check: Ruff and mypy clean, 467 tests passed.
