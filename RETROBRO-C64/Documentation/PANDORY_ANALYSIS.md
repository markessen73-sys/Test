# Pandory Analysis for Retrobro C64

## Scope

This document evaluates Pandory only as a possible external launcher/reference path. It does not assume Pandory supports THEA1200 or that THEA1200 shares hardware, firmware, or launcher behavior with Pandory-supported devices.

## Verified local evidence

- No Pandory archive, extracted package, launcher binary, config file, README, or script is visible in this checkout.
- No extracted `Pandory1200` or `Pandory500` package is visible in the project tree or under `RETROBRO-C64/Reference/`.
- The only current filename match for `Pandory` in this checkout is this documentation file.
- The only content matches for `Pandory` are in project documentation under `RETROBRO-C64/Documentation/`.
- No command-line entrypoints, executable formats, folder names, metadata fields, supported-device list, USB image layout, RetroArch package, input configuration, graphics/audio integration, USB mount behavior, or return-to-menu behavior have been locally verified from Pandory files.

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

A later request asked for inspection of extracted Pandory1200 files without assuming a fixed location, including project-directory and `Reference` searches. In this VM and branch, safe inspection could not locate any extracted Pandory1200 or Pandory500 tree.

Directories inspected:

| Directory | Result |
|---|---|
| `/workspace` | Searched the current project checkout for filenames and content matching `Pandory`, `pandory`, `PANDORY`, `Pandory1200`, and `Pandory500`. No extracted package, archive, launcher, script, config, binary, USB image, or reference tree was found. |
| `/workspace/RETROBRO-C64` | Contains only the project skeleton: `Development`, `Documentation`, `Reference`, `Testing`, and `USB_Build`. No Pandory package is present. |
| `/workspace/RETROBRO-C64/Reference` | Contains only `/workspace/RETROBRO-C64/Reference/.gitkeep`. There are no Reference subdirectories to inspect, including no `Pandory1200` or `Pandory500` subdirectory. |
| `/workspace/RETROBRO-C64/Development` | No Pandory working copy or derived inspection files are present. |
| `/workspace/RETROBRO-C64/USB_Build` | No Pandory USB layout, staged launcher, RetroArch package, or emulator payload is present. |
| `/workspace/RETROBRO-C64/Testing` | No hardware logs, screenshots, input captures, or launch-test artifacts are present. |
| `/workspace/RETROBRO-C64/Documentation` | Contains project Markdown notes only; these are not Pandory source/reference files. |

Additional checks:

- Checked tracked files on the active PR branch and found only `/workspace/RETROBRO-C64/Reference/.gitkeep` under `Reference`.
- Checked ignored and untracked files with `git status --ignored --untracked-files=all`; no hidden Pandory package or ignored Reference content was reported.
- Fetched and inspected the existing PR branch `origin/cursor/retrobro-c64-research-c39b`; no `Pandory1200`, `Pandory500`, or extracted Reference tree appeared.
- No unknown binaries or scripts were executed, and no files under `RETROBRO-C64/Reference/` were modified.

## Requested evidence matrix

Because the extracted files are not present here, the requested file-evidence analysis remains blocked:

| Topic | File evidence available in this checkout | Current finding |
|---|---|---|
| Working USB-based Linux application launch mechanism | None | Not established. No launcher manifest, startup script, native executable convention, package metadata, or device support file is available to inspect. |
| Adaptability for Retrobro C64 | None | Not established. There is no proven THEA1200/Pandory1200 launch path to adapt for VICE, libretro, or a wrapper. |
| USB Linux environment | None | Not established. No root filesystem, `/etc`, init scripts, BusyBox/userspace files, mount scripts, kernel modules, or runtime logs are visible. |
| RetroArch packaging | None | Not established. No RetroArch binary, libretro core, config, assets, playlists, shader layout, or core info files are visible. |
| Keyboard input | None | Not established. No SDL, evdev, RetroArch input, VICE keymap, or THEA1200 physical-key mapping files are visible. |
| Controller input | None | Not established. No gamepad autoconfig, udev rules, SDL mappings, or launcher hotkey configuration is visible. |
| Graphics access | None | Not established. No display backend configuration, DRM/fbdev/SDL/OpenGL/Vulkan files, or runtime logs are visible. |
| Audio access | None | Not established. No ALSA/PulseAudio/SDL audio configuration or device logs are visible. |
| USB mounting | None | Not established. No mount scripts, volume-label requirements, filesystem requirements, udev rules, or observed mount paths are visible. |
| Return to original environment | None | Not established. No exit scripts, launcher restart hooks, menu integration, watchdog behavior, or recovery procedure is visible. |
| Pandory500 comparison | None | Not possible. No Pandory500 files are present to compare packaging, launch method, input, graphics/audio, USB mount, or return behavior. |

Missing items required for a real Pandory1200 assessment:

1. The extracted `Pandory1200` package or archive in the checkout, preferably under `RETROBRO-C64/Reference/` unchanged.
2. File listing, sizes, and checksums for the supplied package.
3. Any Pandory1200 README, install notes, compatibility list, or supported-device declaration.
4. Any launcher metadata, scripts, or config files that describe USB discovery and app launch.
5. Any runtime logs or hardware observations from THEA1200 boot/launch/exit testing.

## Current conclusion

Pandory may become useful if THEA1200 support is proven, but it cannot currently be used as a foundation for Retrobro C64 design from this checkout. The immediate blocker is access to the stated extracted Pandory1200 files; without them, no USB Linux launch mechanism, RetroArch packaging model, input stack, graphics/audio path, USB mount behavior, return-to-environment path, or Pandory500 comparison can be verified.
