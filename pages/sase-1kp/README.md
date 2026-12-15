# Bead: sase-1kp — beads.db is both Rust's bead mutation lock file and Python's WAL SQLite mirror, so Rust lock close drops Python's POSIX locks

[Bead Pages](../README.md) / sase-1kp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1kk.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kk.land.md) · **Size:** large
**Created:** 2026-10-13 18:38:27 EDT · **Closed:** 2026-11-19 15:37:18 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1kk][1] | Epic that established the one-SQLite-library-per-file rule; its guard phase sase-1kk.6 proposed this follow-up |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kk/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `sase-core crates/sase_core/src/bead/mutation/store.rs BEAD_MUTATION_LOCK_FILENAME / with_bead_mutation_lock; sase src/sase/bead/_project_store.py BeadProjectStoreMixin._conn`

Proposed by epic phase sase-1kk.6 (PROPOSED FOLLOW-UP #1); filed by the sase-1kk land agent.

Root cause: sase-core uses the bead store's `beads.db` as its mutation **lock file**.
`crates/sase_core/src/bead/mutation/store.rs` sets `BEAD_MUTATION_LOCK_FILENAME = "beads.db"`,
and `with_bead_mutation_lock` opens it, locks it, and closes it again on every mutation.
Python uses the same file as the WAL-mode SQLite compatibility mirror: `BeadProjectStoreMixin._conn`
in `src/sase/bead/_project_store.py` caches a stdlib `sqlite3` connection from
`db_mod.init_db(self.beads_dir / "beads.db")`. Under POSIX semantics, closing *any* fd on a file
releases *every* fcntl lock the process holds on that file. So a Rust mutation in a process that
also holds an open Python mirror connection silently drops SQLite's locks on `beads.db`, `-wal`,
and `-shm`. This is the same lost-lock hazard behind the TUI SIGBUS fixed by sase-1kk (see the
"SQLite Ownership" section in docs/rust_backend.md).

Repro sketch: in one Python process, open a project store so `_conn_cache` holds a `beads.db`
connection (for example via a CLI path that touches the mirror). Then run a Rust bead mutation
through `sase_core_rs` against the same beads dir. With a second process writing the mirror,
SQLite's locks are gone after the Rust close, so concurrent WAL access is no longer serialized.


CLI-only today, through `_project_store._conn_cache`; the TUI does not hold the mirror open across
Rust mutations. Worst case: WAL index truncation/unlink races in the mirror, which can corrupt
`beads.db` or crash with SIGBUS. Remediation needs a design choice: give Rust a dedicated lock file
(a cross-version lock-protocol change that must stay compatible with older processes during
rollout), or retire or quarantine the Python WAL mirror so `beads.db` has one library owner.

## Notes

[2026-11-19T20:37:18Z · sase-1tc.land] Fixed by epic sase-1tc phase sase-1tc.4 per decision mirror_fix=retire_mirror: 5b79f0f5e3 retired every Python sqlite3 open of beads.db (Rust export_jsonl and work-plan projection replace the two mirror reads; legacy helpers quarantined to tests/test_bead/legacy_sqlite/), c4cb77b3b8 added WAL-mirror adoption/inode-preservation and an exact AST guard (tests/test_sqlite_single_owner.py) that fails if src/sase opens beads.db through sqlite3. docs/contribute/rust-backend.md now marks beads.db as the Rust mutation flock only. Evidence: disposable same-process repro (sase-1tc.4 note #1) showed main-file lock loss before; ToolRun 4182e775b61558ad8fe984b88ecca057 succeeded exit 0, all 20 stages (rechecked by sase-1tc.land); lander confirmed no sqlite3 import remains under src/sase/bead at afb070580a.

## Lineage

```mermaid
flowchart TD
    n0["sase-1kp: beads.db is both Rust's bead mutation lock file and Python's WAL SQLite mirror, so Rust lock close drops Python's POSIX locks [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cdx][1] | Final status and ownership check for the ranked cdx recommendations | 2 |
| read-by | [agent:research.3a.cld][2] | Assess validity and impact of candidate task bead for top-10 ranking | 1 |
| read-by | [agent:research.4a.cdx][3] | Compare data-integrity and systemic throughput alternatives against the priority shortlist | 2 |
| read-by | [agent:research.4a.final][4] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.gem][5] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:research.4a.mus][6] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:sase-1tc.4--1][7] | Need task bead state before appending resolution | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tc.4.md

<!-- sase:referenced-by:end -->
