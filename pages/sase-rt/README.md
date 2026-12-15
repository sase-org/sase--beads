# Bead: sase-rt — Durable feature-flag controls in the SASE Admin Center

[Bead Pages](../README.md) / sase-rt

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.09g](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.09g.md) · **Assignee:** `sase-rs.land`
**Created:** 2026-08-21 10:00:39 EDT
**Plan:** [202608/feature\_flag\_control\_center.md](https://github.com/sase-org/sase--plans/blob/main/202608/feature_flag_control_center.md)

## Description

Users can inspect and persistently enable or disable every registered SASE feature flag from either a polished Config > Flags pane or the sase flag CLI, with both surfaces sharing one crash-safe state mutation path and applying changes through the established ACE and AXE restart flows without editing normal configuration files.

## Notes

[2026-08-21T16:29:03Z · sase-rm.13] DISCOVERED ISSUE: During visual closeout verification on 2026-08-21, just check passed but tools/probe_core_floor reported stale_actionable: pyproject still declares sase-core-rs==0.29.5 while published sase-core v0.29.6 contains 18 required capabilities (finalizer protocol, directive completion, model filtering/snippet catalog, hidden artifact pruning). This is non-failing in just check, but it is causally owned by the active feature-flag-control core-floor phase sase-rt.2 / duplicate epic lineage rather than by visual closeout.

[2026-09-07T21:59:16Z · sase-xe.land] DISCOVERED ISSUE: an in-place ACE hot-restart cannot pick up a TUI flag-pane toggle, and the pane's 'shadowed' marker stays silent about it. Reported by the user during sase-xe flag testing (sase-xe epic note #1 / sase-xe.15 note #1): install_process_feature_flags (src/sase/feature_flags/snapshot.py:173) writes SASE_FEATURE_FLAGS into os.environ at startup, os.execvp carries it into the restarted process, and the env layer outranks the state layer the flag pane writes - so the toggle appears to do nothing until a fresh 'sase ace' starts from a shell without the variable. The shadowed marker (feature_flags_pane_rendering.py:74) only renders when saved and env disagree and stayed silent in this trace. Causally owned by this epic's controlled-restart flow scope (phase sase-rt.5): the restart flow must either strip/refresh the SASE_FEATURE_FLAGS snapshot on hot restart or surface the shadowing. Recorded by the sase-xe land agent.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-rt.1](sase-rt.1.md) | Rust feature-flag preference store and bindings | ◐ in_progress | medium | 2026-08-21 | 0 | 0 |
| [sase-rt.2](sase-rt.2.md) | Adopt the released core binding floor | ◐ in_progress | small | 2026-08-21 | 0 | 0 |
| [sase-rt.3](sase-rt.3.md) | Shared Python resolution and mutation facade | ◐ in_progress | medium | 2026-08-21 | 0 | 0 |
| [sase-rt.4](sase-rt.4.md) | Persistent flag enable and disable commands | ◐ in_progress | medium | 2026-08-21 | 0 | 0 |
| [sase-rt.5](sase-rt.5.md) | Beautiful Config Flags pane and controlled restart flow | ◐ in_progress | medium | 2026-08-21 | 0 | 0 |
| [sase-rt.6](sase-rt.6.md) | Integrated documentation, visual coverage, and release verification | ◐ in_progress | small | 2026-08-21 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-rt: Durable feature-flag controls in the SASE Admin Center [in_progress]"]
    n1["sase-rt.1: Rust feature-flag preference store and bindings [in_progress]"]
    n2["sase-rt.2: Adopt the released core binding floor [in_progress]"]
    n3["sase-rt.3: Shared Python resolution and mutation facade [in_progress]"]
    n4["sase-rt.4: Persistent flag enable and disable commands [in_progress]"]
    n5["sase-rt.5: Beautiful Config Flags pane and controlled restart flow [in_progress]"]
    n6["sase-rt.6: Integrated documentation, visual coverage, and release verification [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
```
