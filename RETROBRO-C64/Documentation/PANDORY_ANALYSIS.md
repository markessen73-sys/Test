# Pandory Analysis for Retrobro C64

## Scope

This document evaluates Pandory only as a possible external launcher/reference path. It does not assume Pandory supports THEA1200 or that THEA1200 shares hardware, firmware, or launcher behavior with Pandory-supported devices.

## Verified local evidence

- No Pandory archive, extracted package, launcher binary, config file, README, or script was present before this documentation work.
- No local files matched `Pandory` before this documentation was created.
- No Pandory package has been supplied or inspected locally.
- No command-line entrypoints, executable formats, folder names, metadata fields, or supported device list have been locally verified.

## Corrected position

Pandory must be treated as unverified for THEA1200 until a reliable THEA1200-specific Pandory package, compatibility statement, source, or hardware test is supplied. Evidence from THEA500 Mini or other devices is not enough by itself to define THEA1200 behavior.

## Information needed if Pandory material is supplied

Inspect without executing unknown binaries:

1. Package name, version, source, and checksum.
2. Explicit supported device list.
3. Whether THEA1200 is named and under what firmware/version constraints.
4. Top-level USB layout.
5. Launcher metadata file names and formats.
6. Existing emulator integration examples.
7. Script conventions, shebangs, runtime dependencies, and environment variables.
8. Expected executable permissions and filesystem requirements.
9. USB mount paths at runtime.
10. Input handling, SDL/evdev mapping, hotkeys, and controller configuration.
11. Save-data and configuration persistence locations.
12. Exit/restart behavior expected by the launcher.
13. Any checksums, signing, or package validation requirements.

## Integration questions

| Question | Why it matters |
|---|---|
| Does Pandory explicitly support THEA1200? | Determines whether it is relevant or only background research. |
| Does Pandory provide a generic USB app launcher? | Determines whether Retrobro C64 can be independent from internal storage. |
| Does it include RetroArch/libretro? | Affects VICE libretro feasibility. |
| Does it support standalone native binaries? | Affects standalone VICE feasibility. |
| Does it provide input remapping? | Affects C64 keyboard/joystick strategy. |
| Does it control exit-to-menu behavior? | Affects wrapper and product reliability. |

## Safe inspection approach

- Store original archives in `RETROBRO-C64/Reference/` unchanged.
- Record filename, size, checksum, provenance, and version.
- Extract only a copy into a working area under `RETROBRO-C64/Development/`.
- Inspect text files and metadata with read-only tools.
- Use archive listing and file-identification tools when needed; do not execute supplied binaries or scripts.
- Promote only verified THEA1200-relevant findings into USB or installer design.


## Follow-up availability check - Pandory1200

A later request stated that `Reference/Pandory1200` had been downloaded and extracted. In this VM and branch, safe inspection could not locate that directory or any `Pandory1200`, `Pandory500`, or THEA1200 reference tree:

- Checked `RETROBRO-C64/Reference/` with normal file listing tools: only `.gitkeep` was present.
- Checked ignored/untracked files under `RETROBRO-C64/Reference/`: only `.gitkeep` was present.
- Fetched `origin/cursor/retrobro-c64-research-c39b` and `origin/main`; no reference files appeared.
- Searched `/agent/repos` for `Pandory1200`, `Pandory500`, `Reference`, and `THEA1200` reference paths; no extracted package was found.

Because the reference files are not present here, no Pandory1200 architecture, filesystem image, RetroArch packaging, keyboard, controller, graphics/audio, USB mount, or return-to-environment behavior has been inspected or verified.

Second recheck after a follow-up stated the exact path `RETROBRO-C64/Reference/Pandory1200/`:

- Direct lookup of `/agent/repos/Test/RETROBRO-C64/Reference/Pandory1200` reported that the path does not exist.
- Ignored-file listing of `RETROBRO-C64/Reference/` still showed only `.gitkeep`.
- Case-insensitive nearby searches for `Pandory1200` / `pandory1200` under `/agent/repos/Test` and `/agent/repos` found no files.
- Project and user stores were also checked for `Pandory1200`; no matching files were found.
- Fetched the PR branch and `main` again; `RETROBRO-C64/Reference/` still contained only `.gitkeep`.

The requested direct file-evidence analysis therefore remains blocked in this VM.

## Current conclusion

Pandory may become useful if THEA1200 support is proven, but it cannot currently be used as a foundation for Retrobro C64 design. The immediate blockers are access to the stated `Reference/Pandory1200` tree in this checkout and a verified THEA1200 USB launch method.
