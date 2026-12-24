# CLAUDE.md (Keyboard)

Host-side control for Jon's AULA F75 Max Gasket keyboard (SONiX `0C45:800A`). On `main` this is the AutoHotkey v2
host layer: it gives the F-row (which the board's own firmware remap makes emit F13-F22) tap/hold actions and a
sticky num layer. The board stores its key remap in its own memory, so it types correctly on any PC with nothing
installed; this repo only adds meaning to F13-F22.

- Runs on: Windows, the PC the keyboard is plugged into. Whether the host layer is installed at logon there: Unknown -
  check on that PC.
- This repo is public. Do not write PC names, user names, paths under a user profile, private repo names or notes
  about Jon's other projects into it.
- Needs AutoHotkey v2 at `C:\Program Files\AutoHotkey\v2\AutoHotkey64.exe` (no `.ahk` file association; always
  launch through the exe) and Python (`py`) for the mirror tests.

## Commands

```powershell
& "C:\Program Files\AutoHotkey\v2\AutoHotkey64.exe" services\hostlayer\engine.ahk    # run
powershell -ExecutionPolicy Bypass -File tools\validate.ps1                           # full gate lane
cd services\hostlayer; py -m unittest discover -s tests                               # Python mirror suite
powershell -ExecutionPolicy Bypass -File startup\install-startup.ps1                  # start at logon
```

Details and pass criteria: `docs/TEST.md`.

## Folder map

- `services/hostlayer/` - `core.ahk` (pure logic), `engine.ahk` (hotkeys, timers, tray, `/validate`),
  `lib/jsonparse.ahk`, `layers.json` (live bindings), `layers.example.json`, `tests/` (Python mirror + AHK
  hotkey-name test), `README.md` (bindings and design, the best reference).
- `startup/` - install / uninstall the Startup-folder shortcut.
- `tools/validate.ps1` - the gate lane.
- `docs/PROJECT-LOG.md` - 2026-08-10 session record: hardware, protocol research, decision not to flash QMK.

## Rules for agents here

- `core.ahk` and `tests/mirror.py` carry the same step labels (`TH-L1`..`TH-L8`, `LR-L1`..`LR-L3`). Change one,
  change the other.
- Never bind `space`, `capslock` or `Ctrl+Alt+Shift+V` (InDesign Paste in Place). The validator refuses them; do not
  weaken `HL_ProtectedKeys()` or its tests.
- Register hotkeys as `$*F13` and `$*F13 up` (claims every modifier and both edges). Bare `F13` leaks.
- Run `/validate` before wiring a config into logon. A broken config at logon opens a dialog that blocks typing.
- Never remap key_index 96 (Fn) on the board. It is unrecoverable from software.
- Do not flash QMK or any custom firmware (no stock firmware dump exists; it would kill wireless and the screen).
- `docs/PROJECT-LOG.md` sections 4-6 and 8 describe `services/hid`, `contracts/` and report files that are NOT on
  `main`, and an older binding table. Trust `services/hostlayer/README.md` and the code for current behaviour.

## Docs

- `docs/PROJECT.md` - purpose, goals, status, open branches.
- `docs/DESIGN.md` - architecture, decisions.
- `docs/TEST.md` - test commands, pass criteria, manual check.
- `services/hostlayer/README.md` - bindings, num layer, action kinds, limitations.
- `docs/PROJECT-LOG.md` - research record (partly stale, see above).
