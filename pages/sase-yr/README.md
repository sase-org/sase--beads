# Bead: sase-yr — Per-bead CARGO\_TARGET\_DIR dirs are never cleaned up; filled /mnt/poseidon and broke stitch hooks and installs

[Bead Pages](../README.md) / sase-yr

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-y5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-y5.land.md) · **Size:** large
**Created:** 2026-09-09 06:02:51 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-xw][1] | shared cargo target correctness issue that motivated per-bead redirection |
| related | [bead:sase-yn][2] | per-bead target-dir redirection workaround whose side effects sase-yn tracks |
| related | [bead:sase-yo][3] | the disk exhaustion this task prevents is what triggered the stranded-landing mechanism sase-yo tracks |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xw/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yn/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yo/README.md

<!-- sase:links:end -->

## Description

Found by the sase-y5 land agent: /mnt/poseidon (229G) was 100% full, ~197G of it stale per-bead cargo target dirs (sase-y5-2, sase-y5-7, sase27, plus debug/maturin/tmp) under /mnt/poseidon/cargo-target. Agents export per-bead CARGO_TARGET_DIR overrides to dodge shared-target lock contention (see sase-yn, sase-xw), but nothing ever garbage-collects the dirs after the bead closes. A live agent (sase-yh4) is now growing /home/bryan/tmp/sase/sase-yh4-cargo-target the same way. The land agent manually deleted the stale dirs to unblock (198G freed); recurrence is guaranteed without a GC or bounded-cache policy.

---

\## Bug

- **Location:** `agent guidance/tooling that sets per-bead CARGO_TARGET_DIR overrides (per-bead dirs under the global cargo target root and under /home/bryan/tmp/sase); no cleanup exists in the sase repo, Justfile, chops, or sase-core guidance`

df -h /mnt/poseidon -> 100% full; just install or the just fix before-commit hook then fails with: failed to create directory /mnt/poseidon/cargo-target/release/.fingerprint/...: No space left on device (os error 28)

Broke the sase-y5.10 before-commit hook so a verified phase landing was stranded (mechanism tracked by sase-yo), and initially blocked just install/check for the sase-y5 land agent. Any Rust rebuild on this machine fails once the disk fills.

## Lineage

```mermaid
flowchart TD
    n0["sase-yr: Per-bead CARGO_TARGET_DIR dirs are never cleaned up; filled /mnt/poseidon and broke stitch hooks and installs [closed]"]
```
