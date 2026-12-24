# Keyboard (AULA F75 Max) - project

## What it is for

Make Jon's AULA F75 Max do more than its stock firmware allows, without flashing it. The firmware already holds a
remap (keycap fixes, F-row sends F13-F22). The host layer on the PC turns those ten unique F13-F22 codes into
tap/hold actions chosen from Jon's measured usage (app switches, copy/paste, save, undo) and adds a sticky num layer.

## Who uses it

Jon, on the Windows PC the keyboard is plugged into.

## Goals

- Faster everyday work in SolidWorks, InDesign, Photoshop, Outlook and Chrome: focus-or-launch apps, undo/redo,
  copy/paste, save/save as, media keys, all on the F-row.
- Typing feels exactly like no software is running. Only F13-F22 are hooked, plus twelve keys while the num layer
  is on.
- Bindings live in one file (`services/hostlayer/layers.json`), reload live with `Ctrl+Alt+R`, and a bad config
  never leaves a dead keyboard.
- No admin rights, no Run key, no scheduled task: a Startup shortcut Jon can see and delete.

## Non-goals

- No custom firmware (QMK / SonixQMK). Irreversible without an SWD dump, and it would lose wireless and the screen.
- No per-device filtering (would need Interception / AutoHotInterception drivers). Accepted limit.
- No bindings on Space or CapsLock. Tried and removed: they changed how ordinary typing feels.

## Product principles

- Evidence first: every binding on `main` is justified by measured usage (see the table in
  `services/hostlayer/README.md`). Media keys sit where nothing else wanted to be because their use cannot be measured.
- A sticky layer always gives feedback (tray tooltip and tray tip).
- Tap-only bindings fire on key-down with no delay; tap/hold waits `tapHoldMs` (200 ms).

## Current status (last checked 2026-12-24)

- `main` at c236784 (2026-08-11): AHK v2 host layer, 137 mirror tests, gate lane, startup scripts.
- Open work on other branches, not merged to `main` (PRs 1 and 2 point at two of them):
  - `feat/encoder-host-layer` - encoder knob support, probe logging.
  - `feat/aula-desktop` - a desktop app (screen uploads, per-app rules, App menu) and the HID stack.
  - `codex/f75max-efficiency` - optimised control stack, LCD and lighting control.
- The Python HID client (`services/hid`) and protocol contracts described in `docs/PROJECT-LOG.md` are not on
  `main`. They are on `feat/aula-desktop` and `codex/f75max-efficiency` (both add `services/hid` and
  `services/device_audit`; `feat/aula-desktop` also adds `apps/desktop`). Which branch Jon wants kept: Unknown - ask Jon.

## Related

- A separate AutoHotkey script (not in this repo) gives the Fn key's "Web Favorites" code its own action.
