# Retrobro C64 for THEA1200 - Technical Research

## Purpose and evidence boundaries

This document records feasibility research for a self-contained Retrobro Commodore 64 USB product intended for THEA1200. Findings are divided into:
- **Repository evidence**: files present in this GitHub repository, including the partial Pandory1200 upload on `origin/main` under `Retrobro-C64/Reference/Pandory1200/`.
- **External public documentation**: separately published THEA1200/Pandory1200 add-on documentation.
- **Unverified target assumptions**: matters that still require the missing `pandory.sqxz` runtime, Pandory500 package, or physical hardware tests.

No unknown binary or script has been executed. No original Pandory reference files have been modified.

## Repository status (30 December 2026)

Repository: `markessen73-sys/Test`, PR branch `cursor/retrobro-c64-research-c39b`, PR #31.

- PR branch path `RETROBRO-C64/Reference/` contains only `.gitkeep`.
- `origin/main` contains a partial Pandory1200 reference upload at `Retrobro-C64/Reference/Pandory1200/` (mixed-case `Retrobro-C64`, not the PR branch's `RETROBRO-C64`).
- The upload contains HDF launcher stubs, Amiberry CFG files, README, SDL controller database, thumbnails and timezone, but not `Pandory/.fs/pandory.sqxz`.
- No Pandory500 comparison package is present in the inspected repository tree.
- The other repository visible to the connected GitHub account, `markessen73-sys/New`, is empty.

## External public documentation inspected

- `miklesz/Pandory1200-AutoNet` README and `patch.py`, commit `979e1f56901d41453f81d5ab4ef3c763f5c176d0`.
- `miklesz/Pandory1200-WiFiStatus` README, commit `def3991edd8b6a4dd2841242b2e6f87769d6cc1a`.
- `RetroIsTheNewBlack/thea1200` network/SSH guide, commit `11de0a690e274902c37f9223c81e6cb978ddbf20`.

### What this establishes

The public add-on README files describe USB-resident add-ons for Pandory1200 1.0, preparation of local copies on a host computer, updates to selected files at the USB root and under `Pandory/.fs/`, and Linux helper processes within Pandory Services. AutoNet describes an AmigaOS startup/menu flow and a return to Workbench using the stock options menu. WiFiStatus describes an Amiga-side 68020 program exchanging data with a Linux helper through USB-resident files.

### What this does not establish

These add-on examples do not establish a generic external Linux application launcher, RetroArch/libretro presence, the full THEA1200 Linux runtime ABI, graphics/audio APIs for a full-screen emulator, or clean return from an arbitrary Linux GUI application. Nor do they replace inspection of the full Pandory1200/Pandory500 reference packages.

## Hardware and runtime unknowns

| Area | Status | Why it matters |
|---|---|---|
| Exact hardware identity / CPU / ABI | Not established by the partial upload | Determines binary compatibility. |
| Linux kernel and userspace | HDF stubs expect a SquashFS runtime but that runtime is missing | Determines available libc, shell, libraries and launch method. |
| Stock menu/application registration | HDF launch entries are file-evidenced; stock UI selection still needs hardware confirmation | Determines whether an emulator can be launched by the user. |
| USB filesystem and mount behavior | Examples show USB root and `/mnt/Pandory/` paths | Actual filesystem, mount timing, permissions and write behavior need target proof. |
| RetroArch/libretro runtime | `retroarch` launch mode is file-evidenced; runtime contents absent | Determines feasibility of VICE libretro. |
| Standalone native app execution | `vice-x64` and `vice-x64sc` modes are file-evidenced; actual binaries absent | Determines feasibility of standalone VICE. |
| Keyboard/controller event stack | Not established | Needed for C64 key mapping and joystick support. |
| Graphics/audio backend | Not established for full-screen Linux applications | Needed for emulator video/audio. |
| Exit/recovery contract | Stock Workbench return path appears in AutoNet docs | Clean arbitrary-app exit path still unproven. |

## Candidate emulator architecture

Standalone VICE `x64`/`x64sc` may suit a dedicated C64 product if native process execution, libraries, display/audio, input and clean exit are available. VICE libretro is relevant only if a supported RetroArch/libretro runtime already exists or can be launched through a documented mechanism. Neither path should be selected before USB launch proof.

## Keyboard feasibility

The first proof of concept should boot C64 BASIC and validate physical typing before game-library work. The keyboard mapping file remains a draft: no THEA1200 input event codes or scancodes have been captured. Critical tests include punctuation and shifted symbols, Return, Delete/Insert, cursor keys, F1-F8, Commodore, RUN/STOP, RESTORE, SHIFT LOCK and joystick controls. Symbolic and positional mapping both need evaluation.

A C64 keyboard matrix and special actions are not equivalent to a modern PC keyboard. RESTORE may require a special emulator action rather than a normal key; Commodore and SHIFT LOCK need deliberate assignments. Do not commit actual event mappings until captured on the target.

## Self-contained USB product requirements

- Launch via a supported THEA1200 UI/application mechanism.
- Keep emulator payload/configuration and user saves on removable USB where supported.
- Avoid persistent internal-storage or firmware modifications.
- Return to the stock environment cleanly.
- Do not bundle ROMs, Kickstart files or copyrighted games without distribution rights.
- Treat SSH/root access as a development-only diagnostic, not a customer requirement.

## Recommended proof-of-concept gates

1. Acquire and catalogue the full Pandory1200 and relevant THEA1200 documentation; keep originals immutable.
2. Identify the exact stock UI external-app launch interface and return contract.
3. Verify CPU/ABI, Linux userspace, filesystem, mount path, permissions and runtime libraries.
4. Prove a benign USB-launched Linux process and clean return to the stock UI.
5. Identify graphics/audio/input backends and capture physical keyboard/controller events.
6. Test standalone VICE and VICE libretro only through the proven launch path.
7. Boot C64 BASIC from USB, test keyboard functions, then test legal media, joystick, saves and power-cycle behavior.
8. Stage a reproducible USB prototype only after all preceding gates pass.

## Current conclusion

The uploaded Pandory1200 HDF launchers now provide direct file evidence for a USB-resident HDF-to-SquashFS runtime handoff and named VICE/RetroArch launch modes. The decisive blocker is narrower than before: `Pandory/.fs/pandory.sqxz` is missing, so the actual runtime filesystem, binaries, VICE/RetroArch packaging, graphics/audio/input stack, keyboard handling and final return behavior remain uninspectable. Pandory500 comparison material is also absent.


## Pandory1200 reference upload inspection — 30 December 2026

The reference files have now been uploaded to the repository's `main` branch in `Retrobro-C64/Reference/Pandory1200/` by commit `d059a9b34b58c4891213968f2f7fda312f352d2a`. This uses mixed-case `Retrobro-C64`, whereas the project documentation folder is `RETROBRO-C64`. Paths are case-sensitive on Linux. The original uploaded reference files have not been moved, renamed, modified, or executed.

### Inventory

- 37 HDF launcher disks, each 131,072 bytes (128 KiB).
- 37 CFG files, each 3,033 bytes. All 37 have the same Git blob SHA and therefore identical contents.
- `README-pandory1200.txt` (1,376 bytes).
- `gamecontrollerdb.txt` (615,267 bytes; 2,307 non-empty lines, SDL GameControllerDB 2.0.16 format).
- `Pandory/pandorythumbs.txt` (4,907,613 bytes).
- `Pandory/timezone` (14 bytes; contains `Europe/Berlin`).

There is no `Pandory/.fs/` directory or `pandory.sqxz` file in this upload.

### Launcher HDF inspection (read-only)

The HDF files were inspected by decoding their bytes and extracting embedded printable strings; no disk image was mounted and no program or script was executed. The C64-related HDFs contain an embedded BusyBox shell launcher and a `Startup-Sequence` reference to `C:host-rum-busybox` / `Pandory-Mode`.

Observed mode descriptors:

| HDF entry | Mode | Runtime |
|---|---|---|
| `Start VICE (C64).hdf` | `vice-x64` | `pandory.sqxz` |
| `Start VICE (C64 Accurate).hdf` | `vice-x64sc` | `pandory.sqxz` |
| `Pandory (Retroarch).hdf` | `retroarch` | `pandory.sqxz` |
| `Pandory Desktop (Linux).hdf` | `desktop` | `pandory.sqxz` |
| `Start Terminal (Linux).hdf` | `terminal` | `pandory.sqxz` |

The embedded launcher:
1. Logs to `/tmp/Pandory-loader.log` and installs an exit cleanup trap.
2. Searches `/tmp/mnt/usb1`, `/tmp/mnt/usb0`, `/tmp/mnt/usb2`, and `/run/media/usb` for its matching HDF under `Pandory/`.
3. Reads a mode descriptor from sector 255 of the HDF and checks the `PANDORY-HDF-MODE-1` signature.
4. Checks that `Pandory/.fs/$runtime` exists and accepts `pandory.sqxz` or a `pandory-*.sqxz` runtime name.
5. Uses `losetup -r` and mounts the SquashFS runtime read-only.
6. Requires `/usr/share/pandory/hdf-runtime-v3` and `/usr/libexec/pandory-hdf-session`.
7. Passes `PANDORY_HDF_SLOT`, `PANDORY_HDF_LOOP`, and `PANDORY_LAUNCH` to the session script.

This is direct file evidence of a USB-resident HDF-to-Linux runtime launch mechanism on THEA1200. It supersedes earlier statements in this document that no launcher mechanism could be found.

### Remaining blocker

The runtime image that the HDFs expect — `Pandory/.fs/pandory.sqxz` — is not included in the uploaded tree. Consequently, the actual Linux filesystem, VICE/RetroArch binaries, shared libraries, graphics/audio backend, VICE configuration, keyboard input implementation, and final process/return behavior cannot yet be inspected. The HDF bootstrap script contains an exit cleanup trap, but the session script itself is in the missing runtime.

### Other uploaded text/config evidence

The uploaded README says the package was tested on THEA1200 firmware 1.0.0 through 1.0.5, warns against updating beyond that without confirmation, and specifies an MBR/exFAT USB stick. It says to place the Pandory files at the USB root, keep `gamecontrollerdb.txt` at the root, put ROMs in `Pandory/.roms/`, and BIOS files in `Pandory/.roms/bios/`. These are statements in the supplied README, not independently verified guarantees for every firmware revision.

The CFG files are Amiberry/UAE machine and input settings, not VICE keymaps. They refer to an A1200R310 model, joystick/mouse mappings, and fixed/removable USB mount aliases at `/tmp/mnt/usb0` and `/tmp/mnt/usb1`. They do not establish Linux keyboard scancodes or C64 keyboard mapping.

The SDL controller database is for game controllers, not physical keyboard mapping. It includes mappings for many controllers, including Retro Games THEC64 devices, but it does not provide THEA1200 physical keyboard events or VICE key assignments.

### Current status after intake

- USB launch mechanism: **file-evidenced**, pending runtime image and hardware verification.
- Standalone VICE entry points: **file-evidenced** (`vice-x64` and `vice-x64sc` mode names).
- RetroArch entry point: **file-evidenced** (`retroarch` mode name).
- Actual Linux runtime and binaries: **not inspectable yet**; `pandory.sqxz` is missing.
- Physical THEA1200 keyboard mapping: **not established**.
- HDF session exit/return details: **partially evidenced only**; bootstrap cleanup exists, session behavior is missing.


## SquashFS runtime image inspection — 30 December 2026

### File identity and integrity

The user supplied `pandory.zip`, containing exactly one file: `pandory.sqxz` (59,469,824 bytes). SHA-256:

```
6e4f7c973d32e5ac03c78a7e425c56056bd685c8ea3a9e7930bf1f2020ed55dc
```

This exactly matches the hard-coded SHA-256 expected by the public Pandory1200 AutoNet preparation code for the unmodified Pandory1200 1.0 image (`miklesz/Pandory1200-AutoNet`, commit `979e1f56901d41453f81d5ab4ef3c763f5c176d0`, `patch.py`). The image is SquashFS 4.0, little-endian, XZ compressed, with 128 KiB data blocks, 1,157 inodes and creation time 2026-12-23 14:01:06 UTC. SquashFS records 59,465,958 bytes used.

The image was inspected read-only by parsing its filesystem index and reading selected text/configuration files. It was not mounted as a live filesystem and no binaries or scripts from it were executed.

### Runtime role and USB handling

The image contains a 32-bit ARM EABI Linux runtime with BusyBox, Pandory's HDF-session supervisor, application dispatch scripts, SDL libraries, ALSA support and services. It is not the VICE application package itself.

The HDF launcher hands off to `/usr/libexec/pandory-hdf-session`. That script:
- Sets up a private mount/PID environment and a Linux chroot.
- Identifies the USB block device and contains explicit handling for `vfat`, `exfat`, `texfat` and `fuseblk`.
- Binds the USB filesystem into the application environment as `/mnt` and `/run/media/usb`.
- Starts Pandory services and invokes `/bin/pandash-inner` with `PANDORY_LAUNCH` set to the HDF's mode.
- Supervises the foreground app, logs diagnostics in RAM and cleans up child processes, tracked mounts and the SquashFS loop device on exit.

### Confirmed C64 dispatch and missing app bundle

The included `/bin/pandash-inner` dispatches:
- `vice-x64` to `/bin/open /mnt/Pandory/.Apps/Vice/Vice.app x64`.
- `vice-x64sc` to `/bin/open /mnt/Pandory/.Apps/Vice/Vice.app x64sc`.
- `retroarch` to `/bin/open /mnt/Pandory/.Apps/Retroarch/Retroarch.app`.

The included `/bin/pandory-app` helper shows the app package format: it mounts the selected `.app` payload as a read-only SquashFS image, checks for an executable `AppRun` entry point, optionally checks an `app.conf` runtime declaration, launches the app, waits for it to exit, saves shared user state where applicable, and unmounts the app image.

This is direct evidence that the HDF launch modes are dispatch keys, not the emulator executables themselves. The VICE app bundle must separately exist on the USB stick at:

```
Pandory/.Apps/Vice/Vice.app
```

A fresh GitHub tree check of `main` finds no `.Apps/` folder, `Vice.app` or `Retroarch.app` in the uploaded reference tree. The external app packages were not part of the files uploaded so far.

### SDL, graphics, input and audio evidence

- The runtime includes SDL2 and SDL3 shared libraries, both ELF32 little-endian ARM EABI binaries.
- `/usr/share/pandory/shared-sdl-v1.json` identifies SDL2 at `/usr/lib/libSDL2-2.0.so.0.9.0` with a source path labelled `sdl2-evdev-cache1200`.
- The same JSON identifies SDL3 at `/usr/lib/libSDL3.so.0.4.20` and lists `malifb` and `x11` backends.
- The SDL2 binary exposes standard SDL keyboard/scancode and joystick/game-controller APIs. The source-path label is not itself proof of a THEA1200 key-event mapping.
- ALSA configuration, an ALSA sequencer module, and Pandory audio-sharing/ALSA helpers are present. This shows platform audio components exist; it is not a VICE hardware audio test.
- The uploaded `gamecontrollerdb.txt` remains game-controller mapping data, not a THEA1200 physical keyboard map.

The actual VICE AppRun and VICE configuration are needed to determine how the app consumes keyboard events. Physical THEA1200 keycodes/scancodes remain unverified.

### Exit and return behaviour

The HDF session supervisor waits for the foreground application, stops its service children, syncs data, unmounts tracked mounts and detaches the runtime loop device. The script comments state that a normal quit returns through the existing helper to the Manhattan stock environment. For non-RetroArch launches, a zero application exit status is deliberately converted to status 1 to avoid the stock firmware's missing-emulator-snapshot compression path. This is source-code evidence, not yet a physical THEA1200 launch/exit test.

### Updated feasibility status

- HDF-to-Linux-runtime launch: **confirmed by source inspection**.
- USB filesystem handling and binding into the chroot: **confirmed by source inspection**.
- VICE C64 dispatch modes: **confirmed** (`x64` and `x64sc`).
- VICE AppDir path and packaging mechanism: **confirmed** (`Pandory/.Apps/Vice/Vice.app`, read-only SquashFS AppDir with `AppRun`).
- VICE version, ELF architecture, linked libraries, configuration and licence: **not yet inspectable** because `Vice.app` is absent.
- Physical keyboard mapping, hardware performance, audio/video and return-to-menu: **not yet hardware-verified**.

### Next required reference

Obtain `Pandory/.Apps/Vice/Vice.app` from the original Pandory USB package. Inspect it read-only for the VICE version/build, AppRun, app.conf, executable architecture, dynamic dependencies, SDL linkage, keyboard configuration and licence files. A separate `Pandory/.Apps/Retroarch/Retroarch.app` is only needed for a direct RetroArch comparison.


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
