# Bead: sase-1yx — Bob → SASE agent loop · epics 2–5

[Bead Pages](../README.md) / sase-1yx

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.land`
**Created:** 2026-12-15 15:40:19 EST
**Plan:** [202612/bob\_loop\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_loop_umbrella.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md

<!-- sase:links:end -->

## Description

#agent on an open Bob task yields one named SASE worker and a truthful 20-second review; each loop epic is built unattended and goes live only through its own rollout gate

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1yx.1](sase-1yx.1.md) | Prep · supersede the dev hop-3 planner and give this epic one Bob chip | ✓ closed | small | 2026-12-15 | 1 | 0 |
| [sase-1yx.10](sase-1yx.10.md) | Epic 5 · delight, answer from the card, status counts, goals | ◐ in_progress | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.11](sase-1yx.11.md) | Go live · epic 5 delight | ◐ in_progress | small | 2026-12-15 | 1 | 0 |
| [sase-1yx.2](sase-1yx.2.md) | Rails · survive reboots and failed gates for a multi-week run | ✓ closed | large | 2026-12-15 | 1 | 0 |
| [sase-1yx.3](sase-1yx.3.md) | Pilot · identity live on every host, stuck agent notes settled | ✓ closed | medium | 2026-12-15 | 1 | 0 |
| [sase-1yx.4](sase-1yx.4.md) | Epic 2 · #agent dispatch: one tag becomes one named, gated worker | ✓ closed | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.5](sase-1yx.5.md) | Go live · epic 2 dispatch on athena | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [sase-1yx.6](sase-1yx.6.md) | Epic 3 · enforcement, approved launch, honest review, Agent Card actions | ◐ in_progress | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.7](sase-1yx.7.md) | Go live · epic 3 approved launch and the Agent Card | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [sase-1yx.8](sase-1yx.8.md) | Epic 4 · real mix, plan and research delegation, Delegate, Agents dash | ◐ in_progress | xlarge | 2026-12-15 | 1 | 0 |
| [sase-1yx.9](sase-1yx.9.md) | Go live · epic 4 plan and research modes | ◐ in_progress | small | 2026-12-15 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1yx: Bob → SASE agent loop · epics 2–5 [in_progress]"]
    n1["sase-1yx.1: Prep · supersede the dev hop-3 planner and give this epic one Bob chip [closed]"]
    n2["sase-1yx.10: Epic 5 · delight, answer from the card, status counts, goals [in_progress]"]
    n3["sase-1yx.11: Go live · epic 5 delight [in_progress]"]
    n4["sase-1yx.2: Rails · survive reboots and failed gates for a multi-week run [closed]"]
    n5["sase-1yx.2.1: Rails · survive reboots and failed gates for a multi-week run [closed]"]
    n6["sase-1yx.2.1.1: Re-arm dead epic waiters after a reboot [closed]"]
    n7["sase-1yx.2.1.1.1: Rearm · relaunch epic waiters a reboot killed [closed]"]
    n8["sase-1yx.2.1.1.1.1: sase-core epic re-arm reducer and its Python facade [closed]"]
    n9["sase-1yx.2.1.1.1.2: Re-arm fact collection, durable submission, and launch guard [closed]"]
    n10["sase-1yx.2.1.1.1.3: The epic_rearm scheduler job, notices, report mode, and docs [closed]"]
    n11["sase-1yx.2.1.1.1.4: Same-boot crash notices and the land-agent jump [closed]"]
    n12["sase-1yx.2.1.2: Reboot-lost monitors notify, and pure sleep monitors re-arm [closed]"]
    n13["sase-1yx.2.1.3: An accepted_failed gate takes its declared failed branch [closed]"]
    n14["sase-1yx.2.1.4: Killing an agent row never kills a live gate turn [closed]"]
    n15["sase-1yx.2.1.4.1: Gate kill guard · killing an agent row never kills a live gate turn [closed]"]
    n16["sase-1yx.2.1.4.1.1: Gate-owned processes are immune to non-gate kills [closed]"]
    n17["sase-1yx.2.1.4.1.2: TUI kill selection never targets a live gate decision [closed]"]
    n18["sase-1yx.2.1.4.1.3: End-to-end proof, docs sweep, and DEV-CLOSE for dev-f [closed]"]
    n19["sase-1yx.2.1.5: Agent-opened sase checkouts build a current sase_core_rs [closed]"]
    n20["sase-1yx.2.1.6: install-dev keeps git, URL, and path plugin sources [closed]"]
    n21["sase-1yx.2.1.7: Bead-wait docs describe cross-project routing [closed]"]
    n22["sase-1yx.2.1.8: Rollout manifest and the install gate [closed]"]
    n23["sase-1yx.3: Pilot · identity live on every host, stuck agent notes settled [closed]"]
    n24["sase-1yx.4: Epic 2 · #agent dispatch: one tag becomes one named, gated worker [closed]"]
    n25["sase-1yx.4.1: Bob loop epic 2 · #agent dispatch: one tag becomes one named, gated worker [closed]"]
    n26["sase-1yx.4.1.1: bob-cli · agents.writer pin, intent digest, twin-safe anchor verb, fault points [closed]"]
    n27["sase-1yx.4.1.10: sase-bob · one \"Launch &lt;bead&gt;?\" gate per request, drift re-check, Drop, revoke [closed]"]
    n28["sase-1yx.4.1.11: sase-bob · harvest, closed-task reconciliation, notifications, auto intake trip [closed]"]
    n29["sase-1yx.4.1.12: sase-bob · crash-boundary, privacy-sentinel and timing suite against a real bob [closed]"]
    n30["sase-1yx.4.1.2: bob-cli · refuse #agent family adds from every remaining direct writer (dev-a) [closed]"]
    n31["sase-1yx.4.1.3: sase-bob · dispatch config, athena ledger, bob task type, strict routing and exposure [closed]"]
    n32["sase-1yx.4.1.4: bob-cli · claim mode, request adoption, reserved states, true run facts (dev-c) [closed]"]
    n33["sase-1yx.4.1.5: bob-cli · bob agents refuse and the marker-parameterized warning row [closed]"]
    n34["sase-1yx.4.1.6: bob-plugins · reserved-state chip words, Checking, reasons; dev-d and dev-g [closed]"]
    n35["sase-1yx.4.1.7: sase-bob · default-off routine tick: observe, settle, qualify, anchor, reserve, refuse [closed]"]
    n36["sase-1yx.4.1.8: sase-bob · draft the bob bead and claim the task [closed]"]
    n37["sase-1yx.4.1.9: bob-plugins · the view-only Agent Card [closed]"]
    n38["sase-1yx.5: Go live · epic 2 dispatch on athena [in_progress]"]
    n39["sase-1yx.6: Epic 3 · enforcement, approved launch, honest review, Agent Card actions [in_progress]"]
    n40["sase-1yx.7: Go live · epic 3 approved launch and the Agent Card [in_progress]"]
    n41["sase-1yx.8: Epic 4 · real mix, plan and research delegation, Delegate, Agents dash [in_progress]"]
    n42["sase-1yx.9: Go live · epic 4 plan and research modes [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n4 --> n5
    n5 --> n6
    n6 --> n7
    n7 --> n8
    n7 --> n9
    n7 --> n10
    n7 --> n11
    n5 --> n12
    n5 --> n13
    n5 --> n14
    n14 --> n15
    n15 --> n16
    n15 --> n17
    n15 --> n18
    n5 --> n19
    n5 --> n20
    n5 --> n21
    n5 --> n22
    n0 --> n23
    n0 --> n24
    n24 --> n25
    n25 --> n26
    n25 --> n27
    n25 --> n28
    n25 --> n29
    n25 --> n30
    n25 --> n31
    n25 --> n32
    n25 --> n33
    n25 --> n34
    n25 --> n35
    n25 --> n36
    n25 --> n37
    n0 --> n38
    n0 --> n39
    n0 --> n40
    n0 --> n41
    n0 --> n42
    n1 -.-> n24
    n2 -.-> n3
    n4 -.-> n39
    n6 -.-> n12
    n6 -.-> n22
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n11
    n12 -.-> n22
    n13 -.-> n14
    n13 -.-> n22
    n14 -.-> n22
    n16 -.-> n18
    n17 -.-> n18
    n19 -.-> n22
    n20 -.-> n22
    n21 -.-> n22
    n23 -.-> n38
    n24 -.-> n38
    n24 -.-> n39
    n26 -.-> n32
    n26 -.-> n33
    n26 -.-> n35
    n27 -.-> n28
    n28 -.-> n29
    n31 -.-> n35
    n32 -.-> n34
    n32 -.-> n36
    n33 -.-> n35
    n34 -.-> n37
    n35 -.-> n36
    n36 -.-> n27
    n38 -.-> n40
    n39 -.-> n40
    n39 -.-> n41
    n40 -.-> n42
    n41 -.-> n2
    n41 -.-> n42
    n42 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.1/README.md) | [sase-1yx.1](sase-1yx.1.md) | 0 |
| [bbugyi200.athena.sase-1yx.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10/README.md) | [sase-1yx.10](sase-1yx.10.md) | 0 |
| [bbugyi200.athena.sase-1yx.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.11/README.md) | [sase-1yx.11](sase-1yx.11.md) | 0 |
| [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) | [sase-1yx.2](sase-1yx.2.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.1.md) | [sase-1yx.2.1.1](sase-1yx.2.1.1.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.1/README.md) | [sase-1yx.2.1.1.1.1](sase-1yx.2.1.1.1.1.md) | 2 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.2/README.md) | [sase-1yx.2.1.1.1.2](sase-1yx.2.1.1.1.2.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.3/README.md) | [sase-1yx.2.1.1.1.3](sase-1yx.2.1.1.1.3.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.4/README.md) | [sase-1yx.2.1.1.1.4](sase-1yx.2.1.1.1.4.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.1.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md) | [sase-1yx.2.1.1.1](sase-1yx.2.1.1.1.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.2/README.md) | [sase-1yx.2.1.2](sase-1yx.2.1.2.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.3/README.md) | [sase-1yx.2.1.3](sase-1yx.2.1.3.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.4.md) | [sase-1yx.2.1.4](sase-1yx.2.1.4.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.4.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.1/README.md) | [sase-1yx.2.1.4.1.1](sase-1yx.2.1.4.1.1.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.4.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.2/README.md) | [sase-1yx.2.1.4.1.2](sase-1yx.2.1.4.1.2.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.4.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.3/README.md) | [sase-1yx.2.1.4.1.3](sase-1yx.2.1.4.1.3.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.4.1.land.md) | [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) | 2 |
| [bbugyi200.athena.sase-1yx.2.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md) | [sase-1yx.2.1.5](sase-1yx.2.1.5.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.6/README.md) | [sase-1yx.2.1.6](sase-1yx.2.1.6.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.7/README.md) | [sase-1yx.2.1.7](sase-1yx.2.1.7.md) | 1 |
| [bbugyi200.athena.sase-1yx.2.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.8.md) | [sase-1yx.2.1.8](sase-1yx.2.1.8.md) | 0 |
| [bbugyi200.athena.sase-1yx.2.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md) | [sase-1yx.2.1](sase-1yx.2.1.md) | 1 |
| [bbugyi200.athena.sase-1yx.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.3.md) | [sase-1yx.3](sase-1yx.3.md) | 0 |
| [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) | [sase-1yx.4](sase-1yx.4.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.1/README.md) | [sase-1yx.4.1.1](sase-1yx.4.1.1.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.10/README.md) | [sase-1yx.4.1.10](sase-1yx.4.1.10.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.11/README.md) | [sase-1yx.4.1.11](sase-1yx.4.1.11.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.1.12.md) | [sase-1yx.4.1.12](sase-1yx.4.1.12.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.2/README.md) | [sase-1yx.4.1.2](sase-1yx.4.1.2.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.3/README.md) | [sase-1yx.4.1.3](sase-1yx.4.1.3.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md) | [sase-1yx.4.1.4](sase-1yx.4.1.4.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.5/README.md) | [sase-1yx.4.1.5](sase-1yx.4.1.5.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.6/README.md) | [sase-1yx.4.1.6](sase-1yx.4.1.6.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.7/README.md) | [sase-1yx.4.1.7](sase-1yx.4.1.7.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.8/README.md) | [sase-1yx.4.1.8](sase-1yx.4.1.8.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.9/README.md) | [sase-1yx.4.1.9](sase-1yx.4.1.9.md) | 0 |
| [bbugyi200.athena.sase-1yx.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md) | [sase-1yx.4.1](sase-1yx.4.1.md) | 1 |
| [bbugyi200.athena.sase-1yx.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.5/README.md) | [sase-1yx.5](sase-1yx.5.md) | 0 |
| [bbugyi200.athena.sase-1yx.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6/README.md) | [sase-1yx.6](sase-1yx.6.md) | 0 |
| [bbugyi200.athena.sase-1yx.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.7/README.md) | [sase-1yx.7](sase-1yx.7.md) | 0 |
| [bbugyi200.athena.sase-1yx.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8/README.md) | [sase-1yx.8](sase-1yx.8.md) | 0 |
| [bbugyi200.athena.sase-1yx.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.9/README.md) | [sase-1yx.9](sase-1yx.9.md) | 0 |
| [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) | [sase-1yx](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5d35c39`](https://github.com/sase-org/sase/commit/5d35c390322f2984fa7b00c50c17362d01457c0a) | fix(gate-turn): take a declared failed branch when an accepted gate command fails | [sase-1yx.2.1.3](sase-1yx.2.1.3.md) | 2026-12-15 19:24:46 EST |
| sase | [`04155e7`](https://github.com/sase-org/sase/commit/04155e757dd2ede61f68caa4616bb5adfca3d4fb) | fix(install): keep git, URL, and path plugin sources in install-dev planning | [sase-1yx.2.1.6](sase-1yx.2.1.6.md) | 2026-12-15 19:31:29 EST |
| sase | [`d579004`](https://github.com/sase-org/sase/commit/d579004b2c7f5ac5d2c91a8078773d9311c215cd) | docs(wait): describe cross-project routing for bead= waits | [sase-1yx.2.1.7](sase-1yx.2.1.7.md) | 2026-12-15 19:38:44 EST |
| sase-core | [`sase-core@b2b07fc`](https://github.com/sase-org/sase-core/commit/b2b07fc402b765cb66fa85690080f8b89ca467a0) | feat(bead): add the epic re-arm reducer and epic\_rearm\_evaluate binding | [sase-1yx.2.1.1.1.1](sase-1yx.2.1.1.1.1.md) | 2026-12-15 20:34:26 EST |
| sase | [`93b59ce`](https://github.com/sase-org/sase/commit/93b59ce8771d14149e33395492e680f30d15f931) | feat(core): add the epic re-arm facade over the sase-core reducer | [sase-1yx.2.1.1.1.1](sase-1yx.2.1.1.1.1.md) | 2026-12-15 20:36:18 EST |
| sase | [`62abb2c`](https://github.com/sase-org/sase/commit/62abb2c00a1a9175584232a2310f59cda8e9ee0d) | feat(bead): re-arm reboot-killed epic waiters through a durable guarded proc | [sase-1yx.2.1.1.1.2](sase-1yx.2.1.1.1.2.md) | 2026-12-15 21:56:11 EST |
| sase | [`157dfd2`](https://github.com/sase-org/sase/commit/157dfd2a5283975360f0323f1675ac621e794c96) | fix(tui-kill): never target a gate with a running decision from any kill selection | [sase-1yx.2.1.4.1.2](sase-1yx.2.1.4.1.2.md) | 2026-12-15 21:59:10 EST |
| sase | [`d98be1f`](https://github.com/sase-org/sase/commit/d98be1fec150afda421672431226ae2df99a1d3d) | fix(install-venv): build sase\_core\_rs from a core at or past sase-core-revision.txt | [sase-1yx.2.1.5](sase-1yx.2.1.5.md) | 2026-12-15 23:02:27 EST |
| sase | [`0263557`](https://github.com/sase-org/sase/commit/0263557d84395178f03df0084b007047236b9919) | feat(agent): guard gate-owned processes from non-gate kills | [sase-1yx.2.1.4.1.1](sase-1yx.2.1.4.1.1.md) | 2026-12-15 23:32:10 EST |
| sase | [`fa5ebf8`](https://github.com/sase-org/sase/commit/fa5ebf84b5cb5ada8dd894ddaa77003bf2496378) | feat(axe): re-arm epic waiters a reboot killed with the epic\_rearm job | [sase-1yx.2.1.1.1.3](sase-1yx.2.1.1.1.3.md) | 2026-12-15 23:33:06 EST |
| sase | [`3d92f8a`](https://github.com/sase-org/sase/commit/3d92f8a70f15ac6ec603a5c570af81eea26158fa) | feat(axe): post same-boot crash notices and jump re-arm notices to the land agent | [sase-1yx.2.1.1.1.4](sase-1yx.2.1.1.1.4.md) | 2026-12-16 00:44:43 EST |
| sase--plans | [`sase--plans@b951a5c`](https://github.com/sase-org/sase--plans/commit/b951a5c6371e86a2e99d6cf72ab897f71fe5a613) | chore(plans): mark rearm\_dead\_epic\_waiters epic plan done | [sase-1yx.2.1.1.1](sase-1yx.2.1.1.1.md) | 2026-12-16 07:46:18 EST |
| sase | [`a7bc52c`](https://github.com/sase-org/sase/commit/a7bc52cf64b2c12c3c78817da236750d54fda5c3) | test(gate): prove creator kills leave live gate trees intact | [sase-1yx.2.1.4.1.3](sase-1yx.2.1.4.1.3.md) | 2026-12-16 07:49:24 EST |
| sase | [`9e7f0e4`](https://github.com/sase-org/sase/commit/9e7f0e43051d5b8e04fc088f0f87750e65650c68) | feat(monitor): notify reboot-lost monitors and re-arm pure sleep waits | [sase-1yx.2.1.2](sase-1yx.2.1.2.md) | 2026-12-16 08:27:04 EST |
| sase | [`b55fc94`](https://github.com/sase-org/sase/commit/b55fc94ea8463207a263183d7eb91c99e04a1ea3) | fix(agent-kill): guard live gate decisions during row kills | [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) | 2026-12-16 09:56:28 EST |
| sase--plans | [`sase--plans@6eef040`](https://github.com/sase-org/sase--plans/commit/6eef040d9cfb2f236de11e215080f46f01ef898e) | docs(plan): mark gate kill guard plan complete | [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) | 2026-12-16 09:58:35 EST |
| sase--plans | [`sase--plans@8ad9312`](https://github.com/sase-org/sase--plans/commit/8ad9312e6ed128729a55c2a0d3646b13387a180e) | chore(plans): mark the Bob loop epic 2 dispatch plan done | [sase-1yx.4.1](sase-1yx.4.1.md) | 2026-12-16 10:15:06 EST |
| sase--plans | [`sase--plans@ba02d6e`](https://github.com/sase-org/sase--plans/commit/ba02d6eeaa98155f84cf8043824b71dc7e676c66) | docs(plan): mark rails reboot and gate fixes plan complete | [sase-1yx.2.1](sase-1yx.2.1.md) | 2026-12-16 10:27:27 EST |
