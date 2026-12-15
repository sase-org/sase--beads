# Bead: sase-1k1 — test\_full\_cluster\_reads\_label\_chip\_separator\_label\_chip fails under the loaded check lane, passes in isolation

[Bead Pages](../README.md) / sase-1k1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jm.3.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jm.3.1.land.md) · **Size:** large
**Created:** 2026-10-11 19:09:28 EDT · **Closed:** 2026-10-26 13:59:48 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_launch_context_bar.py::test_full_cluster_reads_label_chip_separator_label_chip`
- **Repro:** `sase tool run check (full lane under host load)`

Failed once in sase tool run check 93bd8f2c4dbd8f2fac9c3ab4ab4cd306 on 2026-10-11 during sase-1jm.3.1.3 work (host heavily loaded; phase touched unrelated Archive TUI code only), then passed when re-run in isolation on the same tree. Fail rate unknown (1 observed failure); not reproduced serially. Retrieve the failing output with: sase tool show 93bd8f2c4dbd8f2fac9c3ab4ab4cd306 -l

## Notes

[2026-10-26T17:59:48Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 1a835cad61 (10-14) silences the app LaunchContextSource broadcast in _mounted_bar; the 10-11 failure was exactly the late 'model: opus@xhigh' overwrite of the applied state.

## Lineage

```mermaid
flowchart TD
    n0["sase-1k1: test_full_cluster_reads_label_chip_separator_label_chip fails under the loaded check lane, passes in isolation [closed]"]
```
