Install the prebuilt app unless you want to work on the port itself. For source builds, use [Environment Setup](Development-Setup).

## Requirements

- An **Apple Silicon Mac**; Intel Macs are not supported by these builds.
- **macOS 26 or newer**, because the current renderer requires Metal 4.
- Internet access to download the Zero-K game and maps, and for online play.
- Steam installed and running **only if you want Steam login**.

You do not need developer tools, Mono, .NET, Wine, or Rosetta to run a prebuilt
app. Homebrew is needed only for the optional Homebrew method below.

## Download the DMG and install the app

1. Open the [latest ZkMacOS release](https://github.com/Neo-K-Labs/ZkMacOS/releases/latest)
   and download `Zero-K-macOS-arm64.dmg` and (optionally) its `.sha256` checksum file.
2. Open the DMG and drag **Zero-K** onto **Applications** using the arrow.
3. Eject the disk image and open **Zero-K.app** from Applications.
4. Approve the app in macOS if needed. Choose **Play** in the launcher, then sign in or choose offline play in the Zero-K lobby.
   The lobby downloads the game and required maps as needed; these are not
   included in the DMG.

(Optional) Place the checksum file beside the DMG and verify it in Terminal from that
directory:

```sh
shasum -a 256 -c Zero-K-macOS-arm64.dmg.sha256
```

The release download is a DMG containing `Zero-K.app`. Install that app into Applications; do not run it from the mounted disk image. The repository’s Source code ZIP/tarball assets are for development.

## Approve the downloaded app in macOS

The app is **not Developer ID signed or notarized**. Its ad-hoc signatures do
not identify an Apple-verified publisher, so downloaded copies may be blocked.
Only approve a copy whose source you trust.

After attempting to open it, use **System Settings → Privacy & Security →
Open Anyway** if available. Alternatively, remove quarantine from that specific
trusted copy:

```sh
xattr -dr com.apple.quarantine "/Applications/Zero-K.app"
```

See [Apple’s app approval instructions](https://support.apple.com/en-us/102445) for more detail.

## First launch

A startup dialog explains that this client is unofficial and experimental. Choose **I Understand** to continue. Use **Settings → General** in the launcher to choose whether to sign in through Steam and whether to start Steam automatically. If Steam is disabled or unavailable, use a Zero-K account or offline play in the lobby.

Continue to [Configuration](Configuration), [Updating and Uninstalling](Updating-and-Uninstalling), or [Troubleshooting](Troubleshooting).

## Optional: Homebrew installation

Install [Homebrew](https://brew.sh/) if you do not have it, then add this
repository as a tap and install the cask:

```sh
brew tap smallketchup82/zkmacos https://github.com/Neo-K-Labs/ZkMacOS.git
brew trust --cask smallketchup82/zkmacos/zkmacos
brew install --cask smallketchup82/zkmacos/zkmacos
```

The trust command authorizes this third-party cask specifically. Review this repository before granting trust. If
your older Homebrew version does not provide `brew trust`, omit that line.

Open **Zero-K.app** from Applications and follow the macOS approval instructions above if needed. If you already installed manually, move the old app out of Applications first so Homebrew can manage its own copy. Keep your Application Support folder.

See [Homebrew tap trust](https://docs.brew.sh/Tap-Trust) for how third-party cask trust works.
