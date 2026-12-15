# Bead: sase-6k — In-house telemetry graphs for CLI and TUI

[Bead Pages](../README.md) / sase-6k

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-17 11:25:32 EDT · **Closed:** 2026-07-18 06:55:31 EDT
**Plan:** [202607/telemetry\_inhouse\_graphs.md](https://github.com/sase-org/sase--plans/blob/main/202607/telemetry_inhouse_graphs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/telemetry_inhouse_graphs.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/telemetry_inhouse_graphs.md

<!-- sase:links:end -->

## Description

SASE telemetry graphs work out of the box with no external services: metric history is persisted locally through a new Rust core store, rendered by an in-house terminal chart toolkit in both the reworked `sase telemetry` CLI and a new Admin Center Telemetry tab, and all Grafana/Prometheus/Pushgateway support is removed.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6k.1](sase-6k.1.md) | Rust core metric store and query engine | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6k.2](sase-6k.2.md) | In-house terminal chart toolkit | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6k.3](sase-6k.3.md) | Local ingestion pipeline | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6k.4](sase-6k.4.md) | Reworked sase telemetry CLI | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6k.5](sase-6k.5.md) | Admin Center Telemetry tab | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6k.6](sase-6k.6.md) | Grafana and monitoring stack removal | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6k.7](sase-6k.7.md) | End-to-end exercises and perf validation | ✓ closed | small | 2026-07-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6k: In-house telemetry graphs for CLI and TUI [closed]"]
    n1["sase-6k.1: Rust core metric store and query engine [closed]"]
    n2["sase-6k.2: In-house terminal chart toolkit [closed]"]
    n3["sase-6k.3: Local ingestion pipeline [closed]"]
    n4["sase-6k.4: Reworked sase telemetry CLI [closed]"]
    n5["sase-6k.5: Admin Center Telemetry tab [closed]"]
    n6["sase-6k.6: Grafana and monitoring stack removal [closed]"]
    n7["sase-6k.7: End-to-end exercises and perf validation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n3
    n2 -.-> n4
    n2 -.-> n5
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6k.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6k.1/README.md) | [sase-6k.1](sase-6k.1.md) | 1 |
| [bbugyi200.athena.sase-6k.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6k.2/README.md) | [sase-6k.2](sase-6k.2.md) | 1 |
| [bbugyi200.athena.sase-6k.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6k.3/README.md) | [sase-6k.3](sase-6k.3.md) | 1 |
| [bbugyi200.athena.sase-6k.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6k.4/README.md) | [sase-6k.4](sase-6k.4.md) | 1 |
| [bbugyi200.athena.sase-6k.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6k.5/README.md) | [sase-6k.5](sase-6k.5.md) | 1 |
| [bbugyi200.athena.sase-6k.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6k.6/README.md) | [sase-6k.6](sase-6k.6.md) | 1 |
| [bbugyi200.athena.sase-6k.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6k.7/README.md) | [sase-6k.7](sase-6k.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`171bf04`](https://github.com/sase-org/sase/commit/171bf04e2d59a26972a9b2ec448d9e5d7d433ea6) | feat(telemetry): add deterministic terminal chart toolkit (sase-6k.2) | [sase-6k.2](sase-6k.2.md) | 2026-07-17 12:12:48 EDT |
| sase-core | [`sase-core@646cb0c`](https://github.com/sase-org/sase-core/commit/646cb0c51f30d2e6995e3544846daae7f9292f0e) | feat(telemetry): add SQLite metric store and queries (sase-6k.1) | [sase-6k.1](sase-6k.1.md) | 2026-07-17 12:15:36 EDT |
| sase | [`7ccc468`](https://github.com/sase-org/sase/commit/7ccc4688c393478423072db4d7d045ed0f869b19) | feat(telemetry)!: replace Prometheus ingestion with local storage (sase-6k.3) | [sase-6k.3](sase-6k.3.md) | 2026-07-17 12:53:13 EDT |
| sase | [`04f7be6`](https://github.com/sase-org/sase/commit/04f7be663fd601b5289514bcf9dcc1f2f9986ac3) | feat(telemetry)!: query the local store from the CLI (sase-6k.4) | [sase-6k.4](sase-6k.4.md) | 2026-07-17 13:47:08 EDT |
| sase | [`79f0a1b`](https://github.com/sase-org/sase/commit/79f0a1b4730c5d2b0d5ce04748abbfe9f63c4d8a) | feat(tui): add Admin Center telemetry dashboard (sase-6k.5) | [sase-6k.5](sase-6k.5.md) | 2026-07-17 14:08:30 EDT |
| sase | [`55df5a7`](https://github.com/sase-org/sase/commit/55df5a75baa7004e4c04902b4256b3e08d4c4f2e) | feat(telemetry)!: remove bundled monitoring stack (sase-6k.6) | [sase-6k.6](sase-6k.6.md) | 2026-07-17 14:55:05 EDT |
| sase | [`87d7a88`](https://github.com/sase-org/sase/commit/87d7a88e8f80c4b2b46e4effb70f845916769500) | test: cover telemetry auto-refresh responsiveness (sase-6k.7) | [sase-6k.7](sase-6k.7.md) | 2026-07-17 15:23:19 EDT |
