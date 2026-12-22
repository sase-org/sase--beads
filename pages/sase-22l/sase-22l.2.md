# Bead: sase-22l.2 — Stop a broken sccache server from failing Rust builds

[Bead Pages](../README.md) / [sase-22l](README.md) / sase-22l.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pj--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pj.md) · **Assignee:** `sase-22l.2` · **Size:** medium
**Created:** 2026-12-21 17:55:09 EST · **Closed:** 2026-12-21 18:11:39 EST
**Plan:** [202612/fix\_pressing\_recent\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_pressing_recent_task_beads.md)

## Description

rust-cache: make the chezmoi rustc wrapper fall back to the real compiler when sccache itself fails, pin a durable server temp directory, and check whether athena still needs recovery (sase-1sp).

## Notes

[2026-12-21T23:04:43Z · sase-22l.2] Probe (installed ~/bin/sase-rustc-wrapper, CARGO_INCREMENTAL=0, trivial --crate-type lib): exit 0, wrote libprobe.rlib/rmeta, empty stdout/stderr. Shared server PID 1863538 started 2026-12-21 17:32:37, socket /mnt/poseidon/sccache/sccache.sock. Server TMPDIR/TMP/TEMP=/home/bryan/.cache/sase/tmp/agent-tmp/gh_bobs-org__bob-cli-ws0-261221_084111 (still present; bob_cli compile in flight). sccache 0.10.0; binary contains SCCACHE_IGNORE_SERVER_IO_ERROR. Cache stats: 2801 requests, 295 Rust hits, 0 cache errors. restart_cache_server=yes: missing-temp-dir failure did not reproduce, so the shared server was left running. Restart commands (not used): mkdir -p /mnt/poseidon/sccache/tmp; CARGO_INCREMENTAL=0 SCCACHE_CONF=$HOME/.config/sccache/config SCCACHE_DIR=/mnt/poseidon/sccache SCCACHE_CACHE_SIZE=42949672960 SCCACHE_SERVER_UDS=/mnt/poseidon/sccache/sccache.sock TMPDIR=/mnt/poseidon/sccache/tmp sccache --stop-server; then the same env with sccache --start-server. Wrapper source still ends with exec sccache (034c594b); no earlier rust-cache work on chezmoi master.

[2026-12-21T23:11:39Z · sase-22l.2] Verified on athena: installed-wrapper lib probe exited 0 (server PID 1863538 still healthy; missing-temp-dir did not reproduce, so restart_cache_server left the shared server running). chezmoi wrapper now runs sccache without exec, falls back once on stderr lines beginning with "sccache: error:" or "sccache: encountered fatal error" without replaying sccache output, pins TMPDIR to POSEIDON_SCCACHE_TMP on the cache volume, sets SCCACHE_IGNORE_SERVER_IO_ERROR=1 (honored by 0.10.0), and skips sccache when that temp cannot be created. tests/bash/sase_rustc_wrapper_test.sh: 26 passed (transport exit 2, fatal 254, failing uncached retry, JSON-quoted marker, cached success, durable TMPDIR, uncreatable TMPDIR, plus prior incremental/env cases). chezmoi `just check` passed (fmt, lint, 843 bash tests, 26 python tests). epic-symbols: none. sase-1sp left open for the lander after the chezmoi commit deploys.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-22l.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.2/README.md) | [sase-22l.2](sase-22l.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@c895561`](https://github.com/bbugyi200/dotfiles/commit/c8955611c033b7063e5fd42ba277d557652355e5) | fix(athena): fall back to rustc when sccache itself fails | [sase-22l.2](sase-22l.2.md) | 2026-12-21 18:13:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-22l.2][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.2/README.md

<!-- sase:referenced-by:end -->
