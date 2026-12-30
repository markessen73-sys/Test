# C64 Keyboard Mapping Research

## Scope

This document defines a practical mapping framework for THEA1200 physical keys to Commodore 64 target keys. It does not invent THEA1200 scancodes, keycodes, or event names. Every input event is marked unverified until captured from THEA1200 hardware or a reliable THEA1200 reference package.

## Verified local evidence

- No existing Retrobro C64 input configuration, emulator keymap, SDL mapping file, THEA1200 keyboard map, scancode dump, or hardware test log was present before this documentation work.
- HDF launch modes for VICE are present in the uploaded reference, but the missing `pandory.sqxz` runtime means no VICE binary, VICE configuration directory, or VICE keymap file is inspectable yet.
- No THEA1200 physical keyboard event capture, scancode dump, or VICE key assignment file is present in the inspected upload.

## Mapping strategy

The mapping must be built in this order:

1. Capture THEA1200 physical key events without assuming PC scancodes.
2. Record key label, physical position, press/release behavior, modifiers, and repeat behavior.
3. Decide whether the selected emulator should use **symbolic mapping** or **positional mapping**.
4. Map all C64 matrix keys plus non-matrix actions such as RESTORE.
5. Validate with BASIC typing, C64 matrix-sensitive software, joystick games, and launcher hotkeys.

## VICE keyboard configuration notes

VICE commonly distinguishes between:

- **Symbolic mapping**: host key symbols map to intended C64 characters/functions. This is usually better for text entry when host labels resemble the desired characters.
- **Positional mapping**: host physical key positions map to C64 physical key positions. This can be better for software that expects C64 keyboard layout behavior or games using positional keys.

Exact VICE keymap syntax, key names, command-line flags, and config paths must be verified against the chosen VICE build. Standalone VICE may expose direct keymap configuration; VICE libretro may route keyboard behavior through RetroArch/core options, remaps, or frontend hotkeys.

## C64 matrix and special-key considerations

The C64 keyboard is matrix-scanned through CIA ports. A commonly documented C64 matrix layout includes rows with keys such as:

| Matrix area | Keys to verify |
|---|---|
| Row with cursor/function keys | `DEL/INST`, `RETURN`, cursor left/right, `F7`, `F1`, `F3`, `F5`, cursor up/down |
| Letter/number rows | `1`-`0`, `QWERTY` letters, punctuation, shifts, `CTRL`, Commodore key, space, `RUN/STOP` |
| Symbol rows | `+`, `-`, `*`, `/`, `=`, `@`, `:`, `;`, comma, period, pound, arrows, `CLR/HOME` |

Important exceptions:

- **RESTORE** is not a normal matrix key; on real C64 hardware it is tied to a separate NMI path. Emulator support may expose it as a special action rather than a normal keymap entry.
- **SHIFT LOCK** is mechanically a locked Shift on real C64 keyboards. Emulators may model it as a toggle, as left shift held, or not at all.
- **Commodore key** has no common PC equivalent and must be assigned deliberately.
- **Function keys** on C64 are paired: unshifted `F1`, `F3`, `F5`, `F7`; shifted access typically produces `F2`, `F4`, `F6`, `F8` behavior depending on emulator handling.

## Practical THEA1200 physical key mapping table

`Input event` entries are placeholders until real THEA1200 events are captured. `C64 target key` entries are the intended C64 result for a first-pass symbolic map; positional mapping may intentionally differ after physical-layout testing.

| THEA1200 physical key | Input event | C64 target key | Notes |
|---|---|---|---|
| A | Unverified: capture physical `A` key event | A | Letter key; verify shifted `A` behavior. |
| B | Unverified: capture physical `B` key event | B | Letter key. |
| C | Unverified: capture physical `C` key event | C | Letter key. |
| D | Unverified: capture physical `D` key event | D | Letter key. |
| E | Unverified: capture physical `E` key event | E | Letter key. |
| F | Unverified: capture physical `F` key event | F | Letter key. |
| G | Unverified: capture physical `G` key event | G | Letter key. |
| H | Unverified: capture physical `H` key event | H | Letter key. |
| I | Unverified: capture physical `I` key event | I | Letter key. |
| J | Unverified: capture physical `J` key event | J | Letter key. |
| K | Unverified: capture physical `K` key event | K | Letter key. |
| L | Unverified: capture physical `L` key event | L | Letter key. |
| M | Unverified: capture physical `M` key event | M | Letter key. |
| N | Unverified: capture physical `N` key event | N | Letter key. |
| O | Unverified: capture physical `O` key event | O | Letter key. |
| P | Unverified: capture physical `P` key event | P | Letter key. |
| Q | Unverified: capture physical `Q` key event | Q | Letter key. |
| R | Unverified: capture physical `R` key event | R | Letter key. |
| S | Unverified: capture physical `S` key event | S | Letter key. |
| T | Unverified: capture physical `T` key event | T | Letter key. |
| U | Unverified: capture physical `U` key event | U | Letter key. |
| V | Unverified: capture physical `V` key event | V | Letter key. |
| W | Unverified: capture physical `W` key event | W | Letter key. |
| X | Unverified: capture physical `X` key event | X | Letter key. |
| Y | Unverified: capture physical `Y` key event | Y | Letter key. |
| Z | Unverified: capture physical `Z` key event | Z | Letter key. |
| 0 | Unverified: capture physical `0` key event | 0 | Verify shifted punctuation behavior. |
| 1 | Unverified: capture physical `1` key event | 1 | Verify shifted punctuation behavior. |
| 2 | Unverified: capture physical `2` key event | 2 | Verify shifted punctuation behavior. |
| 3 | Unverified: capture physical `3` key event | 3 | Verify shifted punctuation behavior. |
| 4 | Unverified: capture physical `4` key event | 4 | Verify shifted punctuation behavior. |
| 5 | Unverified: capture physical `5` key event | 5 | Verify shifted punctuation behavior. |
| 6 | Unverified: capture physical `6` key event | 6 | Verify shifted punctuation behavior. |
| 7 | Unverified: capture physical `7` key event | 7 | Verify shifted punctuation behavior. |
| 8 | Unverified: capture physical `8` key event | 8 | Verify shifted punctuation behavior. |
| 9 | Unverified: capture physical `9` key event | 9 | Verify shifted punctuation behavior. |
| Space | Unverified: capture physical `Space` key event | Space | Required for BASIC and gameplay. |
| Return / Enter | Unverified: capture physical `Return` key event | RETURN | Required for BASIC command entry. |
| Backspace / Delete | Unverified: capture physical delete/backspace event | DEL/INST | C64 delete/insert semantics differ from PC backspace. |
| Tab, if present | Unverified: capture physical `Tab` key event | Candidate: CTRL or no direct C64 key | Do not assign until product hotkey strategy is decided. |
| Escape, if present | Unverified: capture physical `Escape` key event | Candidate: RUN/STOP or emulator menu | Must not conflict with launcher exit. |
| Left Shift | Unverified: capture left shift press/release | Left SHIFT | Needed for symbols and shifted function behavior. |
| Right Shift | Unverified: capture right shift press/release | Right SHIFT | C64 has left/right shift positions; positional mapping may distinguish them. |
| Shift Lock / Caps Lock, if present | Unverified: capture lock/toggle behavior | SHIFT LOCK or Shift toggle | Verify whether hardware sends press/release, toggle state, or LED state. |
| Control / CTRL | Unverified: capture physical CTRL event | CTRL | C64 has CTRL key; verify combinations. |
| Alt / Meta, if present | Unverified: capture physical modifier event | Commodore key candidate | Candidate only; Commodore key must be easy to discover. |
| Commodore-logo key, if present | Unverified: capture physical logo key event | Commodore key | Preferred if THEA1200 has a dedicated logo/Amiga-style key, but unverified. |
| `-` / hyphen | Unverified: capture physical hyphen event | `-` | Verify shifted symbol behavior. |
| `=` / equals | Unverified: capture physical equals event | `=` | Verify C64 equals position. |
| `+` / plus | Unverified: capture physical plus event | `+` | May be shifted on THEA1200; verify. |
| `*` / asterisk | Unverified: capture physical asterisk event | `*` | Common in `LOAD"*",8,1`; must be accessible. |
| `/` / slash | Unverified: capture physical slash event | `/` | Verify shifted `?` behavior if needed. |
| `,` / comma | Unverified: capture physical comma event | `,` | Needed in BASIC load commands. |
| `.` / period | Unverified: capture physical period event | `.` | Needed for filenames and BASIC. |
| `:` / colon | Unverified: capture physical colon event | `:` | C64 has a dedicated colon key; PC positions differ. |
| `;` / semicolon | Unverified: capture physical semicolon event | `;` | PC/C64 symbolic positions may differ. |
| `@` | Unverified: capture physical at-sign event or combo | `@` | C64 `@` position differs from many modern layouts. |
| `£` / pound, if present | Unverified: capture physical pound event or combo | Pound sign | C64 pound key must be verified; may need virtual key. |
| Up arrow symbol, if present | Unverified: capture physical up-arrow symbol event | C64 up-arrow key | Distinct from cursor up; may not exist on THEA1200. |
| Left arrow symbol, if present | Unverified: capture physical left-arrow symbol event | C64 left-arrow key | Distinct from cursor left; may not exist on THEA1200. |
| Home / CLR HOME | Unverified: capture physical home event | CLR/HOME | Verify shifted clear-screen behavior. |
| Insert, if present | Unverified: capture physical insert event | Shift + DEL/INST or INS action | C64 insert is often shifted delete/insert. |
| Cursor Up | Unverified: capture physical cursor-up event | Cursor up | C64 cursor up may be shifted cursor up/down depending emulator mapping. |
| Cursor Down | Unverified: capture physical cursor-down event | Cursor down | C64 physical layout uses up/down pair; verify emulator target. |
| Cursor Left | Unverified: capture physical cursor-left event | Cursor left | C64 physical layout uses left/right pair; verify emulator target. |
| Cursor Right | Unverified: capture physical cursor-right event | Cursor right | C64 physical layout uses left/right pair; verify emulator target. |
| F1 | Unverified: capture physical F1 event | F1 | C64 unshifted function key. |
| F2 | Unverified: capture physical F2 event | Shift + F1 or F2 action | C64 F2 is typically shifted F1 behavior; verify emulator support. |
| F3 | Unverified: capture physical F3 event | F3 | C64 unshifted function key. |
| F4 | Unverified: capture physical F4 event | Shift + F3 or F4 action | C64 F4 is typically shifted F3 behavior. |
| F5 | Unverified: capture physical F5 event | F5 | C64 unshifted function key. |
| F6 | Unverified: capture physical F6 event | Shift + F5 or F6 action | C64 F6 is typically shifted F5 behavior. |
| F7 | Unverified: capture physical F7 event | F7 | C64 unshifted function key. |
| F8 | Unverified: capture physical F8 event | Shift + F7 or F8 action | C64 F8 is typically shifted F7 behavior. |
| RUN/STOP key, if present | Unverified: capture dedicated RUN/STOP event | RUN/STOP | Preferred mapping if hardware has a matching key. |
| Stop / Break / Esc fallback | Unverified: capture candidate physical event | RUN/STOP candidate | Fallback only; avoid conflict with launcher/emulator menu. |
| RESTORE key, if present | Unverified: capture dedicated RESTORE event | RESTORE/NMI action | RESTORE may require emulator action, not normal keymap. |
| Reset / Menu fallback | Unverified: capture candidate physical event | RESTORE candidate | Dangerous if it conflicts with system reset; validate carefully. |
| Joystick D-pad up | Unverified: capture controller event | Joystick up | Target port 2 by default only after game tests validate. |
| Joystick D-pad down | Unverified: capture controller event | Joystick down | Verify dead zones/repeat. |
| Joystick D-pad left | Unverified: capture controller event | Joystick left | Verify port assignment. |
| Joystick D-pad right | Unverified: capture controller event | Joystick right | Verify port assignment. |
| Primary fire button | Unverified: capture controller event | Joystick fire | Must not collide with menu select behavior inside emulator. |
| Secondary/menu button | Unverified: capture controller event | Emulator menu or port swap candidate | Must be product-defined after launcher behavior is known. |

## Practical mapping decisions still open

- Whether the first release should default to symbolic mapping for user-friendly typing or positional mapping for C64 layout fidelity.
- Whether RESTORE is exposed as a dedicated hotkey, menu item, or unmapped advanced action.
- Whether SHIFT LOCK should be a true toggle, a held-shift emulation, or omitted.
- Which THEA1200 key should represent Commodore if no dedicated physical key exists.
- Whether shifted function keys should be generated by Shift + F1/F3/F5/F7 or by physical F2/F4/F6/F8.
- Whether the launcher or emulator reserves Escape/Menu/Function keys.

## Current conclusion

Keyboard mapping is a primary feasibility risk. A real mapping cannot be finalized until THEA1200 physical input events and the selected VICE keyboard configuration mechanism are verified.


## Pandory1200 controller/input evidence update — 30 December 2026

The uploaded `gamecontrollerdb.txt` is an SDL GameControllerDB 2.0.16 database with 2,307 non-empty lines. It supplies game-controller mappings, including some Retro Games branded THEC64 controller entries. It does not contain a THEA1200 physical keyboard map, THEA1200 keyboard scancodes, or VICE symbolic/positional key assignments.

The supplied Amiberry CFG files contain joystick/mouse mapping fields, but all 37 files are byte-identical and they are UAE/Amiberry settings, not VICE keyboard configuration. Do not treat them as evidence of C64 key mapping. Actual THEA1200 keyboard events and C64 special-key behavior still require capture on hardware.


## Pandory runtime input evidence — 30 December 2026

The supplied Linux runtime contains SDL2/SDL3 libraries. Its shared-SDL metadata identifies a custom SDL2 build with the source label `sdl2-evdev-cache1200`. This is a useful lead that the runtime has a target-specific SDL input layer, but the runtime image does not contain an explicit table of THEA1200 physical keyboard scancodes or VICE C64 key assignments.

The `gamecontrollerdb.txt` file remains an SDL game-controller database, not a keyboard map. The Amiberry CFG files are UAE machine/controller settings and do not provide VICE keyboard mappings. Actual physical keys, modifiers, special keys, press/release events and repeat behavior must still be captured on THEA1200 hardware and checked against the VICE AppDir configuration.

## VICE.app keyboard-related evidence — 30 December 2026

Read-only `Vice.app` inspection found no bundled VICE keymap files. `AppRun` creates per-mode config files at `$XDG_CONFIG_HOME/$mode.vicerc` and initializes them only with `ConfigVersion=3.10`. It changes the VICE menu key from missing F12 to F10 (`-menukey 1073741891`) unless a user/custom setting already exists. This is useful product evidence, but it is not a THEA1200 physical keyboard map. Physical key events and C64 special keys still require hardware capture through SDL/VICE.
## VICE 3.10 UK SDL keymap evidence — 30 December 2026

The supplied vice-3.10.tar.gz contains two C64-specific UK SDL keymaps:
- vice-3.10/data/C64/sdl_sym_uk.vkm
- vice-3.10/data/C64/sdl_pos_uk.vkm

VICE 3.10 documentation distinguishes the modes as follows:

- **Symbolic mapping** aims to produce the character printed on the host key. It is generally easier for typing when the user is accustomed to the host keyboard layout. VICE documents limitations involving virtual shift/de-shift behavior and keys that may not be accessible.
- **Positional mapping** maps keys to their physical positions on the emulated keyboard where possible. VICE recommends it for games and programs that depend on key positions and modifier combinations. It is less intuitive for users unfamiliar with the original C64 layout.

The VICE source and manual document these options:
- -keymap 0: symbolic map.
- -keymap 1: positional map.
- -keymap 2: user symbolic map.
- -keymap 3: user positional map.
- -keyboardmapping 1: British host keyboard layout.
- -symkeymap <file> / -poskeymap <file>: select user-defined map files.

VICE constructs the SDL C64 map filename from the selected keymap mode and host layout. For British layout, this resolves to sdl_sym_uk.vkm or sdl_pos_uk.vkm. This is preferable to writing a new map until both built-in candidates have been tested.

The inspected THEA1200 VICE AppRun did not explicitly select British layout, and the initial per-mode config files did not contain keyboard settings. The default must therefore not be assumed to be UK. Test with British host mapping selected (-keyboardmapping 1 or the equivalent saved VICE resource) and compare symbolic against positional mode.

### Recommended first-pass test order

1. Test UK symbolic mapping first for BASIC typing and punctuation.
2. Test UK positional mapping for games and for correct Shift/Control/Commodore behavior.
3. Compare Return, Delete/Insert, cursor keys, pound sign, @, *, quotation marks, colon, semicolon, shifted digits, F1–F8, Commodore, RUN/STOP and RESTORE.
4. Record which host physical keys generate each event on THEA1200. The keymap files describe VICE's expected SDL keysyms; they do not prove the THEA1200 sends those events.

Do not treat the presence of UK maps in the archive as proof they are selected or that the THEA1200 physical keyboard matches them. Hardware testing remains mandatory.
## Initial live keyboard test result — 30 December 2026

The user reports that VICE opened and the keyboard worked in a live test. This confirms that basic keyboard input reaches the running VICE application in the tested setup.

The exact mapping mode and British host-layout setting were not reported. The test does not yet establish full key coverage, correct shifted symbols, or correct C64-specific behavior. In particular, Return, Delete/Insert, cursor keys, left/right Shift, CTRL, Commodore, RUN/STOP, RESTORE, pound sign, @, punctuation and F1–F8 still need individual checks.

Keep UK symbolic and positional comparison as the next structured input test. The successful basic input report is not sufficient evidence to choose a final default mapping.
## Live Escape-to-RUN/STOP mapping result — 30 December 2026

The user reports that pressing Escape on the THEA1200 keyboard worked as C64 RUN/STOP during the live VICE test. This is a confirmed working mapping in the tested setup.

Do not assume Escape is also the VICE quit/menu shortcut in this profile; the observed behavior in this test is C64 RUN/STOP. Keep the emulator menu/exit shortcut separate and retain F10 as the previously inspected VICE menu-key fallback unless hardware testing shows otherwise.
## Live British punctuation check passed — 30 December 2026

The user reports that the British (UK) keyboard punctuation test displayed the expected characters. The tested set included @, colon, semicolon, asterisk, plus, equals, hyphen, slash, question mark and pound sign (£).

Record this as a positive first-pass result for the saved British symbolic mapping. This is not evidence that every key, shifted symbol, modifier or C64-specific key has been verified. Full keyboard coverage remains a separate test.
