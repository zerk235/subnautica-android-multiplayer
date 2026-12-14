<div align="center">
  <h1>Subnautica Android Multiplayer</h1>
  <p><strong>Co-op for Subnautica on Android</strong></p>
  <p>Play together over LAN, ZeroTier, or online with a room code.</p>
  <p>
    <a href="https://github.com/zerk235/subnautica-android-multiplayer/releases/download/v0.3.65/SNMP-0.3.65-AllVersions.apk"><strong>Download 0.3.65 APK for Android</strong></a> ·
    <a href="https://github.com/zerk235/subnautica-android-multiplayer/releases/tag/v0.3.65">Release notes and SHA-256</a> ·
    <a href="README.md">Русский</a>
  </p>
  <img src="assets/subnautica_multiplayer_preview.gif" alt="Players meet at an underwater base and build in a shared world" width="820">
</div>

## Current update — 0.3.65

Android 10+ · ARM64 · **No root required** · The game is not included.

**The primary supported game version is Subnautica 1.22.83315 (83315). All working features and fixes listed below apply to this version.**

The installer also includes **experimental support** for 1.21.82617, 1.21.82792, 1.21.82924, 1.21.83023, 1.22.83416, and 1.22.83811. Features are not guaranteed on these versions: additional, unintended bugs that do not occur on 83315 may appear.

## Quick start

1. **Update the mod on every phone.** Save your world and back up your saves. Install **SNMP-0.3.65-AllVersions.apk** over the previous installer, then run **«Подготовить игру»** (Prepare game) and **«Установить подготовленный мод»** (Install prepared mod) on every phone. Updating the installer alone does not update the mod.
2. **Launch Subnautica.** Use the game's normal icon or **«Играть»** (Play) in the installer. Connection options are inside the game: open **«Совместная игра»** (Multiplayer) from the main menu.
3. **Choose a connection method.** LAN, ZeroTier, and online room codes are available. Online room codes do not require ZeroTier or a shared Wi-Fi network: the host creates a room and shares its code; friends enter that code in the connection menu.

Everyone needs the same mod build.

## What's new in 0.3.65

- **New multiplayer menu.** Redesigned LAN, ZeroTier, and room-code screens while keeping the lobby scene and animations.
- **Teammate stats.** Names, health, oxygen, food, and water appear next to players. Fixed the old marker overlapping the new interface.
- **Prawn Suit arms.** Improved drill, claw, grappling, torpedo, and propulsion arms, their effects, and action synchronization.
- **Drilling far from the host.** Improved mining outside the host's loaded area, deposit destruction, resource collection, and claw pickup. Added ion cube deposit handling.
- **Prawn cargo and equipment.** Improved storage synchronization, cargo access, loot updates in an open PDA, and module installation and replacement.
- **Prawn appearance and movement.** Fixed undocking issues, pilot positioning, body and arm jitter when the pilot pauses, lighting, and stuck arms.
- **Interaction.** Improved the hand interaction icon on moving targets and occupied vehicle checks.
- **Reaper Leviathan.** Damage synchronizes correctly. Fixed clipping below terrain and stabilized vehicles after release from its grab.
- **Other leviathans.** Movement is synchronized. Correct damage handling is not implemented yet.
- **Shared storage.** Improved item transfer queues and recovery of unfinished operations after a failure.
- **Installer.** A single **«Играть»** (Play) button replaces the host and guest buttons. After installing the mod, you can launch the game using its normal icon.

[Full release notes and APK SHA-256](https://github.com/zerk235/subnautica-android-multiplayer/releases/tag/v0.3.65)

## Installation and help

The patcher requires an installed copy of Subnautica with its game resources. When updating the installer with the same signing certificate, keep its app data to retain the local signing key and backups. If Android requires you to remove the previous game installation due to a signing change, back up your worlds first.

[Installer guide](docs/INSTALLER.md) · [Backups and Shizuku](docs/INSTALLER_BACKUPS.md) · [Diagnostics](docs/DIAGNOSTICS.md)

Found a bug? Include what happened, who hosted, and which game and mod versions each player used. Attach a video or diagnostic report. [Report an issue](https://github.com/zerk235/subnautica-android-multiplayer/issues)

## Development

| Directory | Contents |
| --- | --- |
| [`modloader/`](modloader/) | C++17 native mod and ShadowHook |
| [`installer/`](installer/) | Android installer |
| [`tests/`](tests/) | Save transfer, autoload, building and avatar tests |
| [`tools/`](tools/) | Builds, desktop APK patching and test tools |

[Build instructions](docs/BUILDING.md) · [Contributing](CONTRIBUTING.md) · [Project license](LICENSE.md) · [Third-party licenses](THIRD_PARTY_NOTICES.md)

The 0.3.65 release APK was built from a local working copy. GitHub **Source code** archives refer to the tagged commit and are not an exact source snapshot of this APK.

The desktop patcher creates an unsigned APK from your local copy of the game. Game APKs, libraries, assets, saves and signing keys are kept outside the repository. Project-owned code currently has no open-source license.

An unofficial community project by [zerk235](https://github.com/zerk235). Subnautica and its assets belong to their respective owners.
