Download **[Zero-K-macOS-arm64.dmg](https://github.com/Neo-K-Labs/ZkMacOS/releases/latest)** to play. If you already use Homebrew, you can [install the same app through the cask](#optional-homebrew-installation).

## Requirements

Check **Apple menu → About This Mac**. Look for an Apple chip and **macOS 26 or newer**. The graphics driver needs Metal 4. These builds won’t run on Intel Macs.

You’ll need internet access for the launcher’s version check, game and map downloads, and online play. Steam is optional. The app runs without developer tools, Mono, .NET installed separately, Wine or Rosetta. To compile it yourself, start with [development setup](Development-Setup).

## Download the DMG and install the app

1. Under **Assets** on the [latest release](https://github.com/Neo-K-Labs/ZkMacOS/releases/latest), download `Zero-K-macOS-arm64.dmg`. Skip the source archives, `.delta` and `appcast.xml`.
2. If you want to check the download, save `Zero-K-macOS-arm64.dmg.sha256` beside it. In Terminal, from that folder, run

   ```sh
   shasum -a 256 -c Zero-K-macOS-arm64.dmg.sha256
   ```

   Expect `Zero-K-macOS-arm64.dmg: OK`. If it fails, stop and download both files from the same release again. A match checks the file against the published checksum. It doesn’t verify the publisher.
3. Open the DMG and drag **Zero-K** onto **Applications**. Wait for the copy to finish.
4. Eject the disk image. Open **Zero-K** from Applications. If the launcher appears, continue to [first launch](#first-launch).

## Approve the downloaded app in macOS

ZkMacOS is ad-hoc signed. It has no Apple Developer ID signature or notarization. **Only make an exception if you trust this download.** Stop if macOS reports malware or damage, the checksum fails, or you’re unsure where the app came from.

If macOS can’t verify the developer, try opening your installed copy once. Go to **System Settings → Privacy & Security**, scroll to **Security**, find Zero-K and choose **Open Anyway** if offered. Confirm the app name and authenticate if asked. The option is temporary. See [Apple’s instructions and risks](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac).

For experienced users, the Terminal alternative below removes quarantine recursively from this specific installed copy. Use it only for a trusted copy blocked because the developer can’t be verified. Keep Gatekeeper enabled.

```sh
xattr -dr com.apple.quarantine "/Applications/Zero-K.app"
```

## First launch

1. The Mac launcher checks versions before opening the lobby. If **Play** stays unavailable, [follow the message you see](Troubleshooting#play-is-unavailable). Offline play is a choice inside the lobby, so it still depends on getting past this check.
2. Use the **Settings** gear next to **Play** to review [reporting preferences](Telemetry) and [Steam login](Configuration-Game-and-Interface#steam-login) if you like. By default the launcher tries to start Steam if it’s installed.
3. Click **Play**. Read the warning and choose **I Understand** to continue. ZkMacOS is experimental. The official Zero-K developers don’t endorse or support this client. Send [port bugs to ZkMacOS](Reporting-Bugs). A crash in ranked play can cost you the match or Elo, and you accept that risk.
4. In the Zero-K lobby, sign in with Steam or a Zero-K account, or choose offline play. Allow time for the lobby to download the game and any maps you need. Those files come separately from the DMG.
5. Try a skirmish against the AI before playing ranked. Check that you can see the map and menus and [move the camera](Configuration-Trackpad).

The [settings guide](Configuration) explains which options you can adjust mid-game. If you get stuck, [get help from ZkMacOS](Getting-Help).

## Optional Homebrew installation

If you installed manually, quit Zero-K and move that copy out of Applications first. Keep your [game data](User-Data). Install [Homebrew](https://brew.sh/) and review the [cask](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/Casks/zkmacos.rb) before trusting it. The tap name below keeps its original spelling and points at the Neo-K-Labs repository.

```sh
brew tap smallketchup82/zkmacos https://github.com/Neo-K-Labs/ZkMacOS.git
brew trust --cask smallketchup82/zkmacos/zkmacos
brew install --cask smallketchup82/zkmacos/zkmacos
```

The [trust command](https://docs.brew.sh/Tap-Trust) authorizes just this cask. Omit that line if your Homebrew predates `brew trust`. Open **Zero-K** from Applications, follow [macOS approval](#approve-the-downloaded-app-in-macos) if necessary, then [start the game](#first-launch). See [Homebrew updates](Updating-and-Uninstalling#optional-update-through-homebrew).
