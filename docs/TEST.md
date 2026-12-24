# Keyboard (AULA F75 Max) - tests

Agents: the verify skill in `.claude/skills/verify/` (added separately) runs these checks; keep the commands here, not there.

Jon's rules: test once on the machine where it runs (the PC the keyboard is on). Don't
benchmark unless asked. Don't repeat a passing test unless something it covers changed.

## Commands

Run from the repo root on Windows.

| Command | Covers | Pass | Time |
| --- | --- | --- | --- |
| `powershell -ExecutionPolicy Bypass -File tools\validate.ps1` | Gate lane: AHK syntax gate on every `.ahk` (`/validate /ErrorStdOut`), `engine.ahk /validate` on `layers.json` and `layers.example.json`, `tests\hotkeynames.ahk`, the Python suite | Prints `ALL CHECKS PASSED`, exit 0 | Seconds |
| `cd services\hostlayer; py -m unittest discover -s tests` | 137 tests: config validation and protected keys, layer resolution, tap-hold table TH-01..TH-14, autorepeat, late hold, BOM, launch paths exist on disk | `OK`, exit 0 | Under 1 s |
| `& "C:\Program Files\AutoHotkey\v2\AutoHotkey64.exe" services\hostlayer\engine.ahk /validate services\hostlayer\layers.json` | One config. Registers nothing, leaves no process. | `PASS`, exit 0 | Seconds |

Never run an `.ahk` syntax check without `/ErrorStdOut`: a load error opens a modal dialog and hangs.

`test_shipped_focus_app_launch_paths_exist_on_disk` checks the app paths in `layers.json` exist, so it only passes on
the PC those apps are installed on.

Last checked 2026-12-24 in a Linux container (Python 3.13): 137 run, 136 pass, 1 fail (the launch-path test above,
expected off Windows). AutoHotkey checks were not run (Windows only).

## Only on a real PC

- **The Windows PC with the keyboard attached:** AutoHotkey syntax gate, `/validate`, hotkey-name test, live key behaviour,
  startup shortcut.
- Board firmware changes (remap, lighting) need the keyboard wired over USB and the HID tooling (not on `main`).
  Do not write to the board unless Jon asks.

## Manual end-to-end check (after changing bindings or the engine)

1. Run `tools\validate.ps1` and get `ALL CHECKS PASSED`.
2. Press `Ctrl+Alt+R` in the running engine (or start it). Tray tip shows no error.
3. Tap F1 in Notepad after typing: undo works. Hold F1: redo.
4. Tap F9: tray tip says num layer on; `u i o` type `7 8 9`; Space is still Space. Tap F9 again: off.
5. With Chrome open behind another window, tap F3: Chrome comes to the front.
6. Close any app the test opened.
