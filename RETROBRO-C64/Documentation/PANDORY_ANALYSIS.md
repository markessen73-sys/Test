# Pandory Analysis for Retrobro C64

## Scope

This document analyzes how Pandory could support a Retrobro C64 USB package for THEA1200-class hardware. It is based on safe local repository inspection plus assumptions that must be checked against a real Pandory package.

## Verified local evidence

- No Pandory archive, extracted package, launcher binary, config file, README, or script was present in the checkout before this documentation was created.
- No local files matched the search term `Pandory` before this documentation was created.
- Because no Pandory package is present, no command-line entrypoints, executable formats, folder names, or metadata fields have been locally verified.

## Assumptions to validate

- Pandory provides a USB-based launch layer for THEA500 Mini-family devices.
- Pandory can expose external software or emulator entries through menu metadata, scripts, or a known folder convention.
- The target environment can execute ARM/Linux binaries from USB or from a copied runtime area.
- Exit-to-menu and controller handoff require Pandory-specific wrapper behavior.

## Information needed from the reference package

When a Pandory package is supplied, inspect without executing unknown binaries:

1. Top-level folder layout.
2. Launcher metadata file names and formats.
3. Existing emulator integration examples.
4. Script conventions, shebangs, and environment variables.
5. Expected executable permissions.
6. Paths mounted from USB at runtime.
7. Controller input handling or SDL configuration.
8. Save-data and configuration persistence locations.
9. Exit/restart behavior expected by the launcher.
10. Any checksums, signing, or package validation requirements.

## Likely integration points

| Area | What to verify | Why it matters |
|---|---|---|
| USB root layout | Required directory names and entry discovery rules | Determines where Retrobro C64 files must live. |
| Metadata format | Title, artwork, platform, executable, args | Determines how C64 entries appear in menus. |
| Wrapper scripts | Environment setup, emulator launch, cleanup | Needed for reliable start and exit behavior. |
| Controller config | SDL/Input mappings, keyboard injection | Determines whether THEA1200 input is usable. |
| Save paths | Config, NVRAM, disks, snapshots | Prevents data loss and read-only failures. |
| Runtime libraries | Bundled `.so` files or system libraries | Determines emulator binary compatibility. |

## Safe inspection approach

- Store original archives in `RETROBRO-C64/Reference/` unchanged.
- Record filename, size, and checksum before extraction.
- Extract copies into a working folder under `RETROBRO-C64/Development/`.
- Inspect text files with read-only tools.
- Use `file`, checksums, and archive listing tools only when needed; do not execute package binaries or scripts.
- Document every verified path and launcher convention before producing USB build content.

## Open questions

- Does Pandory officially support THEA1200, or only THEA500 Mini / related devices?
- Does it already include a C64 emulator, or must Retrobro provide one?
- Are launcher entries generated dynamically, manually declared, or discovered by folder structure?
- Does the launcher support per-game arguments, disk swapping, and virtual keyboard overlays?
- Does Pandory require FAT32, exFAT, specific labels, or partition layout on USB media?

## Current conclusion

Pandory is a plausible launch layer for a Retrobro C64 package, but no Pandory-specific behavior is verified from local evidence yet. The project is blocked on receiving a Pandory reference package or documentation before any USB launch method can be finalized.
