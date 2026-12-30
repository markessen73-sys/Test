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
