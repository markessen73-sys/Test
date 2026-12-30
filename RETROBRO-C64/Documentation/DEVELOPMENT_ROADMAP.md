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
- Identify target hardware, firmware/package versions, and Pandory version.
- Update `PANDORY_ANALYSIS.md` and `THEA1200_COMPATIBILITY.md` with verified paths and formats.

Gate:

- Reference package structure and USB launcher convention are documented from local evidence.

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
- Create test cases under `RETROBRO-C64/Testing/`.

Gate:

- BASIC typing and joystick game tests have clear expected results.

## Milestone 5 - USB smoke build

Deliverables:

- Stage a minimal USB build under `RETROBRO-C64/USB_Build/`.
- Include only legal, redistributable content or documented placeholders.
- Record exact build steps.
- Do not create a final installer until hardware smoke testing succeeds.

Gate:

- USB media is recognized and launcher entry appears on target hardware.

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

- Missing Pandory/THEA1200 reference package.
- Missing emulator binary/source and license review.
- Missing legal C64 test media/ROM strategy.
- Missing target hardware test evidence.
