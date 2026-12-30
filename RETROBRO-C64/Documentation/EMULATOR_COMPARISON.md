# C64 Emulator Comparison for Retrobro C64

## Scope

This document re-evaluates standalone VICE `x64`/`x64sc` versus VICE libretro for a USB-first THEA1200 product. No emulator binaries or target runtime references are present locally, so this is a decision framework rather than a compatibility result.

## Verified local evidence

- No C64 emulator binary, source tree, package archive, configuration file, VICE keymap, RetroArch package, libretro core, or license file was present before this documentation work.
- The uploaded HDF stubs identify launch modes `vice-x64`, `vice-x64sc`, and `retroarch`, all depending on the missing `Pandory/.fs/pandory.sqxz` runtime.
- No VICE binary, RetroArch binary, libretro core, VICE keymap, or runtime filesystem is inspectable until that SquashFS image is supplied.

## Unknowns that control emulator choice

| Unknown | Impact |
|---|---|
| THEA1200 CPU/ABI/libc | Determines whether any prebuilt standalone or libretro binary can run. |
| Available graphics/audio/input APIs | Determines standalone VICE backend viability. |
| Proven USB launch method | HDF bootstrap is file-evidenced; hardware UI selection and session return still need proof. |
| Presence of RetroArch/libretro runtime | `retroarch` mode exists; runtime contents are missing. |
| Keyboard event fidelity | Determines whether symbolic or positional mapping can support C64 specials. |
| License/redistribution constraints | Determines what can ship in a USB product. |

## Standalone VICE `x64` / `x64sc`

Potential advantages:

- Direct access to VICE configuration, keymaps, model settings, drive settings, and command-line options.
- Better fit for a dedicated C64 product if native execution and dependencies are available.
- Easier to reason about C64-specific features such as keyboard mapping, true drive emulation, monitor/debug settings, and per-title arguments.
- Can keep configuration and saves in product-controlled USB paths if command-line options support it.

Risks and validation needs:

- Requires a THEA1200-compatible executable and libraries.
- May need SDL or another backend not present on the target.
- `x64sc` may be more accurate but heavier; `x64` or faster variants may be needed if hardware is constrained.
- Exit-to-launcher behavior must be verified.
- Keyboard mapping file syntax and supported options depend on the selected VICE build.

## VICE libretro core

Potential advantages:

- If THEA1200 already has a verified RetroArch/libretro launch path, libretro may reduce product integration work.
- Unified controller mapping, hotkeys, overlays, and save paths may already exist.
- A USB product might package content/playlists/config around an existing runtime if licensing and support allow it.

Risks and validation needs:

- Requires RetroArch or a compatible libretro frontend on THEA1200; this is not locally verified.
- Keyboard-heavy C64 use can be awkward through gamepad-oriented frontend abstractions.
- C64 special keys, positional mapping, and matrix-sensitive behavior may be harder to expose cleanly.
- Per-title disk/tape workflows, virtual keyboard, and port swapping depend on core/front-end option support.
- Product behavior may depend on frontend global settings outside Retrobro control.

## Standalone vs libretro decision table

| Product need | Standalone VICE tendency | VICE libretro tendency |
|---|---|---|
| USB-independent dedicated C64 package | Strong if native launch is proven | Strong only if RetroArch launch is already proven. |
| Precise keyboard mapping | Usually better control | Possible, but frontend abstractions may limit usability. |
| Gamepad-only casual use | Good with configuration | Often convenient if frontend already maps controllers. |
| Launcher simplicity | Depends on executable/wrapper support | Good if frontend is already integrated. |
| Dependency control | Product must supply/verify deps | Frontend supplies some deps if present. |
| Per-game config | Direct CLI/config options | Core options/playlists/remaps; frontend-dependent. |
| Exit behavior | Must be implemented/tested | May already be handled by frontend. |

## Current recommendation

Use the file-evidenced standalone VICE HDF entries as the first hardware-test path, while keeping VICE libretro as a secondary path until the runtime proves RetroArch/core availability.

After launch proof:

1. Test standalone VICE first if THEA1200 can run native binaries from USB with required libraries.
2. Test VICE libretro first only if a THEA1200-supported RetroArch/libretro runtime is already proven.
3. Choose the path that gives reliable keyboard mapping, joystick port control, save persistence, clean exit, and acceptable performance.

## Minimal emulator evaluation checklist

- [ ] Confirm binary architecture and dynamic dependencies.
- [ ] Confirm license and redistribution constraints.
- [ ] Launch to C64 BASIC from USB.
- [ ] Redirect configuration and saves to USB.
- [ ] Validate symbolic and/or positional keyboard mapping.
- [ ] Validate `RUN/STOP`, `RESTORE`, Commodore, SHIFT LOCK behavior, and function keys.
- [ ] Validate joystick port 1/2 selection.
- [ ] Load legal `.prg` and `.d64` test media.
- [ ] Exit cleanly to launcher.
- [ ] Reboot and confirm persistence.

## Current conclusion

Standalone VICE is likely the better dedicated-product fit if native USB execution is proven. VICE libretro is attractive only if THEA1200 already has a proven RetroArch/libretro launch environment. Both remain unverified until reference materials and hardware tests exist.


## Pandory1200 VICE entry evidence — 30 December 2026

The uploaded HDF launcher files provide a concrete new lead. Read-only extraction of embedded text (no HDF was mounted or executed) shows:
- `Start VICE (C64).hdf` selects `vice-x64`.
- `Start VICE (C64 Accurate).hdf` selects `vice-x64sc`.
- Both request the shared `Pandory/.fs/pandory.sqxz` runtime through the `PANDORY-HDF-MODE-1` loader.
- Separate HDF entries select `retroarch`, `desktop`, and `terminal`.

This makes the supplied standalone VICE launch entries the best first hardware test. It is stronger evidence than the earlier generic VICE-versus-libretro decision framework, but it does not prove that the VICE executables or dependencies are present until `pandory.sqxz` is inspected. The runtime is absent from the current upload.

The `.cfg` files are all byte-identical Amiberry/UAE settings, not VICE configuration files. The SDL GameControllerDB is gamepad mapping data, not a keyboard map. Do not use either as a substitute for capturing THEA1200 physical keyboard events.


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
## Live comparison update: standard and accurate standalone VICE both tested — 30 December 2026

The user reports completing the guided live test of the **Start VICE (C64 Accurate)** entry after previously testing **Start VICE (C64)**. The reported Accurate-mode test sequence was completed and the keyboard mapping was changed to British (UK).

This provides a live user-reported pass for the Accurate VICE launcher in the tested setup. The preceding standard C64 entry was also confirmed to launch and return to the THEA1200 menu. Both standalone launch modes are therefore now positively tested at basic functional level.

The practical results reported across the two modes include launch, keyboard operation, sound and clean return to the THEA1200 menu. The user has selected British (UK) keyboard mapping in Accurate mode; persistence across a complete console power cycle has been explicitly confirmed for the earlier tested VICE configuration, but should not be assumed for Accurate mode unless rechecked there.

No controlled performance comparison has been performed between x64 and x64sc. The Accurate build may be more demanding, but frame rate, latency, compatibility with games and long-session stability have not been measured. VICE libretro remains untested.
## Accurate-mode UK configuration persisted across relaunch — 30 December 2026

The user confirms that the British (UK) keyboard mapping was saved in **Start VICE (C64 Accurate)**, then the Accurate emulator was exited and launched again; the UK setting remained selected.

This confirms separate per-mode configuration persistence across a normal VICE relaunch for both tested launch modes:
- Standard `x64`: UK setting survived a full THEA1200 power cycle.
- Accurate `x64sc`: UK setting survived a VICE exit and relaunch.

A full THEA1200 power-cycle test has not yet been explicitly reported for the Accurate `x64sc` configuration. Performance comparison between `x64` and `x64sc` also remains unmeasured.
## Accurate-mode game compatibility issue reported — 30 December 2026

The user reports that **Start VICE (C64 Accurate)** does not work with games. The exact game title, media type, loading method and observed failure are not yet known, so no specific technical cause can be assigned.

This changes the current product recommendation:
- **Standard VICE (`x64`)** should be the primary/default gaming path because it has passed the user's initial launch, keyboard, audio, joystick and return-to-menu tests, and it is the version being used for the next USB game-loading test.
- **Accurate VICE (`x64sc`)** remains an optional diagnostic/compatibility mode only. Its basic launch smoke test passed, but its game compatibility is now an unresolved reported issue.

Do not select x64sc as the product default on the assumption that cycle accuracy guarantees broader game compatibility. Before revisiting it, reproduce the problem with a known-good legal D64/PRG, record the exact loading steps and error/symptom, and compare the same media in x64. Check whether the issue is specific to a game, disk image, drive/timing setting, or x64sc configuration. Until diagnosed, prioritise standard x64 for Retrobro game use.
## Retrobro game switching must detach previous media — 30 December 2026

The user confirms the **standard VICE (x64)** version works with games. The earlier report that games did not work applies to **VICE Accurate (x64sc)**. The product direction is therefore standard x64 as the primary game mode; x64sc stays optional pending diagnosis.

A mandatory product requirement has been added in `GAME_LOADING_AND_MEDIA_HANDLING.md`: every selection of a different title must cleanly detach the previous title's mounted media before the new title is attached or autostarted. This must cover all disk drives, plus tape and cartridge media where supported. Do not rely only on VICE's same-drive disk-image replacement, because that does not guarantee that media in other drives or other media categories have been cleared.

The requirement must also preserve writable disk-image changes, handle multi-disk swaps as an explicit same-title operation, and abort the new launch if detachment fails. This orchestration has not yet been implemented or tested on hardware.
