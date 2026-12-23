# Bead: sase-24b — bob-cli: unresolved-link test fails on macOS because Sase\_Bob and sase\_bob count as two notes

[Bead Pages](../README.md) / sase-24b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-241.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 18:46:02 EST

## Description

Found by the sase-241.1 land agent while checking bob-cli CI. That epic did not cause it: the test landed in 083ec007 (2026-12-22) and was already failing at 1870c874, before the epic's first bob-cli commit (b584263c).

On the macOS `unit` job the test gets one extra warning, `[[Sase_Bob#^NOPE]] finds nothing. Sase_Bob has no ^NOPE.` The test expects `[[Sase_Bob#^NOPE]]` to count as a repeat of `[[sase_bob#^nope]]`.

Likely cause: macOS has a case-insensitive filesystem, so `Sase_Bob.md` opens `sase_bob.md` directly and the warning is keyed by the spelling typed, not by the note found. On Linux the two spellings resolve to one path. A user on a Mac would see the same warning twice. The fix is probably to key repeats on the resolved note's real path, or on the target folded to lower case.

See `src/native/capture/tests/unresolved_links.rs:190`.

---

\## CI failure

- **Node:** `native::capture::tests::unresolved_links::each_target_and_id_is_reported_once_in_draft_order`

It fails with the same extra line in the macOS unit job at 1870c874, a3dc841f, 82b9cd18, bb559056 and 07f81305. It passes in Linux CI at every one of those commits.

## Lineage

```mermaid
flowchart TD
    n0["sase-24b: bob-cli: unresolved-link test fails on macOS because Sase_Bob and sase_bob count as two notes [open]"]
```
