# Bead: sase-20q — Split the Bob plugin API reference to meet the develop page budget

[Bead Pages](../README.md) / sase-20q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10.1.7.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.7.1.land/README.md) · **Size:** medium
**Created:** 2026-12-19 06:51:03 EST

## Description

Proposed by sase-1yx.10.1.7.1.2 note 1 and also reported in sase-1yx.10.1.6 note 1. The single page collects all plugin contracts. Move coherent API sections to linked development pages, preserve links and navigation, and verify the mounted docs without increasing the 8,000-word cap. The separate bank.md link warning is outside this task. Use sase repo open gh:bobs-org/bob-plugins and bob-cli. No deployment.

---

\## Bug

- **Location:** `bobs-org/bob-plugins docs/develop/plugin-apis.md, mounted by bob-cli at docs/develop/plugins/plugin-apis.md`

Run BOB_CLI_DIR=<opened bob-cli> npm run docs:check in bob-plugins. The bob_docs.markdown counter measures 10,348 words at 302886fd and 10,377 both before and after fe40ea3d and at 4bc50ed5 (bob-cli 472cc17f). The develop cap is 8,000.

Persistent lint warning in the plugin and combined Bob documentation gates.

## References

- file:explicit:bfaa0c075cd54bdbc92bcd88

## Lineage

```mermaid
flowchart TD
    n0["sase-20q: Split the Bob plugin API reference to meet the develop page budget [open]"]
```
