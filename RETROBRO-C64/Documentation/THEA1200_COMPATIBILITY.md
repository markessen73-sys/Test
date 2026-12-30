# THEA1200 Compatibility Research

## Scope

This document records current compatibility assumptions and the evidence still needed for Retrobro C64 on THEA1200.

## Verified local evidence

- No THEA1200 reference files, manuals, firmware extracts, logs, screenshots, or existing compatibility notes were present in the checkout before this documentation was created.
- No local files matched `THEA`, `A1200`, or `RETROBRO` before this documentation was created.
- The repository's existing README describes a browser game project, not target hardware integration.

## Assumptions to validate

- THEA1200 is sufficiently close to THEA500 Mini-family hardware/software to use a Pandory-style USB launch method.
- The target OS is Linux-based and can run native emulator binaries from a launcher environment.
- The available CPU architecture is ARM, but exact ABI, libc, GPU/video stack, audio stack, and SDL support are unknown.
- USB storage is the intended non-destructive delivery medium.

## Compatibility dimensions

| Dimension | Current status | Validation method |
|---|---:|---|
| CPU architecture / ABI | Unknown | Inspect target binaries, firmware docs, or run controlled hardware test. |
| OS and libc | Unknown | Inspect reference packages and linked dependencies. |
| Graphics output | Unknown | Verify emulator video backend support on hardware. |
| Audio output | Unknown | Test emulator audio with latency and stability checks. |
| Input devices | Unknown | Test THEA1200 keyboard, gamepad, joystick, and virtual keyboard. |
| USB filesystem support | Unknown | Verify supported partition table, filesystem, labels, and mount paths. |
| Launcher integration | Unknown | Confirm Pandory/THEA entry format. |
| Persistence | Unknown | Verify save locations survive reboot and are writable. |

## Minimum compatibility test matrix

1. Device recognizes USB media.
2. Launcher displays Retrobro C64 entry.
3. Emulator starts from launcher.
4. Emulator exits cleanly back to launcher.
5. Joystick directions and primary fire work.
6. Keyboard input works for `RUN/STOP`, function keys, numbers, letters, space, return, and C64-specific keys.
7. Disk image loads and can be swapped if needed.
8. Tape image loads if tape support is in scope.
9. Save data persists across emulator restart.
10. Power-cycle does not corrupt USB data.
11. Audio remains synchronized during gameplay.
12. Video aspect ratio and scaling are acceptable on HDMI output.

## Hardware risks

- THEA1200 may differ from THEA500 Mini enough that Pandory assumptions fail.
- System libraries may not match emulator builds found online.
- Input devices may be exposed differently than expected, especially keyboard matrix and joystick modes.
- Launcher may enforce path, metadata, or signature rules not known from this checkout.
- USB write behavior may be delayed or cached, risking save corruption if power is removed.

## Current conclusion

Compatibility cannot be confirmed from the current local materials. The most responsible claim is that compatibility is technically plausible but unverified. A hardware-backed smoke test is required before moving from research to release packaging.
