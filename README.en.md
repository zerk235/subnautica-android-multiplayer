<div align="center">
  <h1>Subnautica Android Multiplayer</h1>
  <p><strong>Co-op for Subnautica on Android</strong></p>
  <p>Online co-op with room codes and no ZeroTier required.</p>
  <p>
    <a href="https://github.com/zerk235/subnautica-android-multiplayer/releases/download/v0.3.29/snmp-installer-preview.apk"><strong>Download 0.3.29 APK for Android</strong></a> ·
    <a href="https://github.com/zerk235/subnautica-android-multiplayer/releases/tag/v0.3.29">Release notes and SHA-256</a> ·
    <a href="README.md">Русский</a>
  </p>
  <img src="assets/subnautica_multiplayer_preview.gif" alt="Players meet at an underwater base and build in a shared world" width="820">
</div>

## Quick start

**0.3.29 test release** · Android 10+ (ARM64) · Subnautica **1.22.83315**

1. **Update the mod on every phone.** Download the APK above. Install the patcher, save your world, and return to the game's main menu. Select **Prepare game** in the patcher, then install the prepared mod. Updating the patcher alone does not update the mod.
2. **Create an online room.** Open **Совместная игра** (Multiplayer) from the game's main menu. The host creates a room and shares its code with friends.
3. **Join with the code.** Other players enter the room code in the multiplayer menu. Online room codes are the only connection method in this release. You can play over the internet without ZeroTier or a shared Wi-Fi network.

Everyone needs the same mod build. Version 0.3.29 uses protocol **56**.

## What's new in 0.3.29

- **Reaper Leviathan.** Added synchronization between players.
- **Cyclops.** You can walk and run inside while a teammate pilots it. Bugs are possible.
- **Chat.** Message your teammates in the lobby and during gameplay.
- **Time.** Added an experimental fix for time desync.
- **Connection.** Other ways to join are temporarily disabled. Use your friend's room code to play online.

## Installation and help

The patcher requires an installed copy of Subnautica with its game resources. When updating the installer with the same signing certificate, keep its app data to retain the local signing key and backups. If Android requires you to remove the previous game installation due to a signing change, back up your worlds first.

[Installer guide](docs/INSTALLER.md) · [Backups and Shizuku](docs/INSTALLER_BACKUPS.md) · [Diagnostics](docs/DIAGNOSTICS.md)

Found a bug? Include what happened, who hosted, and which mod version each player used. [Report an issue](https://github.com/zerk235/subnautica-android-multiplayer/issues)

## Development

| Directory | Contents |
| --- | --- |
| [`modloader/`](modloader/) | C++17 native mod and ShadowHook |
| [`installer/`](installer/) | Android installer |
| [`tests/`](tests/) | Save transfer, autoload, building and avatar tests |
| [`tools/`](tools/) | Builds, desktop APK patching and test tools |

[Build instructions](docs/BUILDING.md) · [Contributing](CONTRIBUTING.md) · [Project license](LICENSE.md) · [Third-party licenses](THIRD_PARTY_NOTICES.md)

The desktop patcher creates an unsigned APK from your local copy of the game. Game APKs, libraries, assets, saves and signing keys are kept outside the repository. Project-owned code currently has no open-source license.

An unofficial community project by [zerk235](https://github.com/zerk235). Subnautica and its assets belong to their respective owners.
