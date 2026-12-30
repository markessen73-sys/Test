# Pandory1200 Runtime Image Analysis

## Source

The user supplied `pandory.zip`, containing one file: `pandory.sqxz` (59,469,824 bytes).

SHA-256: `6e4f7c973d32e5ac03c78a7e425c56056bd685c8ea3a9e7930bf1f2020ed55dc`.

This matches the hard-coded expected SHA-256 in the public Pandory1200 AutoNet preparation code for the original Pandory1200 1.0 image (`miklesz/Pandory1200-AutoNet`, commit `979e1f56901d41453f81d5ab4ef3c763f5c176d0`, `patch.py`).

## Filesystem metadata

- SquashFS 4.0, little-endian, XZ compression.
- Image creation time: 2026-12-23 14:01:06 UTC.
- Block size: 131,072 bytes.
- Inodes: 1,157.
- Filesystem bytes used: 59,465,958.
- Runtime binaries and shared libraries inspected in metadata as ELF32, little-endian, ARM EABI (e_machine 40, EABI flags 0x05000400).

The filesystem was parsed read-only from the uploaded image. No mount operation was performed and no binary or script from the image was executed.

## HDF session and USB handoff

The HDF bootstrap script invokes `/usr/libexec/pandory-hdf-session`. The session script uses the supplied HDF mode and runtime loop device, sets up a private environment and Linux chroot, and handles USB filesystems `vfat`, `exfat`, `texfat` and `fuseblk`. It binds USB storage into the chroot at `/mnt` and `/run/media/usb`.

The session then starts services and invokes `/bin/pandash-inner` as the foreground app dispatcher. Its supervisor waits for the application to exit, records optional diagnostics, syncs, stops child services, unmounts tracked mounts and detaches the runtime loop device. The script comments describe normal exit returning through the existing helper to the Manhattan stock environment. For non-RetroArch applications, a zero application exit status is converted to status 1 to avoid a firmware snapshot-compression path.

## C64/VICE dispatch

`/bin/pandash-inner` contains these explicit routes:

| HDF launch mode | App bundle on USB | Argument |
|---|---|---|
| `vice-x64` | `/mnt/Pandory/.Apps/Vice/Vice.app` | `x64` |
| `vice-x64sc` | `/mnt/Pandory/.Apps/Vice/Vice.app` | `x64sc` |
| `retroarch` | `/mnt/Pandory/.Apps/Retroarch/Retroarch.app` | none |

The app helper `/bin/pandory-app` mounts the selected `.app` as read-only SquashFS, requires an executable `AppRun`, checks optional `app.conf` runtime metadata and then runs AppRun. It waits for exit, handles shared HOME persistence and unmounts the AppDir.

This demonstrates that the HDF launcher/runtime is separate from the emulator itself. The VICE payload is expected at `Pandory/.Apps/Vice/Vice.app`.

## SDL and audio components

The runtime contains SDL2 and SDL3 shared libraries as ELF32 ARM EABI binaries. `/usr/share/pandory/shared-sdl-v1.json` records:
- SDL2: `/usr/lib/libSDL2-2.0.so.0.9.0`; source label `sdl2-evdev-cache1200`.
- SDL3: `/usr/lib/libSDL3.so.0.4.20`; listed backends `malifb` and `x11`.

SDL's standard keyboard/scancode and joystick APIs are present, but this metadata does not provide actual THEA1200 physical key event values or an application-level VICE keymap.

ALSA configuration, an ALSA sequencer module and Pandory audio-sharing/ALSA helpers are present. There has been no physical audio-output test.

## Missing app package

The GitHub `main` reference tree currently contains no `.Apps/`, `Vice.app` or `Retroarch.app`. Therefore the following are not yet confirmed:
- VICE version and build options.
- VICE executable architecture and linked libraries.
- VICE app's SDL dependency and runtime compatibility.
- AppRun command line and machine-model selection.
- VICE keyboard mapping and C64 special-key handling.
- App-level licence and redistribution permissions.

## Next step

Supply `Pandory/.Apps/Vice/Vice.app` from the original USB package. Inspect it read-only before making any Retrobro packaging or compatibility claim. Physical THEA1200 launch, C64 BASIC typing, audio/video and clean exit tests remain required.


## VICE.app upload identified — 30 December 2026

A new binary file `Vice.app` is now present at the repository root on `main`:
- Path: `Vice.app` (repository root; not yet under `Retrobro-C64/Reference/Pandory1200/Pandory/.Apps/Vice/`).
- Size: 25,071,616 bytes.
- Git blob SHA: `d729a0977d97b75a258678cde179ab9f51a5a7a4`.

The GitHub connector returned the file as base64. Its binary header has been decoded read-only:
- Magic: `hsqs` (SquashFS).
- SquashFS version: 4.0.
- Compression ID: 4 (XZ).
- Block size: 131,072 bytes.
- Inode count: 163.
- Superblock `bytes_used`: 25,067,746 bytes, within the 25,071,616-byte uploaded file.
- Metadata table offsets also fall within the reported image size.

This is consistent with the SquashFS AppDir package format expected by the Pandory runtime's `pandory-app` helper. It is not yet a full filesystem inspection. The image has not been mounted or executed.

### What remains unverified

The binary contents are still opaque in the current inspection environment. Consequently, the following cannot yet be confirmed:
- Whether the SquashFS image contains `AppRun` and `app.conf`.
- VICE version/build and whether the image actually holds VICE x64/x64sc.
- ELF architecture and ABI of the VICE executable.
- Shared-library dependencies and SDL linkage.
- VICE keyboard configuration, keymap files and input options.
- Licence/provenance notices and redistribution rights.

The runtime's expected USB path is `Pandory/.Apps/Vice/Vice.app`. To preserve source evidence and folder context, the recommended reference-library location is `Retrobro-C64/Reference/Pandory1200/Pandory/.Apps/Vice/Vice.app`. The GitHub upload is currently at repository root; it has not been moved or modified.

The next inspection step requires the binary to be downloaded into a filesystem-capable environment and the SquashFS contents listed/extracted read-only. Do not execute `AppRun` or any bundled executable.

## VICE.app read-only filesystem inspection — 30 December 2026

A temporary copy of the root-level `Vice.app` blob from `origin/main` was listed with `unsquashfs`; no bundled executable was run. Findings:

- SquashFS AppDir is valid and contains `AppRun` plus `app.conf`.
- `app.conf` declares `name=VICE`, `version=3.10`, `runtime=pandory-gcc10-v1`.
- Bundled VICE-family executables include `x64`, `x64sc`, `x128`, `x64dtv`, `xscpu64`, `xvic`, `xpet`, `xplus4`, `xcbm2`, `xcbm5x0`, and `vsid`.
- `file`/`readelf` metadata for `x64`, `x64sc`, `vice-menu`, and `vice-setup` shows ELF32 little-endian ARM EABI5 hard-float executables, dynamically linked with interpreter `/lib/ld-linux-armhf.so.3`.
- `x64` requires `libz`, `libdl`, `libSDL2`, `libSDL2_image`, `libcurl`, `libstdc++`, `libm`, `libgcc_s`, `libpthread`, and `libc`.
- `AppRun` sets `PANDORY_MENU_MODEL=THEA1200` by default, uses `SDL_VIDEODRIVER=malifb` without `DISPLAY`, uses `SDL_VIDEODRIVER=x11` plus an EGL shim when `DISPLAY` is set, sets `SDL_RENDER_DRIVER=opengles2`, and sets `SDL_AUDIODRIVER=alsa`.
- `AppRun` creates per-app XDG config/data/cache/state directories under `$APPDATADIR`; each mode uses `$XDG_CONFIG_HOME/$mode.vicerc`.
- Initial `vicerc` files contain only `[Version]` and `ConfigVersion=3.10`; no bundled VICE keymap files were found by the file listing search.
- The wrapper defaults the menu key away from missing F12 to F10 (`-menukey 1073741891`) unless a custom value is saved or passed later.
- VICE data files are not bundled directly; `AppRun` expects `vice-3.10.tar.gz` or `vice-3.10.zip` under `$APPDATADIR`, or a legacy RetroArch system path, validates `data-required.sha256`, then imports into `$XDG_DATA_HOME/vice`.
- `desktop-modes.txt` maps `x64` to “Commodore 64 - Fast” and `x64sc` to “Commodore 64 - Accurate”.
- Licence/provenance files include `licenses/VICE-COPYING`, source/provenance scripts, and VICE return-menu patches that relabel “Quit emulator” as “Return to THEA1200 Menu” based on `PANDORY_MENU_MODEL`.

Remaining unknowns after this inspection:

- Physical THEA1200 keyboard event values and whether VICE receives every needed key through SDL.
- Actual C64 BASIC typing, joystick, audio/video performance, and clean return behavior on hardware.
- Whether distribution of the VICE data archive and any ROM/data payload is allowed for the intended Retrobro package.
## VICE 3.10 data archive supplied and verified — 30 December 2026

The user supplied the VICE 3.10 source/data archive. It is also present in the public repository's main reference tree at:

Retrobro-C64/Reference/Pandory1200/Pandory/vice-3.10.tar.gz

The local uploaded archive has:
- Size: 14,366,175 bytes.
- SHA-256: 8e5bac18cbcb9f192380ad3ef881f8790f5b75c41d7b3da65d831985d864d6d1.
- 3,797 regular files in the tar archive.
- 623 regular files under vice-3.10/data/.
- Includes vice-3.10/data/C64/sdl_sym_uk.vkm and vice-3.10/data/C64/sdl_pos_uk.vkm.

The archive root is vice-3.10/, matching the structure expected by the VICE 3.10 package. The inspected AppRun searches for vice-3.10.tar.gz (or .zip) in the VICE AppDir's parent data directory, validates the archive against its bundled data-required.sha256 list (474 required entries), and imports validated files into the USB-resident VICE data directory. The archive has not yet been run through the app's vice-setup validator, so successful 474-file checksum validation is still pending.

**Repository location is not the live USB location.** For a live USB, place both items alongside each other:

    Pandory/.Apps/Vice/
        Vice.app
        vice-3.10.tar.gz

The VICE application itself is currently stored at the repository root as Vice.app; it has not been relocated into the reference folder. Keep the uploaded source/reference copy intact.

### UK keyboard-map findings from VICE 3.10 source

The VICE data archive includes the standard C64 UK SDL maps:
- C64/sdl_sym_uk.vkm — symbolic UK map.
- C64/sdl_pos_uk.vkm — positional UK map.

The VICE 3.10 source documents:
- -keymap 0: symbolic; -keymap 1: positional.
- -keyboardmapping 1: British host keyboard layout.
- -symkeymap <file> and -poskeymap <file>: user-supplied keymap files.

The keymap source constructs the default SDL filenames from the selected mapping and mode, so a British selection resolves to sdl_sym_uk.vkm or sdl_pos_uk.vkm for the C64. The source code gives the British mapping the numeric value 1.

The supplied AppRun/config inspection did not show an explicit British keyboard selection. The initial per-mode .vicerc files contained only the VICE version marker, and AppRun did not explicitly select either UK map. Therefore the app should be tested with British host mapping selected; do not assume the presence of UK files in the archive means VICE has selected them automatically.

No emulator binary or setup script was executed during this inspection. Physical THEA1200 key events and on-device typing remain unverified.
## First live VICE launch and keyboard input reported — 30 December 2026

The user reports that VICE opened successfully and keyboard input worked during a live test.

This is the first positive runtime/input result from the target environment and materially improves feasibility confidence:
- The existing Pandory HDF/runtime path successfully reached and opened the VICE app in this test.
- At least basic keyboard input was accepted by VICE.
- The prior concerns that the packaged VICE app could not launch at all, or that keyboard input was wholly unavailable, are reduced.

The report does not yet specify the exact VICE mode (x64 or x64sc), selected keyboard mapping (symbolic or positional), whether British host mapping was enabled, which individual keys were tested, or whether a full BASIC typing sequence was completed. Do not treat this as validation of all C64 keys or special-key behavior.

The report also does not establish that sound, joystick input, save persistence, repeated launch, or clean return to the original THEA1200 menu have passed. Record those separately when tested. This is a user-reported hardware result; no independent video/log evidence was supplied with the report.
## First successful return to THEA1200 menu reported — 30 December 2026

The user confirms that after launching the standard `Start VICE (C64)` entry, VICE opened, keyboard input worked, and the user exited VICE and returned to the normal THEA1200 menu.

This is a user-reported live hardware pass for the basic end-to-end lifecycle:
- Stock THEA1200 media menu launches the standard VICE C64 HDF.
- The Pandory runtime dispatches to the VICE AppDir successfully.
- Keyboard input is accepted by VICE.
- The VICE exit/menu action returns to the original THEA1200 menu.

The exit result confirms the expected return path works in this tested setup. It does not yet prove repeated launch/exit reliability, save/config persistence, joystick operation, audio, full keyboard/special-key coverage, or behavior after power cycling. Keep those as separate tests.
## First live SID audio result reported — 30 December 2026

The user reports hearing the expected electronic tone from the VICE C64 sound test. This is a live, user-reported pass for audible SID audio output on the tested THEA1200 setup.

The user also reports a BASIC syntax error during the test sequence. The exact offending line and timing were not supplied, so the syntax error is recorded separately as an unresolved test-script/input anomaly. It does not negate the positive audio result. No independent recording or log was supplied.
## Live Escape RUN/STOP and joystick polling result — 30 December 2026

The user reports that the joystick-polling BASIC program runs and that Escape on the THEA1200 keyboard works as the C64 RUN/STOP action.

This confirms a useful C64 special-key mapping in the tested setup. It does not, by itself, confirm each joystick direction or fire button: the user has not explicitly reported the displayed joystick values changing for each input. Individual controller inputs remain to be verified.
## Joystick input confirmed in live test — 30 December 2026

The user confirms that the joystick polling BASIC program's displayed input values change when the controller is operated. This is a live, user-reported pass for controller input reaching the emulated C64 joystick port in the tested setup.

Combined live test results now include successful VICE launch, basic keyboard input, Escape-to-RUN/STOP, audible SID output, joystick input response, and return to the normal THEA1200 menu. Save/config persistence, power-cycle behavior, longer-session stability and broad game-specific controller compatibility remain untested.
## British keyboard setting persisted across VICE relaunch — 30 December 2026

The user reports that after selecting British (UK) under VICE Settings management, choosing Save current settings, exiting VICE and launching it again, the setting remained British (UK).

This is a live, user-reported pass for configuration persistence across VICE relaunch. The active keymap was Symbolic during the check. The observation is consistent with the app's USB-resident per-mode VICE configuration design, but does not yet prove persistence after a full THEA1200 power cycle. Actual UK punctuation and shifted-key correctness are still to be tested separately.
## UK keyboard configuration survived full THEA1200 power cycle — 30 December 2026

The user reports that after saving British (UK) keyboard mapping, exiting VICE, powering the THEA1200 fully off with the USB still inserted, and powering it back on, the UK setting remained selected when VICE was launched again.

This is a live, user-reported pass for persistence of the tested VICE configuration across a full THEA1200 power cycle. Along with the earlier VICE relaunch check, it supports that the configuration is stored persistently in the tested USB/app setup. Do not generalize this to every VICE setting or future software build without further checks.
## Accurate VICE C64 mode live test reported — 30 December 2026

The user reports completing the guided test of the Pandory **Start VICE (C64 Accurate)** launcher and changing its keyboard mapping to British (UK). The guided test covered launching the Accurate variant, typing, checking sound and exiting back to the THEA1200 menu; the user reported that all steps were done.

This adds a positive live test result for the `vice-x64sc` dispatch path alongside the earlier standard `vice-x64` test. The report does not provide measured performance, detailed key-by-key results or a full power-cycle persistence check specific to the Accurate configuration. Do not infer those beyond what was reported.
## Accurate VICE UK setting persisted across relaunch — 30 December 2026

The user confirms that after saving British (UK) keyboard mapping in **Start VICE (C64 Accurate)**, exiting that emulator and launching it again, the setting remained selected. This is a live, user-reported pass for the Accurate `x64sc` mode's normal relaunch configuration persistence.

The standard `x64` configuration has separately survived a full THEA1200 power cycle. A full power-cycle check for the Accurate configuration has not yet been reported.
