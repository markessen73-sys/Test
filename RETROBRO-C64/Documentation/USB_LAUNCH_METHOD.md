# USB Launch Method Research

## Scope and current evidence

This document is research only. It does not define a final installer, and no unknown executable or script has been run.

The repository's `RETROBRO-C64/Reference/` folder still contains only `.gitkeep` on PR #31 and on the default branch. The requested Pandory1200/Pandory500 reference package is not present in the checked repository.

## Product requirement

Retrobro C64 should be delivered as a self-contained removable USB product. Ideally:
- Insert the USB and start the C64 experience using a supported THEA1200 UI mechanism.
- Keep emulator, configuration, games supplied by the user, saves, and logs on USB where the platform permits.
- Avoid permanent changes to internal console storage or firmware.
- On exit/removal, leave the original console environment intact.

This is a product requirement, not a verified current capability.

## Evidence from public THEA1200/Pandory1200 add-on documentation

Inspected public documentation from:
- `miklesz/Pandory1200-AutoNet` at commit `979e1f56901d41453f81d5ab4ef3c763f5c176d0`.
- `miklesz/Pandory1200-WiFiStatus` at commit `def3991edd8b6a4dd2841242b2e6f87769d6cc1a`.

The documented add-ons:
- Store their installation files on the THEA1200 USB drive.
- Replace selected files at the USB root and `Pandory/.fs/pandory.sqxz`.
- Use host-side preparation tools and local working copies.
- Describe Linux helper processes in the Pandory Services environment.
- Describe AmigaOS startup/menu interactions, including the stock RGL Options menu and a Start Workbench action.

This supports the possibility of USB-resident extensions. It does **not** show a generic documented menu entry format for launching an arbitrary Linux GUI application from USB. It also does not prove RetroArch exists on the target.

## USB launch questions that remain unanswered

| Topic | Current evidence | Required proof |
|---|---|---|
| Supported volume/filesystem | Examples refer to a USB stick, root files and hidden folders. | THEA1200 official docs or a controlled hardware test of filesystem/partition requirements. |
| Runtime mount path | A community guide references `/mnt/Pandory/`. | Confirm path, case, timing and permissions on the intended firmware. |
| Stock UI discovery | Examples use the device's stock menu and Pandory Services. | Identify the supported menu entry/manifest/application integration mechanism. |
| Linux process launch | Background helpers are described. | Demonstrate a benign test process launched intentionally from the stock UI. |
| Full-screen graphics | No full-screen Linux app backend established. | Identify running display session, SDL/DRM/fbdev/OpenGL availability and handoff. |
| Audio | No emulator audio path established. | Identify audio stack/device and validate an application test tone. |
| Input | Menu key events are described; Linux keyboard events are not. | Capture actual keyboard/controller events from the target application context. |
| Exit/recovery | AutoNet documents return to Workbench via stock options flow. | Prove clean app exit and return to the original UI without restart loops or persistent changes. |
| USB writes | Add-ons persist files on USB. | Prove writable paths and persistence for configs/saves; test safe removal and power interruption. |

## Candidate launch approaches (not yet proven)

1. **Existing stock menu integration**: preferred if THEA1200 provides a supported registration format or external-app mechanism.
2. **Pandory Services handoff**: potentially useful if maintainers document a supported app-launch interface. The existence of Linux helper tasks alone is insufficient.
3. **AmigaOS-side launcher calling a Linux helper**: only if the platform provides a documented, stable handoff mechanism to a user process and a reliable return path.
4. **Standalone Linux boot or replacement environment**: contrary to the desired no-permanent-modification experience unless it can be proven entirely USB-resident and safely reversible; not the first choice.

Do not choose among these until the package/launcher contract is inspected or confirmed by reliable THEA1200-specific documentation.

## Required proof sequence

1. Obtain the full Pandory1200 reference package and any official/maintainer launcher notes. Keep originals unchanged.
2. Inventory files, versions, checksums, file types and licences.
3. Identify the actual THEA1200 menu/launcher integration mechanism from source files or authoritative documentation.
4. Establish Linux runtime details: CPU/ABI, kernel/userspace, display/audio/input APIs, filesystem and mount behavior.
5. Design a benign proof-of-launch payload that performs no persistent changes.
6. Verify launch from USB, full-screen display access, input/audio, clean exit and return to the stock UI.
7. Only then compare standalone VICE against VICE libretro and stage a USB prototype.
8. Validate config/save persistence, safe removal and reboot behavior on physical hardware.

## Proposed project staging layout

This is an internal workspace convention only, not a known THEA1200 USB format:

```
RETROBRO-C64/
  Reference/       # Immutable source packages and manuals
  Development/     # Derived notes, test wrappers and configuration drafts
  USB_Build/       # Reproducible staged content after launch proof
  Testing/         # Logs and hardware test evidence
  Documentation/   # Research and release documentation
```

## Safety and product constraints

- Do not execute unknown reference binaries or scripts during file review.
- Do not modify original files under `Reference/`.
- Do not patch a Pandory system image or internal storage as part of initial feasibility research.
- Keep configuration, saves and logs on USB only after writable mount paths are verified.
- Avoid dependence on SSH/root access for the consumer product.
- Do not bundle copyrighted Kickstart ROMs, C64 ROMs, or game images without distribution rights.
- Treat any firmware update or system-image modification as a separate, explicit risk decision.

## Current conclusion

USB-resident customisation is supported by published Pandory1200 add-on examples, but a supported generic USB application-launch mechanism and clean exit path have not been established. A proven external-application launch and return path is the gate before emulator selection, packaging, or installer work.
