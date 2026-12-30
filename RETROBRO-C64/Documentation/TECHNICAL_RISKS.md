# Retrobro C64 Technical Risks

## Scope

This document tracks current technical risks for Retrobro C64 on THEA1200 based on safe local inspection and explicit assumptions.

## Verified local evidence

- The current checkout did not include Retrobro C64, Pandory, THEA1200, emulator, or USB package reference files before this documentation was created.
- Therefore, most implementation risks remain unresolved and require external reference material or hardware validation.

## Risk register

| Risk | Severity | Likelihood | Evidence / reason | Mitigation |
|---|---:|---:|---|---|
| Missing visible reference package prevents launcher verification | High | High | `Reference/Pandory1200` was requested for inspection but is not present in this VM; no Pandory/THEA1200 files found locally | Make the extracted package available in this checkout, then hash and inspect safely. |
| Emulator binary incompatible with target runtime | High | Medium | No target ABI/library evidence present | Verify architecture and dependencies before packaging. |
| Keyboard mapping unusable for C64-specific keys | High | Medium | No target input maps or emulator config present | Build focused keymap tests early. |
| USB layout assumptions wrong | High | Medium | No verified launcher folder convention | Derive layout from THEA1200-specific evidence, and from Pandory only if THEA1200 support is proven. |
| Licensing blocks redistribution | High | Medium | ROMs/games/emulators not present or reviewed | Track license for every payload; use placeholders until cleared. |
| Save/config paths not writable or persistent | Medium | Medium | Target mount behavior unknown | Redirect writes to tested USB path; power-cycle test. |
| Audio/video performance inadequate | Medium | Medium | Target hardware and emulator performance unknown | Benchmark VICE variants and lighter fallbacks. |
| Exit-to-launcher unreliable | Medium | Medium | Launcher process contract unknown | Use documented wrapper conventions; test repeated launch/exit loops. |
| USB corruption after power loss | Medium | Low/Medium | Write caching behavior unknown | Minimize writes; document safe shutdown/eject behavior. |
| Scope creep into final installer too early | Medium | Medium | Final installer explicitly out of scope now | Keep milestone gated; build only after approval and validation. |

## Risk handling priorities

1. Acquire and catalogue reference packages.
2. Confirm launcher USB conventions.
3. Confirm target runtime and emulator compatibility.
4. Prototype input mapping.
5. Validate on hardware before release packaging.

## Missing references and blockers

- THEA1200-specific launch documentation, plus Pandory documentation only if it explicitly supports THEA1200.
- THEA1200 hardware documentation or confirmed target environment details.
- Target-compatible C64 emulator binary/source and licenses.
- Legal ROM/game/test-media plan.
- Actual THEA1200 hardware test access or logs from a known matching device.

## Current conclusion

The dominant risk is not code complexity; it is missing verified target evidence. The project should not proceed to final installer work until a proven THEA1200 USB launch method, emulator choice, and hardware smoke test are complete.


## Risk register update after Pandory1200 file intake — 30 December 2026

The launch-path risk has changed: HDF boot files now provide a file-evidenced launch route from the THEA1200 menu through `host-rum-busybox` / `Pandory-Mode` into a SquashFS Linux runtime. This reduces uncertainty about whether an external application mode exists.

The gating risk is now the missing shared runtime `Pandory/.fs/pandory.sqxz`. Until inspected, the project cannot confirm VICE executable presence/version, architecture/ABI, dependencies, graphics/audio support, input behavior, or session cleanup. The HDFs require an HDF runtime v3 marker and session script.

Additional risks:
- Supplied README's firmware compatibility note is only 1.0.0–1.0.5; do not assume later firmware works.
- Supplied README specifies MBR/exFAT; validate on target hardware before preparing USB media.
- The reference path is mixed-case `Retrobro-C64`; Linux path case matters.
- The repository is public; confirm rights before publicly distributing any proprietary Pandory images/files.
- Keyboard event mapping remains unverified; SDL controller DB is not a keyboard map.


## Pandory Linux runtime inspection update — 30 December 2026

The previously high-level unknown launch mechanism has been reduced by inspection of the supplied SquashFS runtime. HDF launch, USB mount handling, app dispatch and session cleanup are now source-evidenced.

The primary current blocker is the separate VICE AppDir at `Pandory/.Apps/Vice/Vice.app`, which is referenced by the runtime but absent from the current uploaded reference tree. Until inspected, VICE version, executable ABI, shared-library dependencies, SDL linkage, keyboard handling and redistribution licence remain unknown.

SDL2/SDL3 and ALSA support components are present in the runtime, but do not prove that the VICE bundle will start, display correctly, accept the THEA1200 keyboard, produce sound or exit cleanly on hardware. No physical target testing has been performed.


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
## Risk register update after first live VICE launch — 30 December 2026

The user reports that VICE opened successfully and keyboard input worked in a live test. This reduces two high-priority feasibility risks:
- **VICE app/runtime incompatibility:** reduced from unresolved/high concern to initial live-launch pass for the tested setup.
- **No usable keyboard input:** reduced from unresolved/high concern to initial basic-input pass.

These are limited results. The exact emulator mode, keyboard mapping, British host-layout setting and tested keys have not been recorded. Full C64 key coverage and special-key handling remain open.

Still unverified: sound, joystick, saving and persistence, repeated launch/exit, return to the original menu, performance under sustained use, and legal distribution rights for the ROM/data files. Maintain these as separate test gates.
## Live return-to-menu risk update — 30 December 2026

The user confirms that VICE was exited successfully and the normal THEA1200 menu reappeared. This reduces the previously unresolved launcher-return risk for the tested standard C64 VICE path.

The combined live results now support:
- VICE launch: initial pass.
- Basic keyboard input: initial pass.
- Return to the stock THEA1200 menu: initial pass.

Do not generalize this to every HDF mode or mark repeated launch/exit, power-cycle recovery, saving, audio, joystick or full key coverage as passed until tested independently.
## Audio risk update after live SID test — 30 December 2026

The user reports that the VICE C64 SID test produced audible sound. This reduces the basic audio-output risk for the tested VICE setup.

A BASIC syntax error also occurred during the test sequence. Its source is unknown and should be investigated separately; do not classify it as an audio failure. Audio quality, stability over longer sessions and behavior after relaunch remain untested.
## RUN/STOP mapping and joystick test update — 30 December 2026

The user confirms that Escape on the THEA1200 keyboard triggers C64 RUN/STOP. This reduces the special-key mapping risk for that function in the tested setup.

The joystick polling BASIC program also runs, but individual direction and fire responses have not been explicitly confirmed. Keep joystick mapping as partially tested until up/down/left/right/fire have each been observed.
## Joystick risk reduced after live input test — 30 December 2026

The user confirms that joystick polling values change when operating the controller. This reduces the basic controller passthrough risk for the tested VICE setup: joystick input is reaching the emulated C64 port.

Do not overgeneralize this to every game or every controller model. Game-specific fire-button expectations, joystick port selection and button behavior may still require compatibility checks. Save persistence, audio stability and power-cycle behavior remain separate risks.
## Configuration persistence risk update — 30 December 2026

The user confirms that the British (UK) keyboard mapping remained selected after saving the settings, exiting VICE and launching it again. This reduces the configuration-write/persistence risk for a normal VICE relaunch in the tested setup.

Do not mark full power-cycle persistence as passed until the THEA1200 has been switched off and back on and the setting rechecked. Key-by-key UK layout correctness is a separate input-compatibility test.
## UK keyboard accuracy risk update — 30 December 2026

The user reports that the expected characters appeared in the UK punctuation test, including @, colon, semicolon, asterisk, plus, equals, hyphen, slash, question mark and pound sign (£). This reduces the UK host-layout risk for the tested punctuation in the active symbolic keymap.

Do not treat the limited punctuation test as full keyboard certification. Full shifted-symbol, modifier, function-key and C64-special-key coverage remains separate. Full power-cycle persistence of the saved UK mapping is also still to be tested.
## Full power-cycle configuration persistence risk update — 30 December 2026

The user confirms that the saved British (UK) keyboard mapping remained present after exiting VICE, powering the THEA1200 off with the USB inserted, powering it back on, and relaunching VICE. This reduces the configuration persistence risk beyond the previously confirmed normal VICE relaunch test.

The result confirms the tested keyboard setting in the current setup; it does not prove that every VICE resource or every later version will persist identically.
## Accurate VICE runtime risk update — 30 December 2026

The user reports completing the guided live test of **Start VICE (C64 Accurate)**, including launch, keyboard operation, sound check and clean return to the THEA1200 menu, and changing its keyboard mapping to British (UK). This reduces the basic compatibility/launch risk for the `x64sc` mode in the tested setup.

Remaining risks include relative performance versus standard `x64`, game compatibility, sustained-session stability, detailed special-key coverage and whether the Accurate-mode UK setting survives a full console power cycle. VICE libretro remains untested.
## Accurate-mode configuration persistence risk reduced — 30 December 2026

The user confirms that the saved British (UK) keyboard mapping in **Start VICE (C64 Accurate)** remained selected after exiting and relaunching that mode. This reduces the configuration persistence risk for the `x64sc` mode across a normal app relaunch.

Full console power-cycle persistence is confirmed for standard `x64`, but has not been explicitly confirmed for `x64sc`. Keep those results distinct.
## Accurate VICE game compatibility risk update — 30 December 2026

The user reports that **Start VICE (C64 Accurate)** does not work with games. The exact title, media type, loading steps and failure symptom have not been supplied; cause is therefore unknown.

Current handling:
- Standard `x64` is the preferred default for Retrobro game testing because its basic live tests have passed and it is the chosen path for USB game loading.
- Accurate `x64sc` remains available as an optional mode, but must not be treated as game-compatible solely because it launches and produces sound.
- Reproduce with a known-good legal game image in both modes, capture the failure symptom, and compare configuration/drive behavior before deciding whether the issue is a VICE setting, image/game-specific incompatibility, performance constraint or packaging defect.

This is an observed user report, not a general claim that x64sc cannot run C64 games.
## Stale media risk when switching games — 30 December 2026

The user requires that opening a new game always detaches the old game's media first. This is now a mandatory product requirement.

VICE 3.10 source evidence:
- The normal disk-image attach path opens/validates the new image, then detaches the old image from the same target drive before attaching the replacement.
- The SDL UI exposes a "Detach all disk images" action covering drives 0 and 1 for units 8–11.
- Same-drive disk replacement alone does not clear other drives, tape images, cartridges, or media left mounted when launching a PRG or another non-disk title.

Mitigation: implement an explicit Retrobro clean-media stage before each new title launch; detach all mounted disks, tape and cartridge media as applicable; verify the clean state; then attach/autostart the new title. Abort the launch and report an error if detachment fails. Preserve writes to writable media and keep same-title multi-disk swapping separate.

Status: requirement documented; Retrobro orchestration and hardware tests are still pending. Standard VICE x64 is the primary gaming path based on the user's report that it works with games. Accurate x64sc remains optional due to the reported game issue.
