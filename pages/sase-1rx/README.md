# Bead: sase-1rx — Provide local XCTest execution for bob-mac-capture agents

[Bead Pages](../README.md) / sase-1rx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1rq.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rq.4.1.land/README.md) · **Size:** large
**Created:** 2026-11-07 15:08:22 EST

## Description

Proposed by sase-1rq.4.1.4 note 2 and corroborated during sase-1rq.4.1 landing. bob-mac-capture AGENTS.md explicitly records that the tailnet mac has only Command Line Tools and no XCTest; Scripts/typecheck-tests.sh lines 40-58 probes XCTest and otherwise compiles against Scripts/typecheck/XCTest.swift, which is a typecheck-only stub. The approved epic plan documented twelve tests that had never passed CI despite local typechecking. Decide with Bryan whether to install full Xcode on the existing mac or offer another agent-accessible macOS/Xcode host, then provide a documented scratch-checkout command that executes the AppKit XCTest targets. Keep portable-check on Linux and the existing unfiltered macOS CI gate. Acceptance: an agent can run the affected tests locally, see a deliberately failing assertion fail, and run the restored tests successfully. Large because provisioning, installation approval, host choice, and execution workflow need planning; no install authorized by this bead itself.

---

\## Feature proposal

Provide an agent-accessible macOS host with real XCTest and a documented local execution workflow for bob-mac-capture.

The epic repairs existing failing tests and proves master CI green. Host/toolchain provisioning predates the epic, requires a separate owner decision, and is not required for the completed CI fix.

## Lineage

```mermaid
flowchart TD
    n0["sase-1rx: Provide local XCTest execution for bob-mac-capture agents [ready]"]
```
