# Keyboard (AULA F75 Max) - design

Detailed reference: `services/hostlayer/README.md`. This is the short version.

## Two layers of control

1. **Board firmware (stored on the keyboard).** Keycap fixes (backtick -> PrintScreen, Win/Alt swap, Alt_R -> Ctrl_R,
   PgUp/PgDn/End -> keypad `*` `/` `-`) and F1, F3, F5-F12 -> F13-F22. Written once over the vendor HID protocol
   (64-byte feature reports on the `0xFF13` collection of `MI_03`, `AA 55` trailer, 35 ms pacing, ACK per step).
   Write-only: the board cannot report its settings, so the host must track them. Tooling for this is not on `main`.
2. **Host layer (AutoHotkey v2 on the PC).** Gives F13-F22 meaning: tap/hold, focus-or-launch, per-app branches,
   and a sticky num layer.

## Host layer components

| File | Role |
| --- | --- |
| `core.ahk` | Pure: config parsing and validation, chord compilation, app resolution, tap-hold state machine, layer resolution. No hotkeys, Send, GUI or writes. |
| `engine.ahk` | Impure: hotkey registration (`$*F13` and `$*F13 up`), timers, Send, window activation, tray (Pause / Reload / Exit), single-instance mutex, `/validate` mode. |
| `lib/jsonparse.ahk` | Recursive-descent JSON parser in pure AHK (no COM, no DLL). Strips a UTF-8 BOM. |
| `layers.json` | Live bindings and layers. `layers.example.json` shows every action kind. |
| `tests/mirror.py` | Python port of `core.ahk` with matching step labels, so the logic can be executed and tested. |
| `tests/hotkeynames.ahk` | Proves the compiled hotkey names are accepted by AutoHotkey. |

## Data flow (one key press)

1. Board sends F13-F22 (or a num-layer key while the layer is on).
2. `engine.ahk` hook catches down and up edges with any modifiers.
3. `core.ahk` state machine: tap-only fires on down; tap/hold waits `tapHoldMs` (200 ms). Autorepeat while pending or
   held is swallowed. A late timer after a tap is ignored.
4. Action runs: `send` chord, `focusApp` (activate or cycle, else launch), `byApp` branch by foreground exe,
   `builtin` Alt+Tab flip / browse, `layerToggle`, or `swallow`.

## Key decisions and why

- **Do not flash QMK.** No stock firmware dump exists; flashing would permanently lose wireless and the TFT screen.
- **F13-F22 as the bind surface.** No physical keyboard sends them, so they never clash with the laptop keyboard and
  the global hook barely matters.
- **Pure / impure split with a Python mirror.** AHK has no test runner and a load error opens a modal dialog; the
  pure half is mirrored into Python and tested there.
- **Space and CapsLock protected.** Earlier nav-on-Space and Esc/Ctrl-on-CapsLock changed ordinary typing.
- **Startup shortcut, not Run key or task.** No admin, works on a managed PC, visible to Jon.
- **Invalid config on reload keeps the old one.** A typo never leaves a dead keyboard.
- **Alt is always released** (key-up, pause, reload, exit) so the hold-to-browse switcher cannot strand it.

## UI

No window UI on `main`. Feedback is the tray icon, tooltip and tray tips (num layer state, reload errors). If the
desktop app on `feat/aula-desktop` is merged, Jon's house rules apply: dark mode with translucency, white text and
icons inside filled shapes and buttons, no "sliver" accent stripe on one box edge, no generic logo.
