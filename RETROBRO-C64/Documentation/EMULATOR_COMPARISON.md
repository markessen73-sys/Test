# C64 Emulator Comparison for Retrobro C64

## Scope

This document compares plausible C64 emulator options for a THEA1200 USB package. No emulator binaries were present locally, so this is a planning comparison rather than a verified compatibility result.

## Verified local evidence

- No C64 emulator binary, source tree, package archive, configuration file, or license file was present in the checkout before this documentation was created.
- No local launcher or device reference material identifies a supported emulator.

## Assumptions to validate

- The target can run Linux/ARM userland binaries from USB or a launcher environment.
- SDL or a similar video/audio/input backend is available or can be bundled.
- Emulator licensing must allow the intended distribution model.
- ROM licensing is separate from emulator licensing and must be handled independently.

## Candidate emulators

| Emulator | Strengths | Risks / validation needs | Fit for first prototype |
|---|---|---|---|
| VICE / x64sc | Mature C64 emulation, broad format support, common configuration patterns | May be heavy for mini-console hardware; target-compatible build and dependencies required | Strong candidate if a compatible build exists. |
| VICE / x64 fast variants | Better performance than cycle-exact modes | Accuracy may vary; options depend on build | Good fallback for performance-constrained hardware. |
| Frodo | Historically lighter C64 emulator | Less accurate and less maintained than VICE; integration docs may be sparse | Possible fallback only if VICE is too slow. |
| libretro core | Unified controller/config ecosystem | Requires RetroArch/libretro runtime; launcher integration may be more complex | Useful if Pandory already includes RetroArch. |
| THEC64 bundled emulator | Likely optimized for related hardware if legally and technically accessible | May be closed, device-specific, or not redistributable | Only viable if reference package permits reuse. |

## Evaluation criteria

1. Runs on target CPU/ABI without modifying system files.
2. Video output works with acceptable scaling and latency.
3. Audio is stable and synchronized.
4. Keyboard mapping supports C64-specific keys.
5. Joystick port handling is configurable.
6. Disk, tape, cartridge, and save-state formats meet project needs.
7. Configuration and saves can be redirected to USB.
8. Exits cleanly to launcher.
9. License allows distribution in the intended package.
10. Dependencies can be bundled or are present on target.

## Recommended initial choice

VICE is the best first research target because it is widely used, configurable, and supports the widest C64 media surface. However, this is not a final selection. A target-compatible VICE build must be verified against THEA1200/Pandory runtime constraints before committing to it.

## Minimal emulator smoke test

After legal binaries/reference material are available:

1. Launch emulator with no media and confirm BASIC screen.
2. Redirect configuration to a USB writable path.
3. Load a simple legal `.prg` or `.d64` test image.
4. Validate joystick input.
5. Validate keyboard input.
6. Exit cleanly to launcher.
7. Reopen and confirm persisted settings/saves.

## Current conclusion

VICE should be evaluated first, with Frodo or libretro-based options as fallbacks depending on Pandory support and hardware performance. No emulator can be selected definitively from the current checkout alone.
