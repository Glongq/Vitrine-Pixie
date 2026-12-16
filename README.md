# Vitrine + Pixie Download Manager — UNOFFICIAL FORK

> [!IMPORTANT]
> **This is Glongq's independently maintained fork**, not an official Vitrine or Spotify release.
> Original project: **[My-Name-Is-Jeff/vitrine](https://github.com/My-Name-Is-Jeff/vitrine)**.

**Current version: Pixie Manager v1.5** · Spotify **9.2.4** (9.2.6 works too; 9.2.8 builds without a profile, see Known issues) · Vitrine **1.0.0-beta.22**

**Fork maintainer:** [Glongq](https://github.com/Glongq)

**License:** [GPL-3.0](LICENSE). Existing source notices are retained.

## What's New

- Pixie 1.5 on Vitrine 1.0.0-beta.22
- Pixie menu as in EeveeSpotify + Pixie 1.5: Download and Offline Backup, Export, Lyrics, Troubleshooting
- Builds for Spotify versions without a target profile (for example 9.2.8): the build finds what it patches by code shape; export is off there
- Offline lyrics: Pixie's Lyrics page saves lyrics for downloaded songs from Vitrine's lyrics sources, in your source order
- Lyrics are downloaded again after you change the lyrics source or its order
- The player's lyrics button works offline
- The Offline access state shows right away at launch
- Offline devices moved to Troubleshooting
- Fixed: the app could freeze at an offline launch

## Known issues

- **Spotify 9.2.8:** opening Offline Backup hangs the app. Spotify 9.2.4 and 9.2.6 are fine. Vitrine itself is made for 9.2.4.

## Pixie

<p align="left">
  <img src="Images/pixie-manager.gif" width="200" alt="Pixie Manager downloading artist releases">
</p>

Settings in **Vitrine → Mod Settings → Pixie Download Manager**. Pixie follows the app language chosen in Mod Settings.

- Native downloads for tracks, albums, artists and playlists, including the current track's album.
- Offline Backup: Spotify's own Offline access switch and the backup's track count.
- Export downloaded tracks to files (M4A by default, or Ogg), from the Downloaded tracks manager or Spotify's share menu.
- Offline lyrics for downloaded songs, shown in Spotify's lyrics page and in the player without a connection.
- Troubleshooting: quotas and licenses, offline devices, diagnostics and one Send log action.

Music stays in **Spotify's offline storage**, for playback inside Spotify.

## Downloads

Download the IPA from **[@glongqforks](https://t.me/glongqforks)** on Telegram. This repository contains source code and a patch; no IPA files are hosted here. GitHub's "Source code" archives are not installable apps.

**Regular IPA version: tested through LiveContainer.**

## How to install

1. **Delete the previous version first.** A clean install is required for everything to work properly.
2. Install the IPA with your usual tool: LiveContainer, SideStore, AltStore or your own signer.
3. Open Spotify, then **Mod Settings → Pixie Download Manager** to download music and manage it.

## How to build with Pixie

Full commands are in **[BUILD.md](BUILD.md)**. In short, the source is Vitrine **1.0.0-beta.22** (commit `3af48ad`) with [`patches/vitrine-pixie.patch`](patches/vitrine-pixie.patch) applied. You need your own decrypted Spotify IPA.

- **GitHub Actions (no Mac needed)** — fork this repository, open **Actions → Pixie 1.5 — Vitrine 1.0.0-beta.22 → Run workflow** and paste a direct link to your decrypted Spotify IPA. The run applies the patch to Vitrine and builds with Pixie; the IPA is in the run's artifacts.
- **On a Mac:**
  ```sh
  git clone https://github.com/My-Name-Is-Jeff/vitrine.git
  cd vitrine
  git checkout 3af48ad
  git apply ../patches/vitrine-pixie.patch
  make release PIXIE=1 IPA=/path/to/Spotify.ipa
  ```

> [!NOTE]
> A Spotify version that has no Pixie profile still gets Pixie: the restriction guard and the offline key request are found by **code shape**, so no address or UUID is needed. Only audio export and a few diagnostics need a profile. If a newer Spotify moves the key request code, add its window to `NativeDownloads/tools/key_request_shapes.json` (see [BUILD.md](BUILD.md#supporting-a-new-spotify-version)).

## Verification and compatibility

On 2026-12-16 the Pixie 1.5 build of Vitrine 1.0.0-beta.22 was run on an iPhone 15 Pro Max (LiveContainer) with Spotify 9.2.4 and 9.2.8: downloads, offline playback, offline lyrics and an offline launch worked. On 9.2.8 Offline Backup hangs (see Known issues). Vitrine's Liquid Glass redesign requires iOS 26 or later. Long-term offline licence renewal has not been verified.

The Pixie integration is described in Vitrine's own [docs/pixie.md](https://github.com/My-Name-Is-Jeff/vitrine/blob/main/docs/pixie.md); the patch updates it for Pixie 1.5. See [CHANGELOG.md](CHANGELOG.md) for source updates.

## Reporting issues and announcements

- **Announcements:** [@glongqforks](https://t.me/glongqforks).
- **Issues:** [Glongq/Vitrine-Pixie](https://github.com/Glongq/Vitrine-Pixie/issues). Include the installation method, Spotify version and iOS version; remove personal data from logs.

## Credits

A fork of **[My-Name-Is-Jeff/vitrine](https://github.com/My-Name-Is-Jeff/vitrine)**, itself based on [spoti.pw](https://github.com/skopevoj/spoti.pw) by Vojtěch Škopek. Vitrine and its contributors retain credit for the base tweak and redesign.

Pixie development, integration and builds: OpenAI Codex and Claude Code under Glongq's direction. Device testing and feedback: Glongq. Pixie 1.5 is shared with [Glongq/EeveeSpotifyReincarnated](https://github.com/Glongq/EeveeSpotifyReincarnated).

## Disclaimer

This is an unofficial independent modification, not affiliated with, authorized by, or endorsed by Spotify. Use at your own risk. No Spotify application binaries are included in this repository.
