# Bead: sase-1gb — bob-cli zsh first-tab completion flakes under the full parallel suite

[Bead Pages](../README.md) / sase-1gb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1g6.land` · **Size:** large
**Created:** 2026-10-04 20:59:47 EDT · **Closed:** 2026-11-27 10:10:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1g6][1] | Proposed by sase-1g6.4 during listen-card landing; parallel zsh flake, not listen-card work |
| related | [bead:sase-1v9][2] | Another bob-cli test-suite failure (zsh first-tab completion flake); check whether it is among the 22 failures |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g6/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1v9/README.md

<!-- sase:links:end -->

## Description

On the sase-1g6.4 tree, `cargo test --test cli completion::zsh_adapter::real_zsh_first_tab_completes` failed once inside the full parallel suite with "zpty driver failed" after the test had already printed SETUP OK and FIRST-TAB OK. The same test passed when rerun in isolation on that tree and on clean origin/master. Fail rate observed: 1 failure in 1 full-suite run, then pass in isolation. Not reproduced serially. The test lives at tests/cli/completion/zsh_adapter.rs::real_zsh_first_tab_completes. This is unrelated to highlights audio; the listen-card diff does not touch the zsh adapter.

---

\## Flake report

- **Test:** `completion::zsh_adapter::real_zsh_first_tab_completes`
- **Repro:** `cargo test --test cli completion::zsh_adapter::real_zsh_first_tab_completes
`

On the sase-1g6.4 tree, `cargo test --test cli completion::zsh_adapter::real_zsh_first_tab_completes` failed once inside the full parallel suite with "zpty driver failed" after the test had already printed SETUP OK and FIRST-TAB OK. The same test passed when rerun in isolation on that tree and on clean origin/master. Fail rate observed: 1 failure in 1 full-suite run, then pass in isolation. Not reproduced serially. The test lives at tests/cli/completion/zsh_adapter.rs::real_zsh_first_tab_completes. This is unrelated to highlights audio; the listen-card diff does not touch the zsh adapter.

## Notes

[2026-11-27T15:10:07Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: bob-cli f00854be (2026-10-27, bob-cli-d7.3 'make PTY drivers tolerate load') rewrote this test's zpty driver: fixed sleep 0.5/zpty -r -t 10 after Ctrl-C replaced by prompt-readiness waits with a 25s deadline, which is the post-FIRST-TAB stage where 'zpty driver failed' occurred. sase-1v9's 22 bob-cli failures do not include zsh_adapter.

## Lineage

```mermaid
flowchart TD
    n0["sase-1gb: bob-cli zsh first-tab completion flakes under the full parallel suite [closed]"]
```
