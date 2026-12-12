## In-app updates

In the graphical launcher, open **Settings → General → Updates**. Select **Check for Updates…** to check manually, or change **Install updates automatically**. Automatic updates are enabled by default in releases with Sparkle configured. The launcher checks at startup and schedules checks hourly while open. During a compatibility failure or when the lobby check is unavailable, it schedules checks every 30 minutes while open.

If an update is ready while you are playing, finish your match and quit Zero-K
normally. Installation and relaunch wait until the helper and engine exit;
the updater does not forcibly stop a match.

## Replace the app manually

Sometimes, you might need to update manually, say if a release pushes a faulty auto updater.
In such a scenario, finish any ongoing games and quit Zero-K completely. Download the new DMG from [Releases](https://github.com/Neo-K-Labs/ZkMacOS/releases/latest), then replace the old app in Applications with the new one. [Installation](Installation) covers checksum verification and macOS approval instructions.

Your [user data](User-Data) is located separately from the `Zero-K.app` file, so it will remain safe during a manual update. The newly downloaded app version may show its first-launch warning again; this does not mean your settings were erased, this is intended.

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
