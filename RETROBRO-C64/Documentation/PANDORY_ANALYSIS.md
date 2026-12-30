# Pandory Analysis for Retrobro C64

## Scope and evidence status

This document distinguishes (A) the partial Pandory1200 reference upload on `origin/main` at `Retrobro-C64/Reference/Pandory1200/`, (B) this PR branch's documentation path `RETROBRO-C64/`, and (C) independently published THEA1200/Pandory1200 background material. The uploaded path uses different case from the project docs path. The required `Pandory/.fs/pandory.sqxz` runtime and any Pandory500 comparison package remain absent.

## Repository check (30 December 2026)

Inspected:
- Repository: `markessen73-sys/Test`
- PR branch: `cursor/retrobro-c64-research-c39b`
- Default branch: `main`
- All branches returned by GitHub for this repository
- Other repository visible to the connected account: `markessen73-sys/New`

Findings:
- `RETROBRO-C64/Reference/` contains only `.gitkeep` on the PR branch.
- `origin/main` contains `Retrobro-C64/Reference/Pandory1200/`, a mixed-case path distinct from `RETROBRO-C64` on Linux.
- The uploaded tree contains 37 HDF launcher files, 37 identical CFG files, `README-pandory1200.txt`, `gamecontrollerdb.txt`, `Pandory/pandorythumbs.txt`, and `Pandory/timezone`.
- The uploaded tree does not contain `Pandory/.fs/` or `Pandory/.fs/pandory.sqxz`.
- No Pandory500 comparison package appears in the inspected repository tree.
- `markessen73-sys/New` is empty.
- No uploaded reference files have been moved, renamed, mounted, executed, or modified during this research.

## Independently published THEA1200 / Pandory1200 material inspected

These are public upstream projects, not user-uploaded reference files:

- `miklesz/Pandory1200-AutoNet` README, commit `979e1f56901d41453f81d5ab4ef3c763f5c176d0`.
- `miklesz/Pandory1200-AutoNet` `patch.py`, same commit.
- `miklesz/Pandory1200-WiFiStatus` README, commit `def3991edd8b6a4dd2841242b2e6f87769d6cc1a`.
- `RetroIsTheNewBlack/thea1200` network/SSH guide, commit `11de0a690e274902c37f9223c81e6cb978ddbf20`.

### Findings from AutoNet README

The README describes an unofficial add-on for Pandory1200 1.0 that lives on the USB stick and claims to leave console firmware untouched. It describes:
1. An AmigaOS startup script running before the desktop.
2. Starting Pandory Services when no IPv4 route is available.
3. Returning through the stock RGL Options menu and selecting Start Workbench.
4. Host-side preparation using copies of USB system files, Amiberry, Python, 7-Zip, and a user-supplied A1200 Kickstart ROM.
5. Replacing `Pandory/.fs/pandory.sqxz` and selected files at the USB root.
6. Linux host preparation support as experimental in that project's own documentation.
7. A physical THEA1200 prototype test, while explicitly warning that a fresh RC2 installation still needs an end-to-end hardware test.

This is evidence of a USB-resident modification/add-on workflow and an AmigaOS-to-Pandory-services interaction. It is **not** evidence of a generic arbitrary-Linux-app launcher contract.

### Findings from WiFiStatus README

The README describes a compiled 68020 Amiga-side status program and a Linux helper that queries Pandory's `wpa_cli` for `wlan0` state/RSSI. The two components exchange files in a folder on the USB stick. Its installation process again prepares local copies, writes selected files to the USB root, and updates `Pandory/.fs/pandory.sqxz`.

This demonstrates at least one documented example of an AmigaOS/Linux helper pair cooperating through USB-resident files. It does not show that a general-purpose Linux GUI application can be registered in the stock menu or launched as a normal external application.

### Findings from THEA1200 network/SSH guide

The guide describes:
- A USB Ethernet adapter using a Realtek RTL8153 chipset.
- Selecting “Activate Pandory Services” in the THEA1200 menu.
- A Linux kernel module/service path and DHCP network setup.
- SSH access as root in the described setup.
- Persistent configuration files under `/mnt/Pandory/.user/`.

Treat these as guide-specific observations, not universal guarantees for every THEA1200 firmware or Pandory version. Root SSH is a security-sensitive configuration and is not a product dependency to assume.

## Requested technology evidence matrix

| Topic | Available evidence | What remains unproven |
|---|---|---|
| USB-resident operation | Add-on guides place files on the USB stick and modify selected root/Pandory paths. | Exact full USB layout, all filesystem requirements, and whether every THEA1200 version behaves the same. |
| Linux environment | Pandory Services and Linux helpers are described; `wpa_cli`, BusyBox shell, and Linux networking are referenced. | Full OS image, CPU ABI, libc, kernel version, userspace packages, graphical session, runtime library inventory. |
| Linux application launch | Linux background helpers are described. | A supported generic application registration/launch API or direct arbitrary GUI app launch path from USB. |
| RetroArch | No inspected source demonstrated RetroArch bundled or supported. | Presence/version of RetroArch, libretro ABI, core loading paths, config and asset paths. |
| Keyboard | AutoNet describes simulated and actual menu keyboard interactions; stock options menu receives key events. | THEA1200 Linux evdev/SDL event codes, keymap files, focus handling, key capture and C64 key mapping. |
| Controller | No concrete controller mapping evidence in these guides. | Device enumeration, SDL/evdev mappings, joystick port assignment and menu hotkeys. |
| Graphics | WiFiStatus describes a 68020 Amiga-side window over Workbench title bar. | Linux display session/backend, framebuffer/DRM/OpenGL/SDL availability for a full-screen emulator. |
| Audio | No relevant audio evidence in the inspected guides. | Audio devices, ALSA/OSS/PulseAudio/SDL backend, latency and mixer controls. |
| USB mount/write | Examples use USB root and `Pandory/.fs/`; helpers communicate via USB folders. | Mount paths at Linux runtime, permissions, FAT/exFAT/ext support, symlink/exec-bit behavior, write persistence. |
| Return to original UI | AutoNet explicitly uses the stock RGL Options menu / Start Workbench sequence. | A supported clean exit from an arbitrary Linux GUI app back to the menu; process supervision and recovery. |
| Pandory500 comparison | No Pandory500 files or technical source package inspected in this task. | All platform-level comparisons. Do not infer A500 Mini behavior transfers to THEA1200. |

## Implications for Retrobro C64

1. The documented add-ons make a USB-resident, firmware-preserving approach credible as a design direction, but do not yet supply a proven C64 application launch mechanism.
2. The most important next evidence is the full Pandory1200 package or a maintainer-supported description of its application launcher and process handoff.
3. Do not begin with a full-screen RetroArch assumption. First determine whether the stock UI can launch an external Linux process and how that process should exit.
4. A minimal Linux helper already running within Pandory is not equivalent to a user-launched emulator.
5. Keep any test application and all writable settings/saves on USB only after mount, permissions, and persistence are demonstrated on hardware.
6. Treat SSH access as an optional development diagnostic only, not a required consumer-facing feature.

## Safe inspection rules

- Keep original reference files and archives immutable under `RETROBRO-C64/Reference/`.
- Record source URL, version/commit, filename, size, SHA-256, and licence/provenance.
- Work on copies under `Development/`.
- Inspect archive listings, scripts, text, executable metadata and binary formats without executing unknown files.
- Do not patch Pandory system images or write to a physical THEA1200 USB stick as part of this research milestone.
- Do not redistribute ROMs, Kickstart images, disk images, or proprietary system files.

## Current conclusion

The uploaded HDF stubs provide direct file evidence of a THEA1200/Pandory1200 USB launcher bootstrap and named launch modes for `vice-x64`, `vice-x64sc`, `retroarch`, `desktop`, and `terminal`. The missing `Pandory/.fs/pandory.sqxz` runtime remains the gating item for confirming actual VICE/RetroArch binaries, keyboard/controller handling, graphics/audio access and return-to-environment behavior. Pandory500 comparison remains unavailable.


## Pandory1200 reference upload inspection — 30 December 2026

The reference files have now been uploaded to the repository's `main` branch in `Retrobro-C64/Reference/Pandory1200/` by commit `d059a9b34b58c4891213968f2f7fda312f352d2a`. This uses mixed-case `Retrobro-C64`, whereas the project documentation folder is `RETROBRO-C64`. Paths are case-sensitive on Linux. The original uploaded reference files have not been moved, renamed, modified, or executed.

### Inventory

- 37 HDF launcher disks, each 131,072 bytes (128 KiB).
- 37 CFG files, each 3,033 bytes. All 37 have the same Git blob SHA and therefore identical contents.
- `README-pandory1200.txt` (1,376 bytes).
- `gamecontrollerdb.txt` (615,267 bytes; 2,307 non-empty lines, SDL GameControllerDB 2.0.16 format).
- `Pandory/pandorythumbs.txt` (4,907,613 bytes).
- `Pandory/timezone` (14 bytes; contains `Europe/Berlin`).

There is no `Pandory/.fs/` directory or `pandory.sqxz` file in this upload.

### Launcher HDF inspection (read-only)

The HDF files were inspected by decoding their bytes and extracting embedded printable strings; no disk image was mounted and no program or script was executed. The C64-related HDFs contain an embedded BusyBox shell launcher and a `Startup-Sequence` reference to `C:host-rum-busybox` / `Pandory-Mode`.

Observed mode descriptors:

| HDF entry | Mode | Runtime |
|---|---|---|
| `Start VICE (C64).hdf` | `vice-x64` | `pandory.sqxz` |
| `Start VICE (C64 Accurate).hdf` | `vice-x64sc` | `pandory.sqxz` |
| `Pandory (Retroarch).hdf` | `retroarch` | `pandory.sqxz` |
| `Pandory Desktop (Linux).hdf` | `desktop` | `pandory.sqxz` |
| `Start Terminal (Linux).hdf` | `terminal` | `pandory.sqxz` |

`Activate Pandory Services.hdf` embeds `PANDORY_LAUNCH=services-only` in its launcher script rather than the same final-sector mode descriptor used by the app HDFs.

The embedded launcher:
1. Logs to `/tmp/Pandory-loader.log` and installs an exit cleanup trap.
2. Searches `/tmp/mnt/usb1`, `/tmp/mnt/usb0`, `/tmp/mnt/usb2`, and `/run/media/usb` for its matching HDF under `Pandory/`.
3. Reads a mode descriptor from sector 255 of the HDF and checks the `PANDORY-HDF-MODE-1` signature.
4. Checks that `Pandory/.fs/$runtime` exists and accepts `pandory.sqxz` or a `pandory-*.sqxz` runtime name.
5. Uses `losetup -r` and mounts the SquashFS runtime read-only.
6. Requires `/usr/share/pandory/hdf-runtime-v3` and `/usr/libexec/pandory-hdf-session`.
7. Passes `PANDORY_HDF_SLOT`, `PANDORY_HDF_LOOP`, and `PANDORY_LAUNCH` to the session script.

This is direct file evidence of a USB-resident HDF-to-Linux runtime launch mechanism on THEA1200. It supersedes earlier statements in this document that no launcher mechanism could be found.

### Remaining blocker

The runtime image that the HDFs expect — `Pandory/.fs/pandory.sqxz` — is not included in the uploaded tree. Consequently, the actual Linux filesystem, VICE/RetroArch binaries, shared libraries, graphics/audio backend, VICE configuration, keyboard input implementation, and final process/return behavior cannot yet be inspected. The HDF bootstrap script contains an exit cleanup trap, but the session script itself is in the missing runtime.

### Other uploaded text/config evidence

The uploaded README says the package was tested on THEA1200 firmware 1.0.0 through 1.0.5, warns against updating beyond that without confirmation, and specifies an MBR/exFAT USB stick. It says to place the Pandory files at the USB root, keep `gamecontrollerdb.txt` at the root, put ROMs in `Pandory/.roms/`, and BIOS files in `Pandory/.roms/bios/`. These are statements in the supplied README, not independently verified guarantees for every firmware revision.

The CFG files are Amiberry/UAE machine and input settings, not VICE keymaps. They refer to an A1200R310 model, joystick/mouse mappings, and fixed/removable USB mount aliases at `/tmp/mnt/usb0` and `/tmp/mnt/usb1`. They do not establish Linux keyboard scancodes or C64 keyboard mapping.

The SDL controller database is for game controllers, not physical keyboard mapping. It includes Linux GameControllerDB entries for Retro Games LTD THEC64 joystick devices and THEGamepad, but it does not provide THEA1200 physical keyboard events or VICE key assignments.

### Current status after intake

- USB launch mechanism: **file-evidenced**, pending runtime image and hardware verification.
- Standalone VICE entry points: **file-evidenced** (`vice-x64` and `vice-x64sc` mode names).
- RetroArch entry point: **file-evidenced** (`retroarch` mode name).
- Actual Linux runtime and binaries: **not inspectable yet**; `pandory.sqxz` is missing.
- Physical THEA1200 keyboard mapping: **not established**.
- HDF session exit/return details: **partially evidenced only**; bootstrap cleanup exists, session behavior is missing.
