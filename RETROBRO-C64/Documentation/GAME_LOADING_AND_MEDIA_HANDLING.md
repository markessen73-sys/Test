# Game Loading and Media Handling Requirements

## Product decision

Standard VICE (`x64`) is the primary Retrobro C64 gaming mode. The user reports that standard VICE works with games. The Accurate variant (`x64sc`) has a reported game-compatibility problem and remains optional pending diagnosis.

**Mandatory requirement:** whenever the user opens a different game, Retrobro must detach the previous game's mounted media before attaching or autostarting the new game. The user must not have to remember to eject the previous title manually.

This is a product requirement for the future Retrobro game-selection/loading flow. It is not yet implemented or hardware-verified.

## Why an explicit clean-media step is required

VICE 3.10 source inspection shows that its disk-image attach routine opens and validates the new image, then detaches the old image from the target drive before attaching the replacement. This covers replacement on that drive when the new disk image is accepted.

However, that behavior alone does not provide a complete "new title starts with no old media" guarantee:
- It only replaces the image on the target drive; images could be mounted on other drives.
- Tape images and cartridges are separate media types.
- PRG autostart and other non-disk paths may not replace the previous disk image.
- A failed or unsupported new selection must not silently leave an old title's media available.

VICE 3.10 SDL source exposes a "Detach all disk images" action which detaches both drives for units 8 through 11. This is a useful building block, but the Retrobro loader must also handle other media types when those formats are supported.

## Required new-title loading sequence

When the user selects a new game:

1. Resolve and validate the selected title and its media files without changing the currently running title.
2. Stop or return from the current title to the VICE/Retrobro game-selection layer.
3. Safely detach all disk images from all configured virtual drives (units 8–11, drives 0 and 1). Ensure pending writable-image changes are flushed by the normal VICE detach path; do not delete, overwrite or silently discard user data.
4. Detach any tape image attached to the supported tape port(s).
5. Detach any cartridge image currently attached, where cartridge media is supported by the selected VICE build.
6. Confirm the previous title's media is no longer mounted. If detachment fails, abort the new launch and show a clear error; do not continue with stale media.
7. Attach the selected title's media to the intended device(s), or invoke the appropriate PRG/snapshot autostart path.
8. Confirm attachment/autostart succeeded. If it fails, show an error and leave the emulator in a known state with no old title mounted.
9. Start the title only after the clean-media step and successful new-media setup are complete.

The operation must be ordered and synchronous from the product's perspective: no new title starts while the old title's media is still mounted.

## Multi-disk games and intentional swaps

A multi-disk game is still one title. The game record may describe multiple disk images and their order. Starting a different title performs the full clean-media sequence above. Changing sides/disks within the same title is a separate "swap disk" operation:
- Eject/detach the current disk in the relevant drive before attaching the next disk for that same title.
- Do not detach unrelated media needed by the same multi-disk title.
- Do not reset the C64 or lose the running game's RAM state unless that game's instructions specifically require a reset.
- Preserve disk writes when detaching writable media.

## Format handling

The loader should distinguish at least these VICE media categories, subject to the shipped build's actual support:
- Disk images: D64, G64, P64 and supported X64 images.
- Tape images: TAP and supported T64 images.
- Program files: PRG (use the chosen VICE autostart method).
- Cartridge images: CRT and any supported cartridge-specific formats.
- Snapshots: supported VICE snapshot files.

Do not assume that a PRG, CRT, tape image or snapshot follows the disk-image replacement behavior. Each category needs its own detach/launch handling.

## User experience

- The user's normal action should be simply selecting a different game.
- Retrobro should display a brief "Closing previous game…" / "Loading [game]…" status as appropriate.
- If a writable disk image has changed, normal VICE detach/close behavior must preserve its contents. Consider a confirmation only if the game/media workflow cannot guarantee a safe flush.
- If loading fails, report the actual reason where available; do not silently fall back to the previous game.
- On returning to the library, the media state should be empty unless the user is intentionally continuing the same title.

## Acceptance tests

1. Attach and start Game A from a D64. Select Game B from a different D64. Confirm the old image is detached and only Game B is mounted in the intended drive.
2. Start a D64 game, then select a PRG. Confirm the previous D64 is no longer mounted.
3. Start a D64 game, then select a TAP/T64 title. Confirm the disk image is detached and the tape is the active media.
4. Start a game using a cartridge image, then select a disk-based title. Confirm the cartridge is detached before the disk game starts.
5. Mount images on more than one virtual drive, then select a new title. Confirm all old-title disk images are detached.
6. Select an invalid or unsupported file. Confirm the old title is not accidentally launched as though it were the new selection, and show a clear load error.
7. Test a multi-disk game: swap disks within the same title without detaching other required media or resetting the game unnecessarily.
8. Modify a writable disk image, detach it by selecting a different title, then reattach it and verify the saved changes remain intact.
9. Exit VICE and return to the THEA1200 menu; confirm no stale media/configuration causes the next launch to mount an unintended old title.

## Current status

- Requirement: **defined**.
- Source evidence: VICE 3.10 has a detach-all-disks action for disk units 8–11 and both drives; its same-drive attach routine detaches the old disk when a new image is successfully opened.
- Retrobro clean-media orchestration: **not implemented**.
- Cross-media detach behavior: **not tested**.
- Multi-disk swap behavior: **not tested**.
- Save preservation during detach: **not tested on THEA1200**.
- Standard VICE (`x64`) remains the primary hardware-tested gaming path.
