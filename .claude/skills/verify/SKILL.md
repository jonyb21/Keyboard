---
name: verify
description: Use before you call any change in Keyboard (AULA F75 Max) done, open a pull request or ship it, and whenever Jon asks to test, check or prove a change. Runs the checks in docs/TEST.md for the parts you touched, on the machine where they run, and reports pass or fail.
---

# Verify Keyboard (AULA F75 Max)

The test commands, what each covers and the pass criteria are in `docs/TEST.md`. Keep the commands there; this skill says when and where to run them and how to report.

## When

- Before you report a change as done, open or mark a pull request ready, or ship it.
- Run only the rows in `docs/TEST.md` that cover what you changed. Run each once. Do not repeat a passing check unless something it covers changed, and do not benchmark unless the owner asks.

## Where

Runs here (cloud container or any PC):
- The Python tests in `docs/TEST.md`. The launch-path test only passes on Windows, where the apps exist.

Needs a real PC or device:
- The Windows PC with the keyboard attached: `tools/validate.ps1`, the AutoHotkey syntax gate, `/validate`, hotkey-name test and live key behaviour.

From a cloud thread, reach a PC through Remote Control. If you cannot reach it, say which checks did not run.

## Never

- Never run an `.ahk` syntax check without `/ErrorStdOut`: a load error opens a modal dialog and hangs.
- Never write to the keyboard unless the owner asks.

## Report

Pass or fail for each check that you ran, with the counts. Name each failure and say whether it also fails on the default branch, or is a known environment gap listed in `docs/TEST.md`. List the checks that you did not run and why.

Last container run (2026-12-24, on the same commit): 137 run, 136 pass, 1 fail (the launch-path test, expected off Windows); AutoHotkey checks not run.
