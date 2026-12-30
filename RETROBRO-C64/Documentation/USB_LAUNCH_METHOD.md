# USB Launch Method Research

## Scope

This document defines the USB launch research needed for Retrobro C64 on THEA1200. It does not specify a final installer or claim a verified launch path.

## Verified local evidence

- No existing USB build, THEA1200 USB package, Pandory USB layout, launcher manifest, or executable payload was present before this documentation work.
- `RETROBRO-C64/USB_Build/` exists as a staging location for future rebuildable USB content.
- No final installer has been built.
- No reference package is visible or inspectable locally. A later request stated `Reference/Pandory1200` was extracted, but this VM still shows only `.gitkeep` under `RETROBRO-C64/Reference/`.

## Corrected position: USB independence first

The product goal should be USB independence: Retrobro C64 should run from removable USB media without requiring destructive modifications to THEA1200 internal storage. However, the exact mechanism is unknown. A proven THEA1200 launch method is a prerequisite for installer design.

## Unknowns to resolve before packaging

| Topic | Current status | Required evidence |
|---|---:|---|
| USB filesystem | Unknown | THEA1200 docs or hardware test. |
| Volume label / partition rules | Unknown | THEA1200 docs or hardware test. |
| Mount path | Unknown | Runtime observation or launcher docs. |
| Entry discovery | Unknown | Launcher manifest/folder convention evidence. |
| Native executable support | Unknown | Safe proof-of-launch test. |
| Script support | Unknown | Verified shell/runtime behavior. |
| Executable permissions | Unknown | Filesystem and launcher behavior test. |
| Write persistence | Unknown | Save/config write and reboot test. |

## Proposed research-only staged layout

This is a project workspace convention, not a verified THEA1200 USB format:

```text
RETROBRO-C64/USB_Build/
  retrobro-c64/
    launcher/          # Placeholder for verified metadata once known
    emulator/          # Placeholder for selected target-compatible emulator
    config/            # Placeholder for emulator/input config
    games/             # Placeholder for user-supplied legal C64 content
    saves/             # Placeholder for writable save/snapshot testing
    logs/              # Placeholder for optional bounded diagnostic logs
```

If THEA1200 or a supported launcher requires different paths, those verified paths should replace this proposal.

## Launch proof sequence

1. Identify the documented or observed way THEA1200 loads external USB content.
2. Prepare a minimal non-destructive USB test using only known-safe, auditable content.
3. Prove launch and return/exit behavior before introducing emulator complexity.
4. Document exact filesystem, folder, metadata, permission, and path requirements.
5. Only after launch proof, evaluate standalone VICE and VICE libretro packaging.
6. Only after emulator and input proof, design an installer or user-facing package.

## Wrapper requirements after launch proof

A future wrapper, if the launch method supports one, should:

- Resolve paths from the actual USB mount point.
- Keep reference files immutable.
- Redirect emulator config and saves to writable USB folders.
- Avoid destructive filesystem operations.
- Fail clearly when emulator, media, config, or runtime dependencies are missing.
- Avoid long-running log growth.
- Exit predictably back to the launcher or document recovery behavior.

## Blockers

- No verified THEA1200 USB launch method; `Reference/Pandory1200` is not available in this checkout to inspect for one.
- No THEA1200-specific reference package or hardware logs.
- No target-compatible emulator binary/source selected.
- No captured keyboard/controller event data.

## Current conclusion

USB staging can be organized in the repository, but product packaging must wait. A proven THEA1200 USB launch method is the gating item before installer design.
