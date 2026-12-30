# C64 Keyboard Test Plan for THEA1200

## Purpose

This plan defines how to verify THEA1200 physical keyboard and controller input for Retrobro C64. It is a test plan only; it does not build an emulator or installer.

## Preconditions

- A proven THEA1200 USB launch method exists.
- A selected emulator path exists: standalone VICE or VICE libretro.
- Legal C64 test media is available, or the emulator can boot to BASIC without bundled media.
- THEA1200 hardware or a reliably equivalent captured environment is available.
- Key-event capture tooling is approved and safe for the target environment.

## Evidence to capture

For every physical key or controller input:

| Field | Requirement |
|---|---|
| Physical label | Record the exact printed label on THEA1200. |
| Physical position | Record row/column or nearby keys; photograph/manual reference if available. |
| Input event | Capture actual event name/keycode/scancode; do not infer. |
| Press/release behavior | Confirm both transitions and repeat behavior. |
| Modifier behavior | Confirm Shift/CTRL/Commodore candidates and lock/toggle behavior. |
| Emulator result | Record C64 key/action produced. |
| Notes | Record conflicts, launcher reservations, or usability issues. |

## Phase 1 - Physical event capture

1. Capture all letter keys A-Z.
2. Capture number row 0-9.
3. Capture punctuation and symbol keys, including `*`, `@`, `:`, `;`, `+`, `-`, `=`, `/`, comma, period, pound, and arrows if present.
4. Capture cursor keys.
5. Capture Shift, CTRL, Alt/Meta/logo keys, Caps/Shift Lock, Escape, Tab, Home, Insert/Delete, Return, and Space.
6. Capture F1-F8 or all available function keys.
7. Capture any dedicated RUN/STOP, RESTORE, menu, reset, or help keys.
8. Capture controller/joystick directions and buttons.

## Phase 2 - BASIC typing smoke test

At the C64 BASIC prompt, verify:

- Letters A-Z type correctly.
- Numbers 0-9 type correctly.
- `LOAD"*",8,1` can be typed exactly.
- `LIST`, `RUN`, and `SYS` can be typed and submitted.
- Backspace/delete and insert behavior is understandable.
- Cursor movement edits a BASIC line predictably.
- Shifted symbols needed for filenames and BASIC syntax are reachable.

## Phase 3 - C64 special keys

| Feature | Test |
|---|---|
| RUN/STOP | Confirm it interrupts or stops a BASIC program where expected. |
| RESTORE | Confirm emulator exposes RESTORE/NMI behavior or document limitation. |
| Commodore key | Confirm combinations needed for symbols/shortcuts work. |
| SHIFT LOCK | Confirm lock/toggle behavior or document replacement. |
| Function keys | Confirm F1, F3, F5, F7 and shifted F2, F4, F6, F8 behavior. |
| CLR/HOME | Confirm home and clear-screen behavior. |
| Cursor keys | Confirm all four directions and shifted variants if relevant. |

## Phase 4 - Symbolic vs positional comparison

Run the same tests with both mapping strategies if the selected emulator supports them:

| Criterion | Symbolic mapping | Positional mapping |
|---|---|---|
| BASIC typing accuracy | Record result | Record result |
| C64 game compatibility | Record result | Record result |
| Special key access | Record result | Record result |
| User learnability | Record result | Record result |
| Conflict with launcher hotkeys | Record result | Record result |

Choose the mapping strategy that best supports the USB product's expected use, then document exceptions and hotkeys.

## Phase 5 - Joystick and game tests

- Verify joystick port 2 default with a legal joystick test program or game.
- Verify joystick port 1 switching if needed.
- Verify fire and secondary buttons.
- Verify keyboard plus joystick simultaneous input.
- Verify emulator menu, disk swap, and exit hotkeys do not conflict with gameplay.

## Pass/fail criteria

A keyboard mapping is release-candidate quality only when:

- All common BASIC typing characters are reachable.
- `RUN/STOP`, RESTORE handling, Commodore key, SHIFT LOCK strategy, and function keys are documented.
- Joystick port behavior is documented and tested.
- Launcher/emulator hotkey conflicts are resolved or listed as known limitations.
- Exact THEA1200 input events are recorded from reliable evidence, not inferred.

## Current status

Not run. The repository has no THEA1200 hardware evidence, emulator build, VICE keymap, or proven USB launch method yet.


## New reference evidence — 30 December 2026

The supplied HDF package includes working-intent entries named `Start VICE (C64)` and `Start VICE (C64 Accurate)`, corresponding to mode descriptors `vice-x64` and `vice-x64sc`. These are valuable candidate paths for the BASIC keyboard test. The shared runtime required by the HDFs is not yet present in the uploaded tree, so do not treat the launch path as hardware-verified.

The SDL GameControllerDB file is for gamepads, not keyboard events. The keyboard test plan remains unchanged: capture the actual THEA1200 physical key events before filling any mapping values. First test should boot C64 BASIC and cover letters, numbers, punctuation, Shift, Return, Delete/Insert, cursor keys, F1–F8, Commodore, RUN/STOP, RESTORE and joystick behavior.


## Pandory runtime and launch prerequisites — 30 December 2026

The supplied HDF launchers expose two C64 entry points: `vice-x64` and `vice-x64sc`. The shared runtime dispatches those modes to `Pandory/.Apps/Vice/Vice.app` with arguments `x64` and `x64sc` respectively. This gives us known first test targets once the VICE AppDir is available.

The runtime includes SDL2/SDL3 and ALSA components, but does not contain the VICE AppDir or the physical THEA1200 keyboard map. Before the BASIC keyboard test, inspect `Vice.app` for its AppRun, binary architecture, libraries and keyboard configuration. Then perform the existing test plan on actual hardware. No input mapping should be marked verified based solely on SDL library presence.

## VICE.app-specific test additions — 30 December 2026

Because `AppRun` defaults the VICE menu key to F10 when F12 is absent, the keyboard test must verify that F10 opens the VICE menu and does not conflict with C64 function-key use. Test both `x64` and `x64sc`, confirm their separate `$mode.vicerc` files are created, and check whether any manually selected VICE keymap option persists across relaunch.
## VICE 3.10 UK layout and first-run data test — 30 December 2026

### Before launching

On the test USB, the VICE app and its data archive must be siblings:

    Pandory/.Apps/Vice/
        Vice.app
        vice-3.10.tar.gz

The launcher/runtime files remain in their original Pandory USB locations. The repository's reference path for the archive is not the runtime path.

### First-run data import

1. Launch the existing Start VICE (C64).hdf entry from the Pandory menu.
2. Confirm the first-run setup locates vice-3.10.tar.gz and validates the required data manifest.
3. Confirm the 474 required data entries validate and are imported into the USB-resident VICE data directory.
4. Exit normally, safely eject the USB, reconnect it to a PC and confirm the imported data and config files persist.
5. Record the exact on-screen message and any log/error output if validation or import fails. Do not delete the source archive until a successful import and repeat launch are confirmed.

The VICE app's setup validator has not yet been run; these are acceptance steps, not a claim that import has succeeded.

### Keyboard layout tests

VICE 3.10 supports British host mapping via -keyboardmapping 1, symbolic mode via -keymap 0, and positional mode via -keymap 1. The app's inspected initial config did not explicitly set British mapping.

Test in this order:
1. British symbolic: British host mapping and keymap index 0.
2. British positional: British host mapping and keymap index 1.
3. Compare the same BASIC typing and special-key script in both modes.
4. Test a game or keyboard-driven demo to compare modifier and positional behavior.

Record the actual VICE config resource/command line used for each run. Do not modify the shipped AppRun until it has been established how the wrapper forwards emulator options and how config changes persist on USB.

### Minimum BASIC input script

At the READY prompt, type and run a sequence that exercises letters, digits, punctuation and command entry, for example:

    PRINT "RETROBRO C64"
    PRINT 12345
    LOAD"*",8,1

Check the screen output and test RETURN, DEL/INST, cursor keys, left/right SHIFT, CTRL, Commodore, RUN/STOP, RESTORE and F1–F8 separately. Use a known-good test disk/game for LOAD behavior; the command above is a keyboard-entry test and does not assert that a disk image is attached.

### Acceptance evidence

Capture:
- Firmware version and USB filesystem/partition details.
- Successful VICE first-run data import and resulting USB data path.
- VICE mode used (x64 or x64sc), VICE config file and keyboard mapping settings.
- Photo/video of the BASIC screen and typed output.
- Pass/fail for each special key, sound, joystick, save persistence and return to the original menu.

No physical THEA1200 launch or input test has been completed yet.
## Live test update — VICE launch and basic keyboard input — 30 December 2026

**User-reported result: PASS**
- VICE opened successfully.
- Keyboard input worked in the tested setup.

The user has not yet itemised the keys tested or reported the active VICE mapping mode, UK host-layout setting, exact emulator mode, or a complete C64 BASIC test script. This is a positive initial smoke test, not completion of the keyboard test plan.

### Remaining keyboard acceptance checks

- Confirm which keyboard mode was active: symbolic or positional.
- Confirm whether British host mapping was selected.
- Verify letters, numbers, shifted symbols and punctuation with a repeatable BASIC script.
- Test Return, Delete/Insert, cursor keys, left/right Shift, CTRL, Commodore, RUN/STOP, RESTORE and F1–F8.
- Record any missing, duplicated or incorrectly shifted keys.

Keep separate pass/fail records for sound, joystick, saving/persistence and return to the original THEA1200 menu. Do not mark those as passed based only on VICE opening and keyboard input.
## Live return-to-menu test result — 30 December 2026

**User-reported result: PASS**
- The user exited VICE and it returned to the normal THEA1200 menu.

Combined with the earlier user-reported launch and keyboard pass, the initial end-to-end launch/input/exit path is now working.

Still to test separately:
- Full keyboard coverage, including punctuation, modifiers, cursor keys, function keys and C64-specific keys.
- Audio.
- Joystick.
- Save/config persistence after exiting and relaunching.
- Repeated launch/exit cycles and power-cycle persistence.

This records the observed result; it does not claim those remaining checks have passed.
## Live SID audio test result — 30 December 2026

**User-reported result: PASS for audio output.**
- The user heard the expected electronic SID tone during the C64 BASIC sound test.
- The user also reports that a BASIC syntax error occurred during the test sequence.

Record audio as passed: VICE is producing audible C64 SID output in the tested setup. Keep the syntax error as a separate test-script/input issue; its exact line and cause are unknown because the user has not identified the displayed error line or when it appeared. Do not infer that the audio subsystem failed.

Follow-up: identify the BASIC line that raised the syntax error before reusing the same test program. Sound output itself does not need to be retested unless later checks reveal intermittent or incorrect audio.
## Live RUN/STOP and joystick-poll test update — 30 December 2026

**User-reported results:**
- The joystick polling BASIC program runs on VICE.
- Pressing Escape on the THEA1200 keyboard works as the C64 RUN/STOP action.

The Escape-to-RUN/STOP mapping is a positive special-key result. The user has not explicitly confirmed whether joystick values changed for each direction and fire input, so individual joystick directions/buttons remain pending rather than being marked passed. Record actual displayed values and test each direction/fire independently before closing the joystick test.
## Joystick input test passed — 30 December 2026

**User-reported result: PASS**
- The C64 joystick polling BASIC program runs.
- The joystick input values change when the user operates the controller.

Record joystick input as working in the tested setup. This demonstrates that controller input reaches the emulated C64 joystick port. The user did not provide a per-direction value log, so retain the test notes/video if a formal directional evidence record is needed. Joystick gameplay compatibility and button mapping across different games may still need broader testing.
## UK keyboard setting persistence test passed — 30 December 2026

**User-reported result: PASS across VICE relaunch.**
- The British (UK) keyboard mapping was selected in VICE Settings management.
- The user selected Save current settings.
- VICE was exited and launched again.
- On reopening Settings management, the keyboard mapping still showed British (UK).

This confirms that the UK keyboard-layout setting persisted across a normal VICE exit and relaunch in the tested setup. Active keymap remained Symbolic during this check.

A full THEA1200 power-off/power-on persistence test has not yet been performed. Also, correct UK punctuation and shifted-symbol behavior still require a deliberate typing test; the menu selection alone does not prove every key is mapped correctly.
## UK keyboard accuracy test passed — 30 December 2026

**User-reported result: PASS.**
- The user ran the BASIC punctuation check after selecting and saving British (UK) keyboard mapping.
- The user reports that the displayed characters were all correct.
- The test included @, colon, semicolon, asterisk, plus, equals, hyphen, slash, question mark and the pound sign (£).

This provides a positive initial check of the UK symbolic keyboard mapping for the tested punctuation. It is not a complete key-by-key keyboard acceptance test; shifted digits, quotation marks, brackets, all modifiers, cursor keys, F1–F8 and C64-specific keys should still be checked as needed.

The British keyboard setting has also already been confirmed to persist across a normal VICE exit/relaunch. Full THEA1200 power-cycle persistence is still pending.
## Full THEA1200 power-cycle persistence passed — 30 December 2026

**User-reported result: PASS.**
- British (UK) keyboard mapping had been saved in VICE.
- The user exited VICE, powered the THEA1200 off, left the USB inserted, and powered the console back on.
- After launching VICE again, the saved UK keyboard setting was still present.

This confirms the tested VICE keyboard configuration persists across a complete THEA1200 power cycle when the USB remains inserted. This is stronger than the previously recorded normal VICE relaunch persistence test.

The result applies to the tested setup and saved setting. It does not yet establish persistence for every VICE resource or all future app versions.
## Accurate VICE keyboard and audio smoke test — 30 December 2026

**User-reported result: PASS for the guided smoke test.**
- The user launched **Start VICE (C64 Accurate)**.
- The user completed the prompted checks (launch, typing, sound and exit to the THEA1200 menu).
- The user changed the Accurate-mode keyboard mapping to British (UK).

This records a positive basic smoke-test result for the `x64sc` path. The user did not report a separate power-cycle persistence check for the Accurate-mode configuration. Do not treat this as full keyboard acceptance or a performance benchmark.
## Accurate-mode UK configuration persistence passed — 30 December 2026

**User-reported result: PASS across VICE relaunch.**
- British (UK) mapping was saved in the **Start VICE (C64 Accurate)** mode.
- The user exited the Accurate emulator and launched it again.
- The UK mapping remained selected.

This confirms the Accurate mode's saved keyboard setting persists across a normal VICE exit/relaunch. It is a separate configuration from standard `x64`.

The full THEA1200 power-cycle persistence test has only been explicitly confirmed for the standard VICE configuration. Do not mark Accurate-mode power-cycle persistence as passed until it is tested separately.
## Game launch and stale-media validation requirement — 30 December 2026

The user requires a new title selection to detach the previous title's media before loading the new game. This is a product-level requirement, not yet a completed test.

When game-loading tests begin, include:
- D64 Game A followed by D64 Game B: only B remains mounted.
- D64 followed by PRG or tape media: previous disk is not left attached.
- Multi-drive cleanup before a new title.
- Safe preservation of writable disk-image changes on detach.
- A failed new-game load must not silently leave the old game running or mounted.

See `GAME_LOADING_AND_MEDIA_HANDLING.md` for the complete requirement and acceptance plan.
