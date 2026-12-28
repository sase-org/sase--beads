# Bead: sase-264.1.1 — Make the PyPI confirm jobs able to pass

[Bead Pages](../README.md) / [sase-264.1](sase-264.1.md) / sase-264.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-264.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.plan.md) · **Assignee:** `sase-264.1.1` · **Size:** medium
**Created:** 2026-12-27 19:04:20 EST · **Closed:** 2026-12-27 21:44:04 EST
**Plan:** [202612/release\_train\_frozen\_commit.md](https://github.com/sase-org/sase--plans/blob/main/202612/release_train_frozen_commit.md)

## Description

confirm-repair: in one commit, fix the crashing install check, the family check, the skipped-job conditions, and the late isolation variables in release.yml, with tests that run the check.

## Notes

[2026-12-28T00:11:27Z · sase-264.1.1] Ran the three shell steps from the repaired release.yml locally on Linux with uv 0.14.0 and Python 3.12.13 in disposable homes and tool directories. The manifest used public PyPI metadata for sase==0.18.1 (requires sase-core-rs==0.42.6). Replayed GITHUB_ENV and GITHUB_PATH between the install and proof steps. Both installs and checks exited 0. Both sase core health --json runs reported "probe_ok": true, "rust_extension_loaded": true, "status": "ok".

\```text
exact install reports the manifest core 0.42.6
[check_family_install] GREEN: family install tracks expectations
{
  "schema_version": 1,
  "os": "",
  "run_id": "",
  "attempt": "",
  "sha": "",
  "mode": "exact",
  "verdict": "green",
  "packages": [
    {
      "name": "sase",
      "expected": "0.18.1",
      "installed": "0.18.1",
      "rule": "exact",
      "ok": true,
      "reason": null
    },
    {
      "name": "sase-github",
      "expected": "0.2.26",
      "installed": "0.2.26",
      "rule": "exact",
      "ok": true,
      "reason": null
    },
    {
      "name": "sase-telegram",
      "expected": "0.4.39",
      "installed": "0.4.39",
      "rule": "exact",
      "ok": true,
      "reason": null
    },
    {
      "name": "sase-research-artifacts",
      "expected": "0.2.0",
      "installed": "0.2.0",
      "rule": "exact",
      "ok": true,
      "reason": null
    },
    {
      "name": "sase-core-rs",
      "expected": "0.42.6",
      "installed": "0.42.6",
      "rule": "window",
      "ok": true,
      "reason": null
    }
  ],
  "failing_step": null,
  "reason": null
}
\```

[2026-12-28T02:44:04Z · sase-264.1.1] Repaired release.yml confirmation for release and resume, with isolated installs, package-list core verification, and all three family plugins. Both actual workflow checks passed against public sase==0.18.1 on Linux (core 0.42.6, output in the phase note). All 37 workflow tests and actionlint passed. All six regression cases fail on the original workflow and pass on the repair. Refreshed the linked sase-bob checkout to resolve Symvision, then sase tool run check 28eedd05a436cac6e3f1cb9e6ea615f0 passed including the full suite selected by core-identity-changed. No epic symbols. The two touched files and both test helpers match the 11db3e2829 base before the patch.

## Dependencies

- **Blocks:** [sase-264.1.2](sase-264.1.2.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-264.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-264.1.1/README.md) | [sase-264.1.1](sase-264.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c3bc6d6`](https://github.com/sase-org/sase/commit/c3bc6d61d412d185af52f2585c02620c602fadb3) | fix(release): verify isolated PyPI installs after publish and resume | [sase-264.1.1](sase-264.1.1.md) | 2026-12-27 21:45:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-264.1.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-264.1.1/README.md

<!-- sase:referenced-by:end -->
