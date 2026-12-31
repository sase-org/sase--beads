# Bead: sase-29f.1 — Make \`,x\` relaunches fast without rereading the whole agent archive

[Bead Pages](../README.md) / [sase-29f](README.md) / sase-29f.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29f--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.md) · **Assignee:** `sase-29f.1.land`
**Created:** 2026-12-30 20:23:33 EST
**Plan:** [202612/fast\_relaunch.md](https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md)

## Description

On athena, a `,x` cleanup finishes in under 10 s (today 59 to 199 s). The relaunch after it starts in under 30 s alone and under 60 s with four at once (today 188 to 1127 s). Every rule that protects names, running agents and unfinished work stays as it is.
