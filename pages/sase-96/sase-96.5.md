# Bead: sase-96.5 — Stop \`rm\` from parking deleted /tmp data inside /tmp

[Bead Pages](../README.md) / [sase-96](README.md) / sase-96.5

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-96.5` · **Size:** small
**Created:** 2026-07-25 08:15:49 EDT · **Closed:** 2026-07-25 09:12:17 EDT
**Plan:** [202607/tmp\_space\_exhaustion.md](https://github.com/sase-org/sase--plans/blob/main/202607/tmp_space_exhaustion.md)

## Description

'Stop `rm` from parking deleted /tmp data inside /tmp' section: change the dotfiles-level `rm`-to-`trash` alias so paths under /tmp and $TMPDIR are deleted outright instead of moved into a trash directory that lives on the same tmpfs, and document the rule for agents.

## Notes

[2026-07-25T13:13:12Z · bryanbugyi34@gmail.com] COMMIT: 1b135404

## Dependencies

- **Blocks:** [sase-96.7](sase-96.7.md) ✓ · ⧖ 2026-07-25
