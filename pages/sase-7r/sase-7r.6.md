# Bead: sase-7r.6 — research\_swarm summary in chezmoi

[Bead Pages](../README.md) / [sase-7r](README.md) / sase-7r.6

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7r.6`
**Created:** 2026-07-19 19:10:33 EDT
**Plan:** [202607/clan\_rich\_summary.md](https://github.com/sase-org/sase--plans/blob/main/202607/clan_rich_summary.md)

## Description

'Phase: research_swarm summary in chezmoi' section: update the research_swarm xprompt in the chezmoi linked repo to declare its clan with a bold RESEARCH PROMPT summary.

## Notes

[2026-07-20T00:48:27Z · bryanbugyi34@gmail.com] COMMIT: 0500f7d8

[2026-07-30T22:10:05Z · bryanbugyi34@gmail.com] [2026-07-20T00:47:03Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Updated chezmoi home/sase/xprompts/research_swarm.md so the declaring segment sets summary=[[ [bold]RESEARCH PROMPT:[/bold] {{ prompt }} ]]. Verified the checked-out source through the real xprompt loader/Jinja renderer/swarm splitter/directive parser and clan-panel renderer with comma/bracket probes, including invalid-markup fallback; targeted clan-summary parser tests passed (2 passed), and git diff --check passed.

## Dependencies

- **Depends on:** [sase-7r.4](sase-7r.4.md) ✓ · ⧖ 2026-07-19
