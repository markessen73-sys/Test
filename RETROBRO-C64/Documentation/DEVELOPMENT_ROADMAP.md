# Retrobro C64 Development Roadmap

## Scope

This roadmap defines technical milestones for moving from research to a tested USB prototype. It avoids calendar estimates and focuses on dependencies, validation gates, and deliverables.

## Verified local evidence

- The requested Retrobro C64 project folders were absent before this work and have now been created.
- Required reference material is not present locally, so implementation cannot begin safely.
- No final installer or executable payload has been created.

## Milestone 1 - Reference intake and catalogue

Deliverables:

- Store original reference packages under `RETROBRO-C64/Reference/` unchanged.
- Record filenames, sizes, hashes, provenance, and licensing notes.
- Identify target hardware, firmware/package versions, and Pandory version only if Pandory is actually supplied and THEA1200 support is evidenced.
- Update `PANDORY_ANALYSIS.md` and `THEA1200_COMPATIBILITY.md` with verified paths and formats.

Gate:

- THEA1200-specific reference structure and USB launcher convention are documented from local evidence.

## Milestone 2 - Emulator selection

Deliverables:

- Identify candidate emulator binaries/source suitable for target CPU/OS.
- Document license and redistribution constraints.
- Inspect dependency requirements without executing unknown code in the repository.
- Choose a first prototype emulator.

Gate:

- Selected emulator has a defensible path to run on target hardware and legally fit the package.

## Milestone 3 - Launcher prototype design

Deliverables:

- Draft launcher metadata and wrapper structure in `RETROBRO-C64/Development/`.
- Define USB staging layout in `RETROBRO-C64/USB_Build/`.
- Define logging and error behavior.
- Define config/save path conventions.

Gate:

- Prototype layout can be reviewed without needing original reference files to be modified.

## Milestone 4 - Input mapping prototype

Deliverables:

- Draft C64 keyboard map.
- Draft joystick/gamepad map with port swap behavior.
- Define virtual keyboard or hotkey strategy if supported.
- Create test cases under `RETROBRO-C64/Testing/` and maintain `Documentation/C64_KEYBOARD_TEST_PLAN.md`.

Gate:

- BASIC typing and joystick game tests have clear expected results.

## Milestone 5 - USB smoke build

Deliverables:

- Stage a minimal USB build under `RETROBRO-C64/USB_Build/` only after a THEA1200 USB launch method is proven.
- Include only legal, redistributable content or documented placeholders.
- Record exact build steps.
- Do not design or create a final installer until THEA1200 USB launch and hardware smoke testing succeed.

Gate:

- USB media is recognized and a verified launch entry or equivalent proven method works on target hardware.

## Milestone 6 - Hardware validation

Deliverables:

- Test logs in `RETROBRO-C64/Testing/`.
- Evidence for launch, input, audio/video, exit, save persistence, and power-cycle behavior.
- Updated risk register.

Gate:

- Known critical blockers are resolved or documented with workarounds.

## Milestone 7 - Release packaging decision

Deliverables:

- Decide whether to build a final installer/package.
- Confirm licensing and redistribution status.
- Confirm documentation completeness.
- Prepare release notes and known limitations.

Gate:

- User explicitly approves release packaging/final installer work.

## Current blockers

- Missing THEA1200-specific reference package or launch documentation; Pandory is relevant only if THEA1200 support is proven.
- Missing emulator binary/source and license review.
- Missing legal C64 test media/ROM strategy.
- Missing target hardware test evidence.


## Reference intake milestone update — 30 December 2026

The top-level Pandory1200 reference files are now committed on `main` under `Retrobro-C64/Reference/Pandory1200/`. The upload includes 37 HDF launcher disks, 37 identical Amiberry CFG files, the package README, an SDL controller database, thumbnails metadata and timezone data. Original reference files remain untouched.

The HDFs provide a concrete launch path and declare VICE modes `vice-x64` and `vice-x64sc`, plus RetroArch, Linux Desktop and Terminal modes. The next dependency is the missing shared runtime `Pandory/.fs/pandory.sqxz`, expected by all these launchers. Obtain/inspect that runtime before trying to build an emulator package.

Updated gates:
1. **Reference intake (partially complete):** top-level files catalogued; missing `.fs/pandory.sqxz` remains outstanding.
2. **Runtime inspection:** inspect the SquashFS filesystem, binary architecture, VICE/RetroArch payloads, libraries, launch session, graphics/audio and input config without executing binaries.
3. **Hardware launch test:** use an existing `Start VICE (C64)` entry on target hardware only after version compatibility and safe backup are confirmed.
4. **Keyboard validation:** capture physical key events and test C64 BASIC before any custom mapping.
5. **USB prototype:** stage only after runtime, launch, return and persistence have been demonstrated.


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
## VICE 3.10 archive and keyboard validation milestone — 30 December 2026

The VICE 3.10 data archive is now available in the repository reference tree and its local SHA-256 has been verified. The VICE AppDir inspection confirms that first launch expects this archive alongside Vice.app, checks a 474-entry required-data manifest, and imports data to USB storage. Successful execution of that validation/import remains a test gate.

The next implementation milestone is a controlled test-USB preparation and physical THEA1200 smoke test, not a final Retrobro installer:
1. Place Vice.app and vice-3.10.tar.gz together at Pandory/.Apps/Vice/ on a disposable test USB.
2. Preserve the original Pandory launcher HDF, config, runtime and root-level controller database.
3. Verify first-run data validation/import and persistence.
4. Test British host keyboard mapping with both symbolic and positional C64 keymaps.
5. Test BASIC input, special keys, joystick, audio/video and return-to-menu behavior.
6. Record hardware evidence before deciding whether to alter the VICE wrapper or produce a distributable USB build.

Do not bundle or publicly redistribute ROM/data files until their rights have been checked. Do not modify original reference files or production firmware during this milestone.
## Live smoke-test milestone reached — 30 December 2026

The user reports that VICE opened successfully and keyboard input worked in a live test. The project has therefore moved beyond static package inspection: there is now a positive initial runtime/input result from the target setup.

The next milestone is structured validation rather than further emulator selection:
1. Record the VICE mode and active keyboard layout/mapping.
2. Complete a BASIC typing and punctuation test, then test all C64-specific and function keys.
3. Test audio and joystick behavior.
4. Test save/config persistence across a full exit and relaunch.
5. Confirm clean return to the original THEA1200 menu, then repeat the launch/exit cycle.
6. Capture concise evidence (photo/video or logs) and update each test result independently.

Do not mark the full keyboard test, audio, joystick, persistence or clean-exit requirements complete until each is actually checked. Keep legal review of ROM/data redistribution separate from technical feasibility.
## End-to-end VICE launch and return milestone — 30 December 2026

The user has now reported a successful live sequence on THEA1200:
1. Select the standard Start VICE (C64) HDF from the Pandory media menu.
2. VICE opens.
3. Keyboard input works.
4. Exit VICE.
5. The normal THEA1200 menu reappears.

This is a positive end-to-end feasibility milestone for the standard C64 VICE path and demonstrates that the existing launcher can return control to the stock environment in the tested case.

Next work should focus on full input compatibility, sound, joystick, save/config persistence and repeatability. Do not begin final commercial USB packaging or claim general reliability until those tests and the ROM/data redistribution review are completed.
## SID audio smoke test passed — 30 December 2026

The user reports audible sound during the C64 BASIC SID test. Record basic VICE audio output as an initial live pass.

A syntax error also appeared during the test sequence, but the offending line and cause are unknown. Track that as a separate BASIC test-script/input issue; it does not invalidate the audible audio result.

The next functional test is joystick input, followed by save/config persistence and repeatability. Longer-duration audio quality/stability is not yet established.
## Live controller input milestone reached — 30 December 2026

The user confirms that the joystick polling BASIC program's displayed values change when operating the controller. Record basic joystick/controller input as passed for the tested setup.

The live feasibility sequence now has user-reported passes for:
- Standard VICE C64 launch.
- Basic keyboard input.
- Escape mapped to C64 RUN/STOP.
- Audible SID sound.
- Joystick/controller input response.
- Return to the normal THEA1200 menu.

The next major validation gate is save/config persistence across exit and relaunch, followed by a full console power cycle. Also retain broader game-specific joystick and full keyboard coverage as follow-up compatibility work.
## VICE settings persistence across relaunch passed — 30 December 2026

The user reports that the British (UK) keyboard mapping survived Save current settings, exit from VICE, and a fresh VICE launch. Record normal app-relaunch configuration persistence as passed.

Remaining persistence gate: shut down/power off the THEA1200, power it back on, relaunch VICE and confirm the UK mapping is still selected. Then test whether actual UK punctuation/shifted symbols produce the expected C64 characters.
## UK symbolic keyboard punctuation test passed — 30 December 2026

The user reports that the saved British (UK) symbolic mapping produced the expected characters in the BASIC punctuation test, including @, :, ;, *, +, =, -, /, ? and £.

This is an initial live pass for the tested UK punctuation and complements the earlier successful basic keyboard input, Escape-to-RUN/STOP and settings-relaunch persistence tests. Full keyboard coverage remains open. The next persistence gate is a complete THEA1200 power-off/power-on followed by checking that the UK mapping remains selected.
## Full THEA1200 power-cycle persistence passed — 30 December 2026

The user reports that the saved British (UK) keyboard mapping survived a complete THEA1200 power-off and restart with the USB left inserted. After rebooting and launching VICE again, the UK setting was still present.

Record full power-cycle persistence of the tested keyboard configuration as passed. This completes the current basic persistence milestone for that setting (save, VICE relaunch, and console power cycle). Continue to test save-state/media behavior and other VICE preferences separately; this result should not be generalized to all data or settings.
## Both standalone VICE C64 launch modes smoke-tested — 30 December 2026

The user reports completing the guided smoke test for **Start VICE (C64 Accurate)** and changing its keyboard mapping to British (UK). The guided steps included launch, typing, sound and clean exit back to the THEA1200 menu.

The standard `x64` path had already passed the same basic functional checks, and its UK keyboard setting was confirmed to survive a full THEA1200 power cycle. Record both standalone VICE launch modes as basic live-test passes.

The next comparison should be practical rather than theoretical: compare `x64` and `x64sc` performance, responsiveness and compatibility with the same legal test program/game. Do not assume Accurate-mode power-cycle persistence or equal performance until separately tested.
## Accurate-mode settings relaunch persistence passed — 30 December 2026

The user reports that British (UK) keyboard mapping saved in **Start VICE (C64 Accurate)** remained selected after exiting and relaunching the Accurate emulator.

Both standalone VICE modes now have a live pass for UK keyboard configuration persistence across a normal VICE relaunch. The standard `x64` setting has additionally passed a full THEA1200 power-cycle test. Accurate-mode power-cycle persistence remains to be checked separately if that level of assurance is required.
## Standard VICE selected as primary gaming path — 30 December 2026

The user reports that **Start VICE (C64 Accurate)** does not work with games. Since the exact title, media type and failure symptom are not yet known, keep the cause open and do not generalize the result to all games.

For the immediate Retrobro build/test path:
1. Use standard `Start VICE (C64)` (`x64`) as the primary/default gaming mode.
2. Continue USB game loading and compatibility work in standard x64 first.
3. Keep `Start VICE (C64 Accurate)` (`x64sc`) optional pending diagnosis.
4. If needed, reproduce the Accurate-mode issue with one known-good legal D64/PRG and compare the same file and loading steps in both modes.

The Accurate launcher has passed a basic launch/keyboard/audio/exit smoke test, but game compatibility is not established. Do not make it the default based on the word "accurate" alone.
## Mandatory media detach before opening a new game — 30 December 2026

The user confirms standard VICE (`x64`) works with games. The Accurate version (`x64sc`) has a reported game-compatibility problem, so standard x64 is the primary Retrobro gaming path for now.

A new mandatory requirement has been documented in `GAME_LOADING_AND_MEDIA_HANDLING.md`: when a user selects a different title, Retrobro must detach the previous title's mounted media before attaching or autostarting the new title. The clean-media stage must cover all disk drives and also tape/cartridge media when supported; it must not rely solely on same-drive disk replacement.

Implementation and acceptance tests still required:
1. Validate selected media before disturbing the running title.
2. Safely detach old disk/tape/cartridge media and preserve writable-image changes.
3. Confirm no old title media remains mounted; abort if detach fails.
4. Attach/autostart the new title and verify success.
5. Keep multi-disk swaps within a title separate from switching to a new game.
6. Test D64-to-D64, D64-to-PRG, D64-to-tape, cartridge-to-disk, multiple-drive cleanup, failed-load handling and write preservation on THEA1200.

Do not mark this requirement implemented until those tests pass on hardware.
