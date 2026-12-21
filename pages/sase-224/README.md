# Bead: sase-224 — \[pypi-headroom\] sase-core-rs runway below threshold

[Bead Pages](../README.md) / sase-224

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⑂ github
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Size:** small
**Created:** 2026-12-21 12:57:46 EST

## Description

sase-core-rs PyPI storage runway is below the 30-day threshold at one release a day. This alert never deletes anything and never proposes a deletion. Reclaim is the human-gated procedure in https://github.com/sase-org/sase-core/blob/master/docs/pypi-retention.md. The open size request is https://github.com/pypi/support/issues/12339. Run: https://github.com/sase-org/sase-core/actions/runs/50862800354

Installed 1 package in 1ms
sase-core-rs: 82 releases, 410 files, 7.90 GB
  used 7.90 GB (73.6% of 10 GiB), free 2.83 GB
  average newest-10 release 128.8 MB -> ~22 more releases
    runway at 4.32 releases/day: ~5 days
    runway at 1 releases/day: ~22 days
FAIL: projected runway is 22 days at 1 release/day; minimum is 30

---
Mirrored from https://github.com/sase-org/sase/issues/338 by SASE's `external_issue_mirror` job.
Upstream state when mirrored: open.

## References

- bug:sase#338

## Lineage

```mermaid
flowchart TD
    n0["sase-224: [pypi-headroom] sase-core-rs runway below threshold [open]"]
```
