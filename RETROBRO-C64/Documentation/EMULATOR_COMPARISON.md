# C64 Emulator Comparison for Retrobro C64

## Scope

This document re-evaluates standalone VICE `x64`/`x64sc` versus VICE libretro for a USB-first THEA1200 product. No emulator binaries or target runtime references are present locally, so this is a decision framework rather than a compatibility result.

## Verified local evidence

- No C64 emulator binary, source tree, package archive, configuration file, VICE keymap, RetroArch package, libretro core, or license file was present before this documentation work.
- The uploaded HDF stubs identify launch modes `vice-x64`, `vice-x64sc`, and `retroarch`, all depending on the missing `Pandory/.fs/pandory.sqxz` runtime.
- No VICE binary, RetroArch binary, libretro core, VICE keymap, or runtime filesystem is inspectable until that SquashFS image is supplied.

## Unknowns that control emulator choice

| Unknown | Impact |
|---|---|
| THEA1200 CPU/ABI/libc | Determines whether any prebuilt standalone or libretro binary can run. |
| Available graphics/audio/input APIs | Determines standalone VICE backend viability. |
| Proven USB launch method | HDF bootstrap is file-evidenced; hardware UI selection and session return still need proof. |
| Presence of RetroArch/libretro runtime | `retroarch` mode exists; runtime contents are missing. |
| Keyboard event fidelity | Determines whether symbolic or positional mapping can support C64 specials. |
| License/redistribution constraints | Determines what can ship in a USB product. |

## Standalone VICE `x64` / `x64sc`

Potential advantages:

- Direct access to VICE configuration, keymaps, model settings, drive settings, and command-line options.
- Better fit for a dedicated C64 product if native execution and dependencies are available.
- Easier to reason about C64-specific features such as keyboard mapping, true drive emulation, monitor/debug settings, and per-title arguments.
- Can keep configuration and saves in product-controlled USB paths if command-line options support it.

Risks and validation needs:

- Requires a THEA1200-compatible executable and libraries.
- May need SDL or another backend not present on the target.
- `x64sc` may be more accurate but heavier; `x64` or faster variants may be needed if hardware is constrained.
- Exit-to-launcher behavior must be verified.
- Keyboard mapping file syntax and supported options depend on the selected VICE build.

## VICE libretro core

Potential advantages:

- If THEA1200 already has a verified RetroArch/libretro launch path, libretro may reduce product integration work.
- Unified controller mapping, hotkeys, overlays, and save paths may already exist.
- A USB product might package content/playlists/config around an existing runtime if licensing and support allow it.

Risks and validation needs:

- Requires RetroArch or a compatible libretro frontend on THEA1200; this is not locally verified.
- Keyboard-heavy C64 use can be awkward through gamepad-oriented frontend abstractions.
- C64 special keys, positional mapping, and matrix-sensitive behavior may be harder to expose cleanly.
- Per-title disk/tape workflows, virtual keyboard, and port swapping depend on core/front-end option support.
- Product behavior may depend on frontend global settings outside Retrobro control.

## Standalone vs libretro decision table

| Product need | Standalone VICE tendency | VICE libretro tendency |
|---|---|---|
| USB-independent dedicated C64 package | Strong if native launch is proven | Strong only if RetroArch launch is already proven. |
| Precise keyboard mapping | Usually better control | Possible, but frontend abstractions may limit usability. |
| Gamepad-only casual use | Good with configuration | Often convenient if frontend already maps controllers. |
| Launcher simplicity | Depends on executable/wrapper support | Good if frontend is already integrated. |
| Dependency control | Product must supply/verify deps | Frontend supplies some deps if present. |
| Per-game config | Direct CLI/config options | Core options/playlists/remaps; frontend-dependent. |
| Exit behavior | Must be implemented/tested | May already be handled by frontend. |

## Current recommendation

Use the file-evidenced standalone VICE HDF entries as the first hardware-test path, while keeping VICE libretro as a secondary path until the runtime proves RetroArch/core availability.

After launch proof:

1. Test standalone VICE first if THEA1200 can run native binaries from USB with required libraries.
2. Test VICE libretro first only if a THEA1200-supported RetroArch/libretro runtime is already proven.
3. Choose the path that gives reliable keyboard mapping, joystick port control, save persistence, clean exit, and acceptable performance.

## Minimal emulator evaluation checklist

- [ ] Confirm binary architecture and dynamic dependencies.
- [ ] Confirm license and redistribution constraints.
- [ ] Launch to C64 BASIC from USB.
- [ ] Redirect configuration and saves to USB.
- [ ] Validate symbolic and/or positional keyboard mapping.
- [ ] Validate `RUN/STOP`, `RESTORE`, Commodore, SHIFT LOCK behavior, and function keys.
- [ ] Validate joystick port 1/2 selection.
- [ ] Load legal `.prg` and `.d64` test media.
- [ ] Exit cleanly to launcher.
- [ ] Reboot and confirm persistence.

## Current conclusion

Standalone VICE is likely the better dedicated-product fit if native USB execution is proven. VICE libretro is attractive only if THEA1200 already has a proven RetroArch/libretro launch environment. Both remain unverified until reference materials and hardware tests exist.


## Pandory1200 VICE entry evidence — 30 December 2026

The uploaded HDF launcher files provide a concrete new lead. Read-only extraction of embedded text (no HDF was mounted or executed) shows:
- `Start VICE (C64).hdf` selects `vice-x64`.
- `Start VICE (C64 Accurate).hdf` selects `vice-x64sc`.
- Both request the shared `Pandory/.fs/pandory.sqxz` runtime through the `PANDORY-HDF-MODE-1` loader.
- Separate HDF entries select `retroarch`, `desktop`, and `terminal`.

This makes the supplied standalone VICE launch entries the best first hardware test. It is stronger evidence than the earlier generic VICE-versus-libretro decision framework, but it does not prove that the VICE executables or dependencies are present until `pandory.sqxz` is inspected. The runtime is absent from the current upload.

The `.cfg` files are all byte-identical Amiberry/UAE settings, not VICE configuration files. The SDL GameControllerDB is gamepad mapping data, not a keyboard map. Do not use either as a substitute for capturing THEA1200 physical keyboard events.
