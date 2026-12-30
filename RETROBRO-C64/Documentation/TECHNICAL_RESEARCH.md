# Retrobro C64 for THEA1200 - Technical Research

## Purpose

This document records technical feasibility research for a Retrobro Commodore 64 USB product intended for THEA1200. It is deliberately scoped to safe inspection and planning only: no unknown binaries, installers, emulators, launcher scripts, or reference packages were executed, and no original reference files were modified.

## Verified local evidence

- The current checkout is `github.com/markessen73-sys/Test`.
- The root `README.md` describes an unrelated GitHub Pages project named "Mickey's Boxing Gym" and browser play links, not Retrobro, THEA1200, Pandory, C64 emulation, or a USB package.
- Before the first Retrobro documentation commit, local searches found no pre-existing files or directories matching `RETROBRO`, `A1200`, `THEA`, or `Pandory`.
- No local emulator binaries, Pandory packages, THEA1200 firmware dumps, USB package templates, C64 ROMs, disk/tape images, manuals, keyboard maps, or prior Retrobro C64 build artifacts were present in the inspected checkout.
- `RETROBRO-C64/Reference/` is currently a placeholder for future supplied materials in this checkout; only `.gitkeep` is visible there. A later request stated that `Reference/Pandory1200` was extracted, but that tree is not present in this VM, including ignored/untracked checks and after fetching the relevant remote branches.
- The requested project folders now exist under `RETROBRO-C64/`: `Reference`, `Development`, `USB_Build`, `Testing`, and `Documentation`.

## Corrected hardware position

The project must treat THEA1200 as its own target until reliable evidence proves otherwise. This documentation must not equate THEA1200 with THEA500 Mini, THEC64, or any other mini-console platform, and must not assume shared hardware, firmware, operating system, launcher, USB layout, controller stack, or emulator compatibility.

Reliable THEA1200 facts still needed:

- Exact retail/development hardware identity.
- CPU architecture and ABI.
- Operating system and userspace runtime.
- Supported USB filesystems and mount behavior.
- Launcher discovery and execution model.
- Physical keyboard event model.
- Controller and joystick input stack.
- Supported graphics/audio APIs.
- Any vendor constraints around executable loading.

## Assumptions to validate

- `Retrobro C64` means a removable USB-delivered C64 experience containing launcher metadata, emulator configuration, keyboard/controller mapping, and user-supplied legal media.
- USB independence is a primary product goal: the target should run from removable storage without requiring destructive internal storage changes.
- A final installer must not be designed until a proven launch method exists on THEA1200 hardware or a verified matching target environment.
- Any Pandory involvement is unproven unless a THEA1200-compatible Pandory package or documentation is supplied.

## Feasibility summary

A Retrobro C64 USB product is plausible as a research target, but it is not buildable or certifiable from this checkout alone. The dominant blocker is missing evidence, not repository implementation complexity. The project needs target reference material, a proven USB launch method, a verified emulator runtime, and input tests before installer or release packaging work can begin.

## Candidate technical architecture

```text
RETROBRO-C64/
  Reference/       # Supplied original packages/manuals; keep unchanged
  Development/     # Working configs, launcher notes, mapping drafts
  USB_Build/       # Rebuildable staged USB filesystem, not a final installer
  Testing/         # Test matrix, logs, screenshots, hardware notes
  Documentation/   # Research and milestone documentation
```

Reference packages should be copied into `Reference/` unchanged, hashed, and inspected only as evidence. Derived working files should live in `Development/` or `USB_Build/`.

## Core dependencies

| Dependency | Local status | Why it matters |
|---|---:|---|
| THEA1200 hardware documentation or dumps | Missing | Required before claiming runtime, launcher, or input compatibility. |
| Proven THEA1200 USB launch method | Missing | Required before designing any installer or product packaging. |
| Pandory package/documentation for THEA1200, if applicable | Missing in this VM | `Reference/Pandory1200` was requested for inspection but is not visible in this checkout. Pandory cannot be assumed to support THEA1200. |
| Target-compatible C64 emulator | Missing | Needed for video/audio/input/media testing. |
| VICE keyboard configuration reference for selected build | Missing | Required to generate a real keyboard map. |
| Legal C64 ROM/test media plan | Missing | Required for compliant testing and distribution decisions. |
| Real hardware test evidence | Missing | Required before compatibility claims. |

## Recommended proof-of-concept stages

1. **Reference intake**: place supplied materials in `RETROBRO-C64/Reference/` unchanged, record hashes, and catalogue what is actually present.
2. **Hardware identification**: establish THEA1200 CPU/OS/ABI/input stack from reliable source material or hardware inspection.
3. **USB launch proof**: demonstrate a minimal benign executable or known-safe launcher entry from USB on THEA1200 before any installer design.
4. **Emulator evaluation**: compare standalone VICE `x64`/`x64sc` and VICE libretro using the proven launch method and known runtime constraints.
5. **Keyboard/input validation**: capture physical key events, choose symbolic or positional VICE mapping, and test C64 matrix-sensitive keys.
6. **USB prototype**: stage a minimal, reproducible USB build under `USB_Build/` after launch and emulator feasibility are proven.
7. **Hardware verification**: validate launch, exit, input, audio/video, persistence, and power-cycle behavior on actual target hardware.

## Non-goals for this milestone

- Building a final installer.
- Building or running an emulator.
- Executing unknown binaries or launcher scripts.
- Modifying supplied reference packages.
- Claiming THEA1200 compatibility without target evidence.
- Assuming THEA1200 shares hardware, firmware, launcher, or USB behavior with any other device.

## Current conclusion

The project should remain in research and evidence-gathering mode. The next decisive milestone is a proven THEA1200 USB launch path; until that exists, emulator packaging and installer design would be speculative.
