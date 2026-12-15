# Bead: sase-1yx.3 — Pilot · identity live on every host, stuck agent notes settled

[Bead Pages](../README.md) / [sase-1yx](README.md) / sase-1yx.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.3` · **Size:** medium
**Created:** 2026-12-15 15:40:21 EST
**Plan:** [202612/bob\_loop\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

## Description

pilot: verify epic 1 is installed on athena, apollo, and the Mac, settle the stuck running agent notes with sase bob refresh, take an aggregate-only scan, and gate any missing install (dev-h).

## Notes

[2026-12-15T20:57:22Z · sase-1yx.3] IDENTITY LIVE: epic 1 identity is live on athena and apollo; Mac best-effort reachable. All three hosts speak `bob agents` requests/list/show/bind/update v1 and have the agent chip (bob-ledger-tools 1.187.34). Read-only checks taken 2026-12-15 ~15:50 EST.
- athena: bob 0.9.1+34.g36c7ed8 · sase 0.19.0+577.g32e111031 · sase-core-rs 0.46.6+1 · sase-bob 0.1.0 @ bf9585d (= origin main), editable from bobs-org/sase-bob, registered (sase_commands bob, sase_config, sase_macros, manifest) · `sase bob doctor`: 8 ok, 0 warn, 0 error (clean). Bob plugins: 12 enabled, 8 byte-identical to bob-plugins origin dc823b0; 4 (block-id-prompt, bob-ledger-tools, bob-navigation-hotkeys, task-status-cycler) hold dirty agent deploys from today at the same manifest versions as origin; rollout-2 `bob plugins sync` reconciles them.
- apollo: bob 0.9.1+34.g36c7ed8 · sase 0.19.0+577 · sase-core-rs 0.46.6+1 · sase-bob 0.1.0 @ bf9585d but still editable from the OLD path bobs-org/bob-sase (sase-org/sase-bob link dangles) · doctor: 8 ok, 0 warn, 0 error (clean). Plugins: 12/12 byte-identical to origin dc823b0 (its local bob-plugins checkout is 22 commits behind, so a no-pull `bob plugins list` shows 5 drift; checkout staleness only).
- Mac (best-effort, reachable): bob 0.9.1+39.gf503e0b · sase 0.19.0+532.g79ade3e40 · sase-core-rs 0.46.4+5 · OLD distribution bob-sase 0.1.0 @ 97180b4 (2 commits behind bf9585d) from bobs-org/bob-sase (sase-org/sase-bob link dangles) · doctor: 7 ok, 1 warn (bob.version; fixed by sase-bob 75f1a60), 0 error. Plugins: 12/12 byte-identical to origin dc823b0.
- chezmoi: source at 3c1d27ed (the rename commit) and applied on apollo and the Mac; no chezmoi update needed.
- Refresh (athena, `sase bob refresh`): before 11 notes = 9 running, 1 review, 1 unknown (9 not 8 because prep bound sase-1yx.land at 15:47). Result: 7 updated, 2 still running, 2 skipped, 0 errors. After: 2 running (both live: sase-1yx.land WAITING, tailnet-34.2 RUNNING), 1 review_thin, 1 review, 7 unknown. 6 of the 7 updates settled to unknown because those finished runs aged out of `sase agent list -a` (dev-c harvest work gives them true ends); 1 got review_thin (no return block).
- Scan (`sase bob scan --dry-run`): 0 tagged, 0 launchable, 0 refused; no route, mode, or refusal-reason buckets.
- dev-h: apollo and the Mac still need the sase-bob rename follow-through (checkout move + reinstall). Staged gate "Finish identity installs on apollo and the Mac" from this phase; its follow-up re-verifies and records IDENTITY INSTALLS (+ DEV-CLOSE: dev-h on success). If still pending or rejected at rollout-2, rollout-2 carries the apollo/Mac sase-bob reinstall.

## Dependencies

- **Blocks:** [sase-1yx.5](sase-1yx.5.md) ◐ · ⧖ 2026-12-15
