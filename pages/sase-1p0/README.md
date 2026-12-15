# Bead: sase-1p0 — Cut athena's remaining root-NVMe writes from workspace test scratch, sccache, Rust builds, and hot parked runners

[Bead Pages](../README.md) / sase-1p0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1oj.land` · **Size:** large
**Created:** 2026-10-27 13:08:49 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1oj][1] | Epic that cut the four targeted write sources; its verify phase sase-1oj.6 measured the remaining writers this task covers |
| related | [bead:sase-1sp][2] | Both affect sccache on Athena; write-volume reduction and transport fallback are distinct work |
| related | [bead:sase-zw][3] | Disk-footprint epic owns SASE_TMPDIR scratch retention; relocating that scratch off the root disk must not conflict with its reapers |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1oj/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sp/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-zw/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by sase-1oj.6 note #2; triaged by the sase-1oj land agent. Source report: `file:explicit:1e18c3d5d24ecf9a40c1fe61` (athena, 2026-10-27 12:27–12:44 EDT).

**Where things stand after sase-1oj.** The four sources sase-1oj targeted are fixed:

- scan cache: 104 MB → 423 KB, ≈3.3 GB/day;
- Codex `state_5.sqlite`: 347 MB → 0.27–0.41 MB;
- bead read model: serving, 0 rebuilds, 0 WAL churn;
- test links: 3.4 → 0.6 GB per build.

Athena's root NVMe (`nvme1n1`) still writes far more than its quiet baseline:

- Last 24 h: 4.09 TB, against 1.4–2.5 TB on active baseline days and 167 GB on a quiet day. That window includes the overnight crate-version ping-pong from sase-1oj note #7, since fixed by the 08:54 EDT restart gate.
- After the restart: 49.8 GB in the first hour, then 94, 187 and 171 GB/h (10:36–12:36 EDT). That rate would be roughly 2–4 TB/day.

**Remaining writers** (`/proc/*/io` write−cancelled at 1 Hz over 300 s):

| Source | Writes per 5 min |
| --- | --- |
| Workspace venv python running tests (sase_13/19/21) | 2.16 GB (7.7 MB/s) |
| `sccache` | 478 MB |
| Parked `run_agent_runner.py` runners | 386 MB. The scan cache explains only ~11 MB of this; a few runners were hot at ~50% CPU |
| rust-build (`cargo test`, rustc) | 247 MB |

**Proposal.**
1. Attribute the remaining writers to concrete paths with `strace -f -y`: pytest tmp/venv scratch, sccache dir, cargo targets, and whatever the hot parked runners write.
2. Cut or relocate them. The plan's "Not in this epic" section already names candidates: point `SASE_TMPDIR` (cargo-targets, agent-tmp) and possibly the sccache dir at `/mnt/hades`, and move swap off the root disk. Host changes go through `/sase_gate`.
3. Re-measure daily `nvme1n1` writes over a clean 24 h window with no version ping-pong.


sase-1oj scoped itself to four specific SASE churn sources, and its plan lists build-scratch relocation, swap, and other host-level changes under "Not in this epic". The remaining volume comes from workspace test/build scratch, sccache, and parked-runner IO, none of which the epic changed. It needs its own attribution and host-config decisions.

## References

- file:explicit:1e18c3d5d24ecf9a40c1fe61

## Lineage

```mermaid
flowchart TD
    n0["sase-1p0: Cut athena's remaining root-NVMe writes from workspace test scratch, sccache, Rust builds, and hot parked runners [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.grk][1] | Need CI-green phase closeout plus remaining high-impact candidates and install-canary drafts to judge conflict and priority | 1 |
| read-by | [agent:sase-1oj.land][2] | Check which related links landed before the timeout | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oj.land/README.md

<!-- sase:referenced-by:end -->
