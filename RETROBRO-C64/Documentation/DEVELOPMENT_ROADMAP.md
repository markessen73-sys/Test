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
