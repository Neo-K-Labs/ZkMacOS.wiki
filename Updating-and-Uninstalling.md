## In-app updates

Sparkle checks for stable releases in the background and provides a native
update window to download, verify, and install them. Choose **Zero-K → Check for
Updates…** in the application menu, or toggle **Zero-K → Check Automatically**.
The launcher does not add a separate menu bar icon.
Automatic checks are enabled by default; unattended installation is off by
default. Checks follow Sparkle's schedule rather than running on every launch.

If an update is ready while you are playing, finish your match and quit Zero-K
normally. Installation and relaunch wait until the helper and engine exit;
the updater does not forcibly stop a match. Failed background checks do not
block startup. Both the signed update feed and the DMG are hosted as GitHub
release assets; no separate server or GitHub Pages site is needed.

Existing versions with the old GitHub update dialog need one manual or
Homebrew upgrade to receive Sparkle. You can still quit the game and replace
the app from a downloaded DMG. Settings, downloaded content, and saves remain
in Application Support with either update method.

## Replace the app manually

Finish your game and quit Zero-K completely. Download the new DMG from [Releases](https://github.com/smallketchup82/ZkMacOS/releases/latest), then replace the old app in Applications with the new one. [Installation](Installation) covers checksum verification and macOS approval.

Your [Application Support](User-Data) folder stays in place. The new app may show its first-launch warning again; this does not mean your settings were erased.

## Optional: update through Homebrew

If Homebrew manages your copy, quit Zero-K before running:

```sh
brew update
brew upgrade --cask smallketchup82/zkmacos/zkmacos
```

The cask is marked `auto_updates true`. Sparkle can update the app too, but it does not update Homebrew’s receipt; an explicit Homebrew upgrade may reinstall a version Sparkle already installed. Let an active update finish before switching update methods. Do not run a Homebrew upgrade during a game.

## Uninstall

For a manual installation, quit Zero-K and move `Zero-K.app` from Applications to Trash. For a Homebrew installation:

```sh
brew uninstall --cask smallketchup82/zkmacos/zkmacos
```

Both leave your [settings, downloads, saves and replays](User-Data) in Application Support. Keep that folder if you may return to the game. Removing it yourself also removes those files; back it up first.
