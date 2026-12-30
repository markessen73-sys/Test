# Pandory Analysis for Retrobro C64

## Scope and evidence status

This document distinguishes (A) files actually present in the Retrobro repository from (B) independently published THEA1200/Pandory1200 material inspected for background. The full Pandory1200 distribution and the Pandory500 comparison package have **not** been uploaded to this repository's `RETROBRO-C64/Reference/` folder and were not inspected as archives.

## Repository check (30 December 2026)

Inspected:
- Repository: `markessen73-sys/Test`
- PR branch: `cursor/retrobro-c64-research-c39b`
- Default branch: `main`
- All branches returned by GitHub for this repository
- Other repository visible to the connected account: `markessen73-sys/New`

Findings:
- `RETROBRO-C64/Reference/` contains only `.gitkeep` on the PR branch.
- No Pandory1200, Pandory500, or THEA1200 source/reference package appears in the PR branch or default branch tree.
- No matching reference package appears in any listed branch.
- `markessen73-sys/New` is empty.
- No files under `RETROBRO-C64/Reference/` have been changed.

This repository-level absence does not prove that no upload exists elsewhere (for example, another repository not visible to the connected account, a different branch not returned, or an uncommitted local folder).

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

Public add-on documentation provides useful evidence that Pandory1200 supports USB-resident customisation and contains a Linux services layer. It does **not** yet prove a supported generic Linux app launcher, RetroArch availability, or the feasibility of running VICE from a self-contained Retrobro USB. The full user-supplied Pandory1200/Pandory500 reference packages remain absent from the checked repository. The gating item remains a documented or safely demonstrated route from the stock THEA1200 UI to an external Linux application and back again.
