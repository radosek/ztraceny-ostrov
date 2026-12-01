# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Rust port of the Czech adventure game *Ztracený Ostrov* (2000, Delphi 4/5 + DelphiX). Engine reimplemented from the shipped `Ostrov.exe`; runs the original `Data.dat` and scripts unchanged. No game data in the repo — every run/test that touches content needs a path to a user-supplied game folder (the one containing `Data.dat`).

## Commands

```sh
cargo run --release -p ztraceny-ostrov -- "/path/to/game"     # desktop
cargo test -p ostrov-core                                      # core tests
cargo test -p ostrov-core <name>                               # single test
cargo test --workspace --exclude ostrov-web                    # what CI runs
./web/build.sh                                                 # wasm + bun bundle → web/dist (needs wasm32 target, wasm-bindgen-cli matching Cargo.lock)
./scripts/package-macos.sh | ./scripts/package-linux.sh        # release packages
```

Debug/verification tools in `core/examples/` (all take `<game-dir>`):
- `headless <game-dir> <out-dir> "t=20000,c=20400:288:286,t=26000"` — scripted run on the virtual clock (`t=` advance to ms, `c=time:x:y` click), dumps frames.
- `autoplay <game-dir> 5000` — exploration bot; `replay <game-dir> <walkthrough.txt> <out-dir> [first] [last]` replays a bot walkthrough (e.g. `docs/walkthrough-bot.txt`) dumping a frame per step (`REPLAY_SAVE`, `REPLAY_REALTIME` env).
- `worldcheck`, `rooms`, `dumptext`, `flcinfo`, `flccheck` — inspect world/scripts/text/FLC.

## Architecture

Workspace: `core` (`ostrov-core`, all engine logic), `native` (winit + pixels/wgpu + rodio + gilrs runner, package `ztraceny-ostrov`), `web/wasm` (`ostrov-web`, wasm-bindgen) + `web/src/player.js` (browser mount API for boxb.org, IndexedDB via `idb`), `extract` (archive → PNG/WAV). `tools/probe` is excluded from the workspace: a `ddraw.dll` built for Windows to capture reference frames from the original under Wine (Docker in `tools/probe/docker`).

Key ideas spanning multiple files:
- **Data-driven game.** All room/hotspot behaviour is bytecode in `Data.dat` entry `0x30`, run by one interpreter (`game.rs`, mirrors `TWorld.ExecRegion`). Only start state, inventory combos, a few room special cases, music/ambient tables and the cannon minigame (`minigame.rs`) are hardcoded. Never transcribe per-scene logic.
- **Async on a virtual clock.** The original is nested blocking loops paced by `timeGetTime()`. `sched.rs` provides a single-threaded executor; each busy-wait becomes `clock.until(t).await`. Frontends just advance the clock in real time; headless tools advance it instantly — so the core is deterministic and frontends stay thin. Blocking routines live in `blocking.rs`, main loop in `session.rs`, program entry (logo, autosave menu, sessions) in `app.rs`, drawing in `render.rs`.
- **Fidelity to the exe.** Code comments cite VAs in `Ostrov.exe` (e.g. `0x45c8c8`). `docs/ENGINE.md` (+ `ENGINE_A…E`) is the reverse-engineered spec and `docs/FORMATS.md` the file formats — read them before changing engine behaviour; don't guess.
- Frame buffer is 640×480 RGB565 (`screen.rs`); frontends convert/scale (`native/src/filter.rs` has picture modes: integer, CRT, xBRZ…).
- Saves/settings live in the per-user data dir `ztraceny-ostrov/` (`SaveGame/auto.sav`, `settings.cfg`); translations load from `lang-<code>.txt` in the game folder (`lang.rs`).

## Constraints

- Never commit game assets, extracted data or quoted game text (copyright; see README rights note).
- CI: `.github/workflows/release.yml` builds macOS/Windows/Linux + web; `v*` tags publish.
