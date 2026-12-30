# Retrobro C64 for THEA1200 - Technical Research

## Purpose

This document records the initial technical feasibility research for a Retrobro Commodore 64 package intended for THEA1200. It is deliberately scoped to safe inspection and planning only: no unknown binaries, installers, or scripts were executed, and no original reference packages were modified.

## Verified local evidence

- The current repository is a Git repository on branch `main` before this work began, with remote `github.com/markessen73-sys/Test`.
- The root `README.md` describes an unrelated GitHub Pages project named "Mickey's Boxing Gym" and lists browser play links, not Retrobro, THEA1200, Pandory, or C64 material.
- Workspace searches found no pre-existing files or directories matching `RETROBRO`, `A1200`, `THEA`, or `Pandory` before this documentation was created.
- No local emulator binaries, Pandory packages, THEA1200 firmware dumps, USB package templates, Kickstart ROMs, C64 ROMs, disk/tape images, manuals, or prior Retrobro C64 build artifacts were present in the inspected checkout.
- The requested project root and folders were missing and have now been created under `RETROBRO-C64/`.

## Assumptions to validate

- `THEA1200` refers to a THEA500/A500 Mini-family target or compatible THEC64/THEA-style Linux-based mini console environment that can launch software from USB.
- `Retrobro C64` means a USB-delivered C64 launcher/emulation bundle with menu assets, emulator configuration, keyboard/controller mapping, and game media supplied separately.
- `Pandory` refers to the community Pandory/Pandory500-style USB launcher/mod environment for THEA500 Mini-class devices.
- The target device is not expected to be permanently modified; the preferred approach is a removable USB build.

## Feasibility summary

A Retrobro C64 package appears technically feasible as a research and prototype project, but not buildable from this checkout alone. The repository currently lacks the required reference packages, emulator binaries, device-specific launcher examples, and test hardware evidence. The safest path is to treat this as a documentation and prototyping milestone until the missing references are supplied.

The likely implementation shape is:

1. Build a USB folder structure that the target launcher recognizes.
2. Include or reference a C64 emulator that runs on the target device CPU/OS.
3. Configure launch scripts or metadata so C64 content appears as selectable entries.
4. Provide keyboard and controller mapping suitable for THEA1200 input devices.
5. Test on real target hardware using non-destructive USB boot/launch methods.

## Candidate technical architecture

```text
RETROBRO-C64/
  Reference/       # Original packages, manuals, launcher examples; not modified
  Development/     # Working configs, scripts, manifests, mapping drafts
  USB_Build/       # Staged USB filesystem; should remain rebuildable
  Testing/         # Test matrix, logs, screenshots, user acceptance notes
  Documentation/   # Research and milestone documentation
```

The final USB package should be generated from material in `Development/` and externally supplied legal assets, not by hand-editing original files in `Reference/`.

## Core dependencies

| Dependency | Status in checkout | Notes |
|---|---:|---|
| THEA1200 / THEA500 Mini reference package | Missing | Needed to confirm exact USB launch conventions and supported binaries. |
| Pandory reference package | Missing | Needed to inspect launcher hooks, folder names, metadata, and supported emulators. |
| C64 emulator binary for target CPU/OS | Missing | VICE is the likely technical baseline, but a target-compatible build must be verified. |
| Legal C64 ROM assets | Missing | Required by many emulator configurations; licensing must be confirmed. |
| C64 test content | Missing | Needed for keyboard, joystick, disk, tape, and save-state validation. |
| Real THEA1200 hardware or captured environment | Missing | Required before claiming compatibility. |

## Recommended proof-of-concept stages

1. **Reference intake**: copy supplied reference archives/packages into `RETROBRO-C64/Reference/` unchanged, record hashes, and inspect only by extraction into a separate working area.
2. **Launcher discovery**: document Pandory/THEA launch entry format, required USB paths, executable permissions, and environment variables.
3. **Emulator smoke test**: identify a known-good C64 emulator binary for the target and run it only in a controlled environment or on test hardware.
4. **Input mapping test**: validate joystick directions, fire buttons, virtual keyboard access, and THEA1200 keyboard behavior.
5. **USB prototype**: stage a minimal single-title USB build under `USB_Build/` with reproducible notes.
6. **Hardware verification**: test boot, launch, exit, save/load, and power-cycle behavior on the actual target.

## Non-goals for this milestone

- Building a final installer.
- Executing unknown project binaries or launcher scripts.
- Modifying supplied reference packages.
- Bundling copyrighted ROMs or game images.
- Claiming confirmed THEA1200 compatibility without target hardware tests.

## Current conclusion

The project is feasible enough to proceed to reference intake and prototype planning, but blocked from implementation by missing target references and emulator assets. The next milestone should gather the missing packages, hash and catalogue them, then update these documents with evidence from those files.
