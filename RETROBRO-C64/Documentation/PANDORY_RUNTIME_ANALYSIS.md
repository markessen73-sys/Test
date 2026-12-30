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
