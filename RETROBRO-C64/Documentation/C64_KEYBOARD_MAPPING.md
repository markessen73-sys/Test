# C64 Keyboard Mapping Research

## Scope

This document outlines keyboard and controller mapping requirements for Retrobro C64 on THEA1200. It does not claim a final mapping because no target input reference files or hardware test results are present locally.

## Verified local evidence

- No existing Retrobro C64 input configuration, emulator keymap, SDL mapping file, THEA1200 keyboard map, or test log was present before this documentation was created.
- No C64 emulator package is present in the checkout, so exact keymap file syntax is not locally verified.

## Assumptions to validate

- The C64 emulator will likely expose keyboard configuration through VICE-style, SDL-style, or emulator-specific keymap files.
- THEA1200 has a physical keyboard or keyboard-like input path, but exact scancodes and special key behavior are unknown.
- Gamepad/joystick input will be needed for common C64 software.
- Some C64 keys do not map one-to-one to modern keyboards and may need shortcuts or an on-screen keyboard.

## C64 keys requiring attention

| C64 function/key | Mapping concern |
|---|---|
| RESTORE | Often needs a special emulator action rather than normal key input. |
| RUN/STOP | Must be easy to access for loading and breaking programs. |
| Commodore key | No direct modern equivalent; needed for many shortcuts and symbols. |
| SHIFT LOCK | May need toggle handling. |
| Function keys F1-F8 | C64 uses shifted function pairs; emulator behavior must be verified. |
| Cursor keys | C64 has two physical cursor keys with shift-modified directions. |
| `@`, `*`, `£`, arrow symbols | Symbol positions differ from PC keyboards. |
| Joystick ports 1/2 | Many games expect a specific port, usually port 2, but not universally. |

## Proposed mapping principles

1. Preserve normal typing for BASIC where possible.
2. Make `RUN/STOP`, `RESTORE`, `Commodore`, function keys, and virtual keyboard access discoverable.
3. Default joystick to the port most games expect, with a documented way to swap ports.
4. Avoid mappings that conflict with launcher exit or system hotkeys.
5. Keep a human-readable mapping table in `Development/` once emulator syntax is known.
6. Validate with both BASIC input and real game controls.

## Candidate test cases

| Test | Expected result |
|---|---|
| Type `LOAD"*",8,1` and press Return | All required symbols and Return work. |
| Use cursor movement in BASIC | Directions behave predictably. |
| Trigger RUN/STOP | Emulator sends correct C64 key/action. |
| Trigger RESTORE | Emulator action works or limitation is documented. |
| Launch joystick game on port 2 | Movement and fire work. |
| Swap joystick port | Port 1-only games become playable. |
| Use F1/F3/F5/F7 menu/game actions | C64 function behavior is reachable. |

## Open decisions

- Whether to use symbolic or positional keyboard mapping.
- Whether to expose a virtual keyboard overlay.
- How to map THEA1200 gamepad buttons beyond fire, start, select, and menu.
- How to provide disk-swap and tape controls without colliding with C64 keys.

## Current conclusion

Keyboard mapping is a major feasibility risk because it strongly affects usability and cannot be finalized without emulator syntax and hardware input evidence. The first prototype should prioritize a minimal BASIC typing test plus one joystick game test before expanding the mapping.
