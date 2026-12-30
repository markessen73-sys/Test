# USB Launch Method Research

## Scope

This document proposes a safe USB launch strategy for Retrobro C64 on THEA1200 while clearly separating confirmed local facts from assumptions.

## Verified local evidence

- No existing USB build, THEA1200 USB package, Pandory USB layout, or launcher manifest was present in the checkout before this documentation was created.
- `RETROBRO-C64/USB_Build/` has been created as the staging location for future USB content.
- No final installer has been built in this milestone.

## Assumptions to validate

- The target launcher can discover and run software from USB media.
- A removable USB package is preferred over modifying internal storage.
- The USB device must use a target-supported filesystem such as FAT32 or exFAT.
- A launcher entry can call a wrapper script or executable with emulator arguments.

## Proposed staged layout

The following is a working proposal, not a verified THEA1200/Pandory requirement:

```text
RETROBRO-C64/USB_Build/
  retrobro-c64/
    launcher/          # Metadata/artwork once launcher format is known
    emulator/          # Target-compatible emulator binary and runtime deps
    config/            # Emulator and input configuration
    games/             # User-supplied legal C64 content
    saves/             # Writable save/snapshot area
    logs/              # Optional diagnostic logs during testing
```

If Pandory specifies different names or hierarchy, its verified convention should replace this proposal.

## Launch flow hypothesis

1. THEA1200 mounts the USB device.
2. Pandory or the stock launcher discovers a Retrobro C64 entry.
3. Launcher invokes a wrapper with a known working directory.
4. Wrapper sets emulator config path, save path, video mode, audio backend, and input map.
5. Wrapper starts the emulator with a selected disk/tape/cartridge image.
6. Emulator exits, wrapper performs cleanup if needed, and control returns to launcher.

## Wrapper requirements

A future wrapper should be minimal and auditable:

- Use absolute paths derived from the mounted USB path where possible.
- Avoid modifying `Reference/` files.
- Keep logs optional and bounded in size.
- Fail visibly if emulator binary, config, or game image is missing.
- Preserve save data in a dedicated writable folder.
- Avoid destructive filesystem operations.

## USB media preparation checklist

To be completed after reference-package verification:

- [ ] Confirm supported filesystem and partition table.
- [ ] Confirm whether volume label matters.
- [ ] Confirm root folder names.
- [ ] Confirm launcher metadata requirements.
- [ ] Confirm executable permission preservation requirements.
- [ ] Confirm whether symlinks are supported.
- [ ] Confirm maximum path length and character constraints.
- [ ] Confirm write permissions for saves/configuration.

## Blockers

- Missing Pandory package or official USB layout documentation.
- Missing THEA1200-specific USB behavior evidence.
- Missing target-compatible emulator binary.
- Missing test hardware or captured logs.

## Current conclusion

The USB launch method should remain a documented hypothesis until Pandory/THEA1200 reference material is supplied. `USB_Build/` is ready as a staging area, but it intentionally contains no final installer or executable payload in this milestone.
