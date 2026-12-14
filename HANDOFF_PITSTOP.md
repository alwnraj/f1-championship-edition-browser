# Pit-stop & 8BitDo Pro 2 handoff

## Purpose
Local F1 Championship Edition browser build. Automatic pit service is implemented in the offline browser Options drawer. See the verification notes below for coverage and open questions.

## User instructions
- Do not use subagents. Do not overengineer. Do not make changes for questions alone.
- When downloading packages, choose versions at least two weeks old; do not install the latest packages.
- Preserve existing uncommitted changes, supplied PS3 game files (`game/PS3_GAME`), existing user profiles (`8090`/`8091`), 8BitDo Pro 2 support, and single-key WASD-focused keyboard controls. Do not publish or commit game data or derived executable files.
- **Do NOT touch the `geom_op0` / `spu.cpp` freeze yet** unless the user asks — they explicitly asked to keep a note of it and work **only** on Automatic Pit Stops next.

## Current state
- Working project: `browser-lite/` (HEAD `0d6421d` + uncommitted changes; inspect `git status`, do not reset).
- Built site is staged in `build-wasm-web/site/`. Start with `make serve` (`http://127.0.0.1:8090/`) when needed, and rebuild with `PATH="/opt/homebrew/bin:$PATH" && source emsdk/emsdk_env.sh && make build` (Emscripten 7.0.0).
- **Verified & completed (keyboard + pit stops):**
  - Full end-to-end Interlagos pit stop verified on keyboard (Pit Request `Tab`, `T`/`Y` tyre choice including inside pit-entry corridor, `SOFT` mounted via `hle_mfd.cpp`, refuelling, tyre wear reset, front-wing repair, clean pit exit, `Escape` pause in pit lane/box).
  - Fixed Broadcast OSD missing space glyph / UTF-8 dash, `hle_mfd.cpp` `in_pit_box` check & DNF/retired badge cleanup, and `Escape` pause inside pit lane.
- **Verified & completed (8BitDo Pro 2 live capture + fixes):**
  - Captured a live physical `8BitDo Pro 2 (Vendor: 2dc8 Product: 6006)` Bluetooth DirectInput (`D` mode, `mapping=""`, 10 axes / 16 buttons) roll-call + Silverstone lap + pit stop in Chrome, confirming exact raw indices:
    - `B` (bottom) = `bt[1]` (`×`), `A` (right) = `bt[0]` (`○`), `Y` (left) = `bt[4]` (`□`), `X` (top) = `bt[3]` (`△`)
    - `L1` = `bt[6]`, `R1` = `bt[7]`, `L2` = `bt[8]` + `ax[4]` (`-1..+1`), `R2` = `bt[9]` + `ax[3]` (`-1..+1`)
    - `SELECT` = `bt[10]` (Pit Request), `START` = `bt[11]` (Pause), D-Pad hat = `ax[9]` (`Up=-1`, `Down=0.143`, `Left=0.714`, `Right=-0.429`, `Neutral=3.286`), Left Stick = `ax[0..1]`, Right Stick = `ax[2], ax[5]`.
  - Fixed in `src/runtime/host_web.cpp`, `src/runtime/hle_mfd.cpp`, and `src/wasm/index.html` and rebuilt:
    - Guarded untouched DirectInput `L2`/`R2` axes (`0.0` before first pull in Chrome) so triggers start at `0%` instead of stuck `lt=50% / rt=50%` with `L2 + R2` held down.
    - Honored `L2`/`R2` digital switch clicks (`bt[8]`/`bt[9]`) and `> 15%` travel in menus & pit box (`!drive`), while suppressing `D2_L2`/`D2_R2` gear bits during analog driving (`drive == true`).
    - Added an automatic color-coded `PIT CREW` Broadcast OSD translation card (`player_in_pit_guide()` in `hle_mfd.cpp`, drawn top-center in `host_web.cpp`) that appears only during pit-lane entry/pit-box servicing and adapts to 8BitDo Pro 2, Keyboard, or generic Gamepad.
    - Added the **8BitDo Pro 2 (Gamepad)** mapping table to the `O` Options drawer in `src/wasm/index.html`.
  - Verified live in Chrome (mocked `2dc8:6006` DirectInput frames on isolated port) + `verify_invariants.py` (22/22), `flags.py --check`, `patches.py --check`, `deploy/deploy.py --dry-run`, `tools/protocol_conformance.mjs` (35/35).
  - Note: a follow-up physical Pro 2 pit-stop run hit the separate `geom_op0` freeze at `t=104.6 s` before reaching the pit box, so the new `PIT CREW` OSD card and trigger fixes have not yet been observed on physical hardware in the pit box.

## Automatic pit stops

- In **O → Pit Stops**, Automatic is the default. Interactive preserves the retail prompts and adaptive `PIT CREW` card. The browser saves `autoPits` in its existing host configuration. The WASM setter changes the requested mode. `mfd_pad_filter` holds the current mode through pit states 2 and 1. The game still requires a pit request and manual entry.
- There is no retail menu toggle. EBOOT TOC `0x70F138 - 21952 = 0x709B78` points at `0x100DB368`. Other systems read the same word, so leave it and the car's human flag intact. The track logic pointer at `0x100DB3B8` and its flags at +2056 also stay intact.
- EBOOT probes in `src/tools/recomp.py` clear the extracted human bit in r11 immediately before three AND instructions in Automatic. `0x1516B8` selects timed service at `L_1516CC`, `0x121914` enables the native tyre and fuel work at `L_1219F8`, and `0x151720` selects repair at `L_15186C` before normal release. AI cars already have this bit clear.
- Driver state 0x24 is registered via `sub_005F87C8` and its vtable includes `sub_005F833C` and `sub_005F8A18`. The hook in `hle_mfd.cpp` skips only its two pit transitions into `sub_00158DAC` (LR `0x5EA7EC` and `0x6034C0`). Pit-lane control handover remains in place. The separate ONLINE hook table is unchanged.
- The driver-state hook alone does **not** suppress the independent button HUD. The pit overlay loads `Animations/pitcrew/Overlays/Buttons.gtf` and `Bar.gtf` in `0x33C890`. Its draw function `0x33E4A8` calls `0x33DA38` for the QTE and `0x33E2A4` for the timer. Skip only the first in Automatic. The separate host guide is gated in `mfd_pad_filter`.
- After changing EBOOT hook registrations, run `python3 src/tools/recomp.py` before `make build` with the local Emscripten environment. Generated sources are local only. No new packages or runtime flags are needed.

### Faster Automatic service and travel

- The current build caps service at three seconds at 0x1516E0. The three calls to 0xC09DC in the pit driver use a 35 m/s cruise target for the human car. At 0x11C698, scale the temporary velocity used in position integration only during lane travel. The speedometer does not reflect this distance multiplier. Leave box alignment and low-target exit turns alone. Boosting through alignment caused a missed stop in testing.
- Final keyboard retest in isolated Chrome at Interlagos (Renault, same test-set wing damage as below) measured 12.2 s from entry takeover to handback including 3.0 s of service. SOFT mounted via 0x121A34, fuel 47.06 → 90 kg, wing restored, no prompts seen. Handback at 26.4 m/s, then acceleration to 37.1 m/s. Other tracks, stalls and traffic remain untested. This is a measured time, not a fixed total.

### Earlier Chrome verification

- On the same build, selecting Interactive in O restored the retail countdown and keyboard `PIT CREW` guide. With prompts left to time out, SOFT mounted via `lr=0x5F84DC`, fuel reached 90 kg, the wing was repaired and keyboard control returned on the exit road.
- Interlagos Quick Race, Lite, 20% race distance, scaled fuel, damage on, fresh headless Chrome on 127.0.0.1:18197. The initial build serviced the car but still drew prompts. After the HUD hook, 60 screenshots spanning approach, service and release showed the crew and stop timer without button icons, countdowns or the host guide. No QTE inputs were sent.
- Final test used keyboard control, including reversing from the grid to reach the entry, Tab for the request and T twice for SOFT. For a repeatable repair test, the harness cleared bit 0x10 in physics +2432 in the test session. The HUD showed front-wing damage. The game restored `0xffffffef → 0xffffffff` at service. No fuel, wear, mount, stop or release values were injected.
- Runtime logged `mfd: pit stop mounting SOFT tyres (type=0 comp=1, lr=0x121A34)`. Fuel rose 47.02 → 90 kg, sampled tyre wear fell ~2% → 0%, dry compound changed 0 → 1 and the stop count rose 0 → 1. The car left the box, traversed the lane, returned control (`[qa] drive 1`) and accelerated under W from 16.7 to 48.6 m/s. The scripted driver continued straight into the wall after handback. A clean rejoin of the racing line was not tested.
- The final Automatic run did not test collision-generated damage, physical gamepad input, other race modes, penalties or repeated stops. An earlier attempt froze before racing. No changes were made to the separate SPU issue.

## Known separate issue (ON HOLD — do not fix unless user asks)
- **SPU `geom_op0` deadlock** (`pc=05c88`, `line=0x10414e80`, `res=0x10414f80`):
  - Reproduced twice: once at `t=740.4 s` (~12.3 min, `idx=392..400`, `w4=391`, `w12=968`) and once at `t=104.6 s` in live capture `pro2_capture_v2` (`spu1 idx=271`, `spu4 idx=266`, `w4=1250`, `w12=1251`, `recs=1240:ff,240:fe,1248:c0,1248:e0,240:fe,0:00`).
  - Root cause proven: non-atomic `memcpy` tearing in `src/runtime/spu.cpp:688-695` between concurrent 16-byte `PUT` (`geom_op0.cpp:320`) and `0x60`-byte `GET` (`geom_op0.cpp:205,311`) on `B + 128` (`0x10414f00`) under WebAssembly pthreads on ARM64, causing phantom done bits to advance `base` past active jobs and trap workers forever on unsigned `idx - base > 95` underflow (`geom_op0.cpp:252-254`).
  - Minimal fix when requested: make aligned 16-byte/done-record DMA on `B + 128` quadword-atomic (e.g., via `atomic_lock`) in `src/runtime/spu.cpp`, and log `q[5..6]` in `hle_geom.cpp:1180`.
