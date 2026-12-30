# Pandory1200 Reference Inventory

## Provenance and location

Uploaded by the repository owner in commit `d059a9b34b58c4891213968f2f7fda312f352d2a` on 30 December 2026.

Repository: `markessen73-sys/Test`  
Branch: `main`  
Reference path: `Retrobro-C64/Reference/Pandory1200/`

The folder name's case differs from the planned project path `RETROBRO-C64/Reference/`. The reference files have not been moved, renamed, modified, mounted, or executed.

## Inventory

| Type | Count | Size / notes |
|---|---:|---|
| HDF launcher images | 37 | 131,072 bytes each (128 KiB) |
| Amiberry CFG files | 37 | 3,033 bytes each; all identical blob SHA `6114818103ff9ce8b942761af18f4a6709c0b63b` |
| `README-pandory1200.txt` | 1 | 1,376 bytes |
| `gamecontrollerdb.txt` | 1 | 615,267 bytes; 2,307 non-empty lines |
| `Pandory/pandorythumbs.txt` | 1 | 4,907,613 bytes |
| `Pandory/timezone` | 1 | 14 bytes; `Europe/Berlin` |
| **Total files** | **78** | Plus the `Pandory/` directory |

Missing from the upload:
- `Pandory/.fs/`
- `Pandory/.fs/pandory.sqxz` (the shared runtime required by every inspected launcher HDF)

## Important findings

### Package README

The supplied README states:
- Tested on THEA1200 firmware 1.0.0 through 1.0.5; avoid updating beyond that unless working compatibility is confirmed.
- USB stick should be MBR/exFAT.
- Pandory files/folders should be copied to the USB root (not nested in another folder).
- `gamecontrollerdb.txt` should sit at the USB root.
- ROMs belong in `Pandory/.roms/`; BIOS files in `Pandory/.roms/bios/`.
- Listed Wi-Fi, Ethernet and Bluetooth USB drivers; experimental support is listed for USB serial, optical drives and MIDI.

These are statements in the uploaded README and remain subject to target hardware confirmation.

### HDF launch modes

Read-only extraction of printable strings from the HDF bytes showed an AmigaDOS-style disk image with a `Startup-Sequence`, `pandory.sh` BusyBox shell launcher, and a mode descriptor in the final sector. No HDF image was mounted or executed.

| HDF entry | `PANDORY_LAUNCH` mode | Runtime |
|---|---|---|
| `Start VICE (C64).hdf` | `vice-x64` | `pandory.sqxz` |
| `Start VICE (C64 Accurate).hdf` | `vice-x64sc` | `pandory.sqxz` |
| `Pandory (Retroarch).hdf` | `retroarch` | `pandory.sqxz` |
| `Pandory Desktop (Linux).hdf` | `desktop` | `pandory.sqxz` |
| `Start Terminal (Linux).hdf` | `terminal` | `pandory.sqxz` |

The launcher searches `/tmp/mnt/usb1`, `/tmp/mnt/usb0`, `/tmp/mnt/usb2`, and `/run/media/usb`; locates its matching HDF under `Pandory/`; reads the final-sector descriptor; checks `Pandory/.fs/$runtime`; loop-mounts the runtime read-only as SquashFS; requires `/usr/share/pandory/hdf-runtime-v3` and `/usr/libexec/pandory-hdf-session`; and execs the session helper with `PANDORY_HDF_SLOT`, `PANDORY_HDF_LOOP`, and `PANDORY_LAUNCH` set.

### CFG files

All 37 CFG files are byte-identical. The representative config is for Amiberry/UAE and includes the A1200R310 model, graphics crop settings, joystick/mouse settings, and USB aliases mapping fixed/removable storage to `/tmp/mnt/usb0` and `/tmp/mnt/usb1`. These are not VICE keyboard maps or proof of Linux keyboard input behavior.

### SDL controller database

The controller database declares SDL GameControllerDB 2.0.16 format. It contains gamepad mapping strings; it does not map THEA1200 keyboard keys or C64-specific keys such as RESTORE, Commodore, RUN/STOP, or SHIFT LOCK.

## Current blocker

The HDF launchers are an important, target-specific discovery, but their shared `pandory.sqxz` runtime is absent. Until that runtime is supplied and inspected, the actual Linux root filesystem, target binaries, libraries, display/audio backend, keyboard input implementation and VICE session/exit behavior remain unknown.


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
## VICE 3.10 archive and AppDir follow-up — 30 December 2026

### VICE data archive

The user supplied vice-3.10.tar.gz. The archive is also stored on main at:

Retrobro-C64/Reference/Pandory1200/Pandory/vice-3.10.tar.gz

Verified locally:
- 14,366,175 bytes.
- SHA-256: 8e5bac18cbcb9f192380ad3ef881f8790f5b75c41d7b3da65d831985d864d6d1.
- 3,797 regular files in total; 623 regular files under vice-3.10/data/.
- Contains both C64 UK SDL maps: sdl_sym_uk.vkm and sdl_pos_uk.vkm.

The archive is a source/data archive, not an ARM emulator executable. The ARM VICE executables remain in the separate Vice.app SquashFS AppDir.

### Current GitHub locations versus live USB paths

On repository main:
- Vice.app is at repository root.
- vice-3.10.tar.gz is under Retrobro-C64/Reference/Pandory1200/Pandory/.

On a live Pandory USB, the app and archive must instead be siblings at:

    Pandory/.Apps/Vice/
        Vice.app
        vice-3.10.tar.gz

The current repository paths are evidence/reference storage; they are not the final USB layout. Do not move or overwrite the original Pandory reference files as part of this research step.

### Import validation status

The inspected VICE AppRun expects the archive in the parent directory of Vice.app, checks its contents against the AppDir's data-required.sha256 manifest (474 required entries), then imports the required files into the USB-resident VICE data directory. The archive's presence and top-level structure are confirmed; the AppDir's setup validator has not yet been executed, so successful per-file validation/import remains pending.

### Rights caution

The repository is public. Before retaining or redistributing the archive publicly or bundling it in a commercial Retrobro USB, establish the rights for every ROM/data file in the archive. VICE source-code licensing does not automatically grant redistribution rights for copyrighted ROM contents.
