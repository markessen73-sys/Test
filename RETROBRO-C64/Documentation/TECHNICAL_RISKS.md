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
