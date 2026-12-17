# Bead: sase-1zy.1 — Stop continuation policy from leaking inherited effort onto overridden models

[Bead Pages](../README.md) / [sase-1zy](README.md) / sase-1zy.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1nx](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1nx.md) · **Assignee:** `sase-1zy.1` · **Size:** small
**Created:** 2026-12-17 14:09:01 EST
**Plan:** [202612/fix\_antigravity\_effort.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_antigravity_effort.md)

## Description

core-policy: in sase-core's continuation/policy.rs, ensure apply_model_and_effort only inherits inherited_effort when the branch uses the inherited model, and let cli_model replace any prior policy-branch effort unless cli_effort is explicit.

## Dependencies

- **Blocks:** [sase-1zy.3](sase-1zy.3.md) ◐ · ⧖ 2026-12-17
