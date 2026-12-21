# Bead: sase-221.4 — split\_file macro Symvision hygiene

[Bead Pages](../README.md) / [sase-221](README.md) / sase-221.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.4` · **Size:** small
**Created:** 2026-12-21 11:57:05 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

## Description

split-macro: tighten the split_file macro so automated splits keep single-module helpers underscore-prefixed (tests do not keep a public name alive in Symvision) and recover from a missing sase-bob checkout during the Symvision lint.

## Dependencies

- **Blocks:** [sase-221.6](sase-221.6.md) ◐ · ⧖ 2026-12-21
