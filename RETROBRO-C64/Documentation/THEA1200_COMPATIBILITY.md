# THEA1200 Compatibility Research

## Scope

This document records what is and is not known about THEA1200 compatibility for Retrobro C64. It intentionally avoids equating THEA1200 with THEA500 Mini, THEC64, or any other device until reliable evidence is supplied.

## Verified local evidence

- No THEA1200 reference files, manuals, firmware extracts, logs, screenshots, hardware photos, launcher files, keyboard maps, or compatibility notes were present before this documentation work.
- No local files matched `THEA`, `A1200`, or `RETROBRO` before this documentation was created.
- The repository's existing `/agent/repos/Test/README.md` describes a browser game project, not target hardware integration.
- The PR branch path `RETROBRO-C64/Reference/` contains only `.gitkeep`, but `origin/main` contains a partial uploaded reference at `Retrobro-C64/Reference/Pandory1200/`.

## Unknowns that must not be assumed

| Area | Status | Why it matters |
|---|---:|---|
| Hardware identity | Unknown | Determines whether any other platform evidence is relevant. |
| CPU architecture / ABI | Unknown | Determines whether standalone VICE or libretro binaries can run. |
| OS and userspace | Unknown | Determines libc, dynamic linker, permissions, and executable format. |
| Launcher model | HDF launch stubs are file-evidenced; hardware UI behavior still needs confirmation | Determines whether USB entries can start native code. |
| USB filesystem support | README says MBR/exFAT; hardware confirmation still required | Determines packaging and write/persistence design. |
| Physical keyboard event model | Unknown | Determines symbolic/positional keyboard mapping strategy. |
| Scancodes/keycodes | Unknown | Must be captured; they are not invented in these docs. |
| Controller/joystick stack | Unknown | Determines joystick port mapping and hotkeys. |
| Graphics/audio APIs | Unknown | Determines whether SDL, DRM/KMS, framebuffer, ALSA, PulseAudio, or another backend is viable. |
| Pandory support | Uploaded README identifies Pandory1200 for THEA1200 firmware 1.0.0-1.0.5 | Still needs hardware/runtime confirmation. |

## Compatibility principles

1. Treat THEA1200 as an independent target.
2. Consider THEA500 Mini, THEC64, Pandory, or RetroArch evidence only as background until matched to THEA1200 by reliable source material.
3. Require a proven USB launch method before designing a final installer.
4. Require captured input events before finalizing keyboard maps.
5. Require hardware testing before claiming compatibility.

## Minimum compatibility test matrix

1. THEA1200 recognizes USB media prepared according to verified requirements.
2. A proven launch method starts a known benign test payload or launcher entry from USB.
3. Emulator starts from USB using the proven method.
4. Emulator exits cleanly back to the launcher or documented recovery path.
5. Physical letter, number, punctuation, cursor, function, modifier, and C64-special mappings work.
6. Joystick/gamepad controls work and can select C64 joystick port 1 or 2.
7. Disk image loading works using legal test media.
8. Tape/cart support is tested only if it is in product scope.
9. Save/config paths persist across emulator restart and device reboot.
10. Power-cycle behavior does not corrupt USB data.
11. Audio remains synchronized and video scaling/aspect ratio are acceptable.

## Hardware risks

- THEA1200 may not expose a native executable launch path from USB.
- THEA1200 may use an input stack that does not match standard PC keyboard assumptions.
- Physical key legends/positions may not map cleanly to C64 symbolic keys.
- Runtime libraries may not support a downloaded or built emulator binary.
- Launcher or firmware restrictions may require a device-specific integration rather than generic USB folders.

## Current conclusion

Compatibility is partially evidenced by the uploaded Pandory1200 launch files and README, but not proven as a Retrobro C64 product. The missing `pandory.sqxz` runtime and lack of hardware tests mean binaries, keyboard/controller input, graphics/audio, persistence and clean return behavior remain unverified.


## Pandory1200 reference package intake — 30 December 2026

The uploaded reference directory contains THEA1200-specific launcher entries. Its included README identifies Pandory1200 for THEA1200 and states testing on firmware 1.0.0–1.0.5, with an MBR/exFAT USB stick and a requirement to copy the Pandory tree at the USB root. Treat these as supplied package notes pending hardware confirmation, not as independently certified compatibility claims.

The HDF launchers search Linux USB mount paths `/tmp/mnt/usb1`, `/tmp/mnt/usb0`, `/tmp/mnt/usb2`, and `/run/media/usb`. The matching Amiberry CFG file maps the fixed USB volume to `/tmp/mnt/usb0` and removable USB to `/tmp/mnt/usb1`.

The HDF launch modes include `vice-x64`, `vice-x64sc`, `retroarch`, `desktop`, and `terminal`; all expect `Pandory/.fs/pandory.sqxz`. The actual runtime image is absent from the repository upload, so CPU/userspace details, runtime libraries, graphics/audio APIs and actual executable payloads remain unknown.

This is now target-specific evidence, not an assumption imported from THEA500 Mini/Pandory500. The uploaded reference files are under `Retrobro-C64/Reference/Pandory1200/` (mixed case), not the previously planned `RETROBRO-C64/Reference/` spelling; no reference files have been moved or altered.


## Pandory Linux runtime inspection — 30 December 2026

A separately supplied `pandory.sqxz` image has been inspected read-only. It is a SquashFS 4.0/XZ Linux runtime whose SHA-256 matches the expected Pandory1200 1.0 image hash in the upstream preparation script. The runtime contains 32-bit ARM EABI binaries and libraries, Pandory's HDF-session supervisor, SDL2/SDL3 and ALSA components.

The HDF session contains USB filesystem handling for `vfat`, `exfat`, `texfat` and `fuseblk`; it binds USB into the chroot as `/mnt` and `/run/media/usb`. C64 launch modes dispatch to `Pandory/.Apps/Vice/Vice.app`, passing `x64` or `x64sc`. The AppDir itself is absent from the current uploaded Reference tree.

SDL metadata identifies SDL2 with source label `sdl2-evdev-cache1200`, plus SDL3 backends `malifb` and `x11`. This is evidence of the graphics/input library layer, not proof of physical THEA1200 keyboard event codes or successful VICE keyboard mapping. ALSA components are present, but no hardware audio test has occurred.

The runtime reduces uncertainty about USB launch and target userspace, but the actual VICE package, keyboard event mapping, performance, and physical launch/exit behavior remain unverified.
