# USB Launch Method Research

## Scope and current evidence

This document is research only. It does not define a final installer, and no unknown executable or script has been run.

The PR branch's `RETROBRO-C64/Reference/` folder still contains only `.gitkeep`, but `origin/main` contains a partial Pandory1200 upload at `Retrobro-C64/Reference/Pandory1200/`. That mixed-case path is separate on Linux. No Pandory500 comparison package is present, and the required `Pandory/.fs/pandory.sqxz` runtime is missing.

## Product requirement

Retrobro C64 should be delivered as a self-contained removable USB product. Ideally:
- Insert the USB and start the C64 experience using a supported THEA1200 UI mechanism.
- Keep emulator, configuration, games supplied by the user, saves, and logs on USB where the platform permits.
- Avoid permanent changes to internal console storage or firmware.
- On exit/removal, leave the original console environment intact.

This is a product requirement, not a verified current capability.

## Evidence from public THEA1200/Pandory1200 add-on documentation

Inspected public documentation from:
- `miklesz/Pandory1200-AutoNet` at commit `979e1f56901d41453f81d5ab4ef3c763f5c176d0`.
- `miklesz/Pandory1200-WiFiStatus` at commit `def3991edd8b6a4dd2841242b2e6f87769d6cc1a`.

The documented add-ons:
- Store their installation files on the THEA1200 USB drive.
- Replace selected files at the USB root and `Pandory/.fs/pandory.sqxz`.
- Use host-side preparation tools and local working copies.
- Describe Linux helper processes in the Pandory Services environment.
- Describe AmigaOS startup/menu interactions, including the stock RGL Options menu and a Start Workbench action.

This supports the possibility of USB-resident extensions. The uploaded HDF stubs further show a concrete HDF launch handoff, but the missing runtime still prevents verification of the final session script, UI return path, graphics/audio/input handling and actual RetroArch/VICE binaries.

## USB launch questions that remain unanswered

| Topic | Current evidence | Required proof |
|---|---|---|
| Supported volume/filesystem | Examples refer to a USB stick, root files and hidden folders. | THEA1200 official docs or a controlled hardware test of filesystem/partition requirements. |
| Runtime mount path | A community guide references `/mnt/Pandory/`. | Confirm path, case, timing and permissions on the intended firmware. |
| Stock UI discovery | Examples use the device's stock menu and Pandory Services. | Identify the supported menu entry/manifest/application integration mechanism. |
| Linux process launch | Background helpers are described. | Demonstrate a benign test process launched intentionally from the stock UI. |
| Full-screen graphics | No full-screen Linux app backend established. | Identify running display session, SDL/DRM/fbdev/OpenGL availability and handoff. |
| Audio | No emulator audio path established. | Identify audio stack/device and validate an application test tone. |
| Input | Menu key events are described; Linux keyboard events are not. | Capture actual keyboard/controller events from the target application context. |
| Exit/recovery | AutoNet documents return to Workbench via stock options flow. | Prove clean app exit and return to the original UI without restart loops or persistent changes. |
| USB writes | Add-ons persist files on USB. | Prove writable paths and persistence for configs/saves; test safe removal and power interruption. |

## Candidate launch approaches (not yet proven)

1. **Existing stock menu integration**: preferred if THEA1200 provides a supported registration format or external-app mechanism.
2. **Pandory Services handoff**: potentially useful if maintainers document a supported app-launch interface. The existence of Linux helper tasks alone is insufficient.
3. **AmigaOS-side launcher calling a Linux helper**: only if the platform provides a documented, stable handoff mechanism to a user process and a reliable return path.
4. **Standalone Linux boot or replacement environment**: contrary to the desired no-permanent-modification experience unless it can be proven entirely USB-resident and safely reversible; not the first choice.

Do not choose among these until the package/launcher contract is inspected or confirmed by reliable THEA1200-specific documentation.

## Required proof sequence

1. Obtain the full Pandory1200 reference package and any official/maintainer launcher notes. Keep originals unchanged.
2. Inventory files, versions, checksums, file types and licences.
3. Identify the actual THEA1200 menu/launcher integration mechanism from source files or authoritative documentation.
4. Establish Linux runtime details: CPU/ABI, kernel/userspace, display/audio/input APIs, filesystem and mount behavior.
5. Design a benign proof-of-launch payload that performs no persistent changes.
6. Verify launch from USB, full-screen display access, input/audio, clean exit and return to the stock UI.
7. Only then compare standalone VICE against VICE libretro and stage a USB prototype.
8. Validate config/save persistence, safe removal and reboot behavior on physical hardware.

## Proposed project staging layout

This is an internal workspace convention only, not a known THEA1200 USB format:

```
RETROBRO-C64/
  Reference/       # Immutable source packages and manuals
  Development/     # Derived notes, test wrappers and configuration drafts
  USB_Build/       # Reproducible staged content after launch proof
  Testing/         # Logs and hardware test evidence
  Documentation/   # Research and release documentation
```

## Safety and product constraints

- Do not execute unknown reference binaries or scripts during file review.
- Do not modify original files under `Reference/`.
- Do not patch a Pandory system image or internal storage as part of initial feasibility research.
- Keep configuration, saves and logs on USB only after writable mount paths are verified.
- Avoid dependence on SSH/root access for the consumer product.
- Do not bundle copyrighted Kickstart ROMs, C64 ROMs, or game images without distribution rights.
- Treat any firmware update or system-image modification as a separate, explicit risk decision.

## Current conclusion

USB-resident customisation and an HDF-to-SquashFS launch bootstrap are now file-evidenced. The independent Retrobro C64 USB product is plausible if it can supply or depend on the expected runtime layout, but installer/product design remains blocked until `pandory.sqxz` is inspected and hardware confirms launch, input, graphics/audio and clean return behavior.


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
