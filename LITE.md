# F1 Championship Edition — local browser lite

The local copy defaults to the Lite graphics preset (576p, with expensive effects reduced). The Options menu can select Ultra Lite (480p) or higher quality. The game data stays in the existing PS3_GAME folder, linked as `game/PS3_GAME`.

To start the already-built game, run `make serve` from this folder and open http://127.0.0.1:8090/ in a supported desktop browser. Keep the terminal open while playing. First load can take time while the browser compiles shaders.

## Pit stops

Press **O → Pit Stops** in single-player. **Automatic** is the default. **Interactive** restores the retail button prompts and the `PIT CREW` guide. The browser remembers your choice. Choose before pit entry. Changes during service apply to the next stop.

Request a stop with **Tab** or **SELECT** and drive into the pit lane. Use **T/Y** or the D-pad on track to choose tyres. The MFD's `AUTO` tyre setting leaves the compound to the game, independently of the pit-stop mode. Automatic caps service at three seconds and speeds up pit-lane travel. Total time depends on the circuit and garage location. The game still handles box alignment and release. Fuel and repairs depend on the race settings and car condition.

Verified in Chrome in an Interlagos Quick Race with keyboard input, scaled fuel and a test-set damaged front wing. Automatic mounted SOFT, refuelled, repaired the wing and returned control on pit exit with the timer visible and no prompts. Switching to Interactive restored both the countdown and the keyboard guide through a separate stop. Physical Pro 2 pit service and other race modes have not been retested.

## Controls

Connect the 8BitDo Pro 2, focus the game page, and press a button. Use the left stick to steer, R2 for throttle, L2 for brake, SELECT for pit request, START for pause, and the D-pad on track to select next pit tyres (Up SOFT, Down HARD, Left INTER, Right WET). Face buttons map by PS3 physical position (`B` = Cross/Select, `A` = Circle/Back, `Y` = Square, `X` = Triangle), and in Interactive mode a `PIT CREW` translation card appears while entering/servicing in the pits. The local build adds a DirectInput mapping for the Pro 2 on this Mac; standard Gamepad API controllers also use the port's existing mapping.

Keyboard: W/S accelerate and brake, A/D steer. In menus WASD or arrows navigate, Enter/Space/Z select, and Escape/X go back; Escape pauses while driving and in the pit lane. On default in-game controls (Configuration A), 1/2 (or Ctrl/Shift) shift down/up, E looks back, C changes camera, Tab requests a pit stop (Select), and Space/Z, F, C, Q/E, 1/2 answer interactive pit-crew prompts; I/J/K/L look around and B looks back. T/Y cycle the next pit-stop tyre forward/back, G cycles traction control, H toggles ABS, V toggles FPS, O opens browser options, U toggles fullscreen, and M toggles sound. Backtick (`) toggles typing mode; press it again to return to game controls. The original function keys remain as optional aliases.

## Rebuilding

To rebuild with the local toolchain, run `source emsdk/emsdk_env.sh`, then `make bootstrap` and `make build`. Emscripten 3.1.74 and 4.0.9 lack flags this source uses; the local build uses 7.0.0. `make bootstrap` derives executable code from the game data, so do not share its generated files.
