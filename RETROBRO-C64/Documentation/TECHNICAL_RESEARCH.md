# Retrobro C64 for THEA1200 - Technical Research

## Purpose and evidence boundaries

This document records feasibility research for a self-contained Retrobro Commodore 64 USB product intended for THEA1200. Findings are divided into:
- **Repository evidence**: files actually present in this project's GitHub repository.
- **External public documentation**: separately published THEA1200/Pandory1200 add-on documentation.
- **Unverified target assumptions**: matters that still require the complete reference package or physical hardware tests.

No unknown binary or script has been executed. No original Pandory reference files have been modified.

## Repository status (30 December 2026)

Repository: `markessen73-sys/Test`, PR branch `cursor/retrobro-c64-research-c39b`, PR #31.

- `RETROBRO-C64/Reference/` contains only `.gitkeep`.
- The default branch and all returned branch trees contain no Pandory1200, Pandory500, or THEA1200 reference package.
- The other repository visible to the connected GitHub account, `markessen73-sys/New`, is empty.
- The full user-supplied reference archive/package therefore remains unavailable in the checked repository.

## External public documentation inspected

- `miklesz/Pandory1200-AutoNet` README and `patch.py`, commit `979e1f56901d41453f81d5ab4ef3c763f5c176d0`.
- `miklesz/Pandory1200-WiFiStatus` README, commit `def3991edd8b6a4dd2841242b2e6f87769d6cc1a`.
- `RetroIsTheNewBlack/thea1200` network/SSH guide, commit `11de0a690e274902c37f9223c81e6cb978ddbf20`.

### What this establishes

The public add-on README files describe USB-resident add-ons for Pandory1200 1.0, preparation of local copies on a host computer, updates to selected files at the USB root and under `Pandory/.fs/`, and Linux helper processes within Pandory Services. AutoNet describes an AmigaOS startup/menu flow and a return to Workbench using the stock options menu. WiFiStatus describes an Amiga-side 68020 program exchanging data with a Linux helper through USB-resident files.

### What this does not establish

These add-on examples do not establish a generic external Linux application launcher, RetroArch/libretro presence, the full THEA1200 Linux runtime ABI, graphics/audio APIs for a full-screen emulator, or clean return from an arbitrary Linux GUI application. Nor do they replace inspection of the full Pandory1200/Pandory500 reference packages.

## Hardware and runtime unknowns

| Area | Status | Why it matters |
|---|---|---|
| Exact hardware identity / CPU / ABI | Not established from the user's package | Determines binary compatibility. |
| Linux kernel and userspace | Partial evidence of Linux services only | Determines available libc, shell, libraries and launch method. |
| Stock menu/application registration | Not established | Determines whether an emulator can be launched by the user. |
| USB filesystem and mount behavior | Examples show USB root and `/mnt/Pandory/` paths | Actual filesystem, mount timing, permissions and write behavior need target proof. |
| RetroArch/libretro runtime | Not established | Determines feasibility of VICE libretro. |
| Standalone native app execution | Not established for arbitrary user applications | Determines feasibility of standalone VICE. |
| Keyboard/controller event stack | Not established | Needed for C64 key mapping and joystick support. |
| Graphics/audio backend | Not established for full-screen Linux applications | Needed for emulator video/audio. |
| Exit/recovery contract | Stock Workbench return path appears in AutoNet docs | Clean arbitrary-app exit path still unproven. |

## Candidate emulator architecture

Standalone VICE `x64`/`x64sc` may suit a dedicated C64 product if native process execution, libraries, display/audio, input and clean exit are available. VICE libretro is relevant only if a supported RetroArch/libretro runtime already exists or can be launched through a documented mechanism. Neither path should be selected before USB launch proof.

## Keyboard feasibility

The first proof of concept should boot C64 BASIC and validate physical typing before game-library work. The keyboard mapping file remains a draft: no THEA1200 input event codes or scancodes have been captured. Critical tests include punctuation and shifted symbols, Return, Delete/Insert, cursor keys, F1-F8, Commodore, RUN/STOP, RESTORE, SHIFT LOCK and joystick controls. Symbolic and positional mapping both need evaluation.

A C64 keyboard matrix and special actions are not equivalent to a modern PC keyboard. RESTORE may require a special emulator action rather than a normal key; Commodore and SHIFT LOCK need deliberate assignments. Do not commit actual event mappings until captured on the target.

## Self-contained USB product requirements

- Launch via a supported THEA1200 UI/application mechanism.
- Keep emulator payload/configuration and user saves on removable USB where supported.
- Avoid persistent internal-storage or firmware modifications.
- Return to the stock environment cleanly.
- Do not bundle ROMs, Kickstart files or copyrighted games without distribution rights.
- Treat SSH/root access as a development-only diagnostic, not a customer requirement.

## Recommended proof-of-concept gates

1. Acquire and catalogue the full Pandory1200 and relevant THEA1200 documentation; keep originals immutable.
2. Identify the exact stock UI external-app launch interface and return contract.
3. Verify CPU/ABI, Linux userspace, filesystem, mount path, permissions and runtime libraries.
4. Prove a benign USB-launched Linux process and clean return to the stock UI.
5. Identify graphics/audio/input backends and capture physical keyboard/controller events.
6. Test standalone VICE and VICE libretro only through the proven launch path.
7. Boot C64 BASIC from USB, test keyboard functions, then test legal media, joystick, saves and power-cycle behavior.
8. Stage a reproducible USB prototype only after all preceding gates pass.

## Current conclusion

Published Pandory1200 add-on documentation gives a credible starting point for USB-resident extensions and confirms that Linux helper processes exist in the described environment. It does not yet show the generic Linux app launch contract needed for Retrobro C64. The full user-requested Pandory1200/Pandory500 package is still missing from the checked repository, so the project's next decisive task is reference intake plus proving an external-app launch/return path on THEA1200.
