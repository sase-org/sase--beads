# Bead: sase-29f.1.5 — Rebuild the name registry and the wipe catalog from the cached scan

[Bead Pages](../README.md) / [sase-29f.1](sase-29f.1.md) / sase-29f.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29f--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.md) · **Assignee:** `sase-29f.1.5` · **Size:** medium
**Created:** 2026-12-30 20:23:34 EST · **Closed:** 2026-12-31 08:52:10 EST
**Plan:** [202612/fast\_relaunch.md](https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md)

## Description

registry: feed registry rebuilds and the forced-reuse wipe catalog from the cached scan, release all wiped names in one rebuild, use the small dismissal update in the wipe, and write the registry as compact JSON.

## Notes

[2026-12-31T13:46:25Z · sase-29f.1.5] INTERFACES and numbers for sase-29f.1.6 (prove). Real athena archive read through symlinks into a temp home (31k artifacts, 86.5k bundles, load 15-30): rebuild 24-43 s before, 10-13 s now warm, wipe catalog 17-18 s before, 8 s now, reservation proof 1.5 s, name lock held about 2 s per commit. Remaining cost is spread over the scan (3-4 s, mostly building Python dicts), derivation (about 4 s) and catalog records (3 s). A change of dismissed_agents.json still forces a rebuild, as before. Freshness: the registry stores source_signature plus scanned_at_ns. On a signature mismatch only the sources changed since then are parsed, and the registry stays fresh if their owners are already in it, so live metadata rewrites no longer start rebuilds over. Timing stages: registry_source_scan (marks parsed/reused_source_files), registry_source_proof, registry_rebuild (locked_fallback=True for the last resort). New state file: ~/.sase/agent_name_sources.sqlite (about 100 MB, safe to delete), docs left to prove. SCAN_VERSION is now 3: each machine rebuilds once, and a TUI still running old code will rebuild against new code until it is restarted.

[2026-12-31T13:46:32Z · sase-29f.1.5] PROPOSED FOLLOW-UP: the comment on _wipe_execute.py:_remove_dismissed_index_entries in tests/test_agent_artifact_dismissed_save_audit.py still says execute_wipe_plan force-syncs the projection. The wipe now uses the small update and force-syncs only when a removal is not proven. That file belonged to sase-29f.1.4, so this phase left it alone.

[2026-12-31T13:46:46Z · sase-29f.1.5] VERIFIED: sase tool run check 06f80d76b506132b3a09d666393575f8 passed on top of 9da5c0c0bb with core pin db0d2c65. Old and new code gave identical results on the real archive: all 39,889 registry entries and every wipe catalog record, cold and warm. New tests cover damaged and unreadable files, owners appearing between scan and commit, live metadata rewrites, a new reservation during release, a residual retry against a new owner, failed JSON or bundle removal, and one forced reuse with one catalog, at most two rebuilds and no bundle verification. All sase-29f epic-symbol rows are gone from the Justfile.

[2026-12-31T13:52:10Z · sase-29f.1.5] Closed by explicit `sase stitch create -B close` after create_commit landed dcfe340eaf ("perf(agent-names): rebuild the registry and wipe catalog from the cached scan"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-29f.1.5` if more work remains.

## Dependencies

- **Depends on:** [sase-29f.1.3](sase-29f.1.3.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [sase-29f.1.6](sase-29f.1.6.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29f.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.5/README.md) | [sase-29f.1.5](sase-29f.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`dcfe340`](https://github.com/sase-org/sase/commit/dcfe340eaf5d9657529cb7ce2f49181ecbe19164) | perf(agent-names): rebuild the registry and wipe catalog from the cached scan | [sase-29f.1.5](sase-29f.1.5.md) | 2026-12-31 08:48:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29f.1.5][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-29f.1.6][2] | Prior phase notes | 1 |
| read-by | [agent:sase-29t.1.3][3] | Its epic-symbol entries fail symvision on my tree | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.3/README.md

<!-- sase:referenced-by:end -->
