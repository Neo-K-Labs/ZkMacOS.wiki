Welcome to the ZkMacOS wiki.

ZkMacOS packages Zero-K for Apple Silicon Macs running **macOS 26 or newer**, with GPU acceleration, native trackpad controls, Retina rendering, and a self-contained `Zero-K.app`.

This is an unofficial, experimental client. The Zero-K developers do not endorse or support it. Crashes and rendering problems are possible; multiplayer synchronization and long-session stability still need broader testing. Report port-specific problems to [ZkMacOS](Reporting-Bugs), not the official Zero-K developers.

## Getting started

1. [Download the DMG and install Zero-K.app](Installation). No developer tools, Mono, .NET runtime, Wine, or Rosetta are needed to play.
2. Open the app, approve the downloaded copy in macOS if needed, and sign in or choose offline play. The lobby downloads the game and maps separately.
3. Read [Configuration](Configuration), then adjust [graphics](Configuration-Graphics) or [trackpad controls](Configuration-Trackpad) for your setup.
4. Use [Troubleshooting](Troubleshooting) if something fails, [Getting Help](Getting-Help) for questions, or [Reporting Bugs](Reporting-Bugs) for reproducible problems.

Homebrew is an [optional installation convenience](Installation#optional-homebrew-installation). The DMG is the primary download.

## Two places to configure

The lobby's **Graphics** settings and the game's **Settings → Graphics → Display** menu share the macOS display options. [Trackpad controls](Configuration-Trackpad) live in the in-game camera settings. [Game and interface settings](Configuration-Game-and-Interface) cover startup announcements, cursor capture, and window behavior.

Settings and downloaded content live in [Application Support](User-Data), separately from the app. Updating the app does not reset that data.

## Developing ZkMacOS

Start with [Environment Setup](Development-Setup), then [Building and Testing](Development-Build-and-Test). The [release guide](Development-Releases) builds locally and opens an unpublished GitHub draft for you to edit and publish. [Contributing](Contributing) explains which fork should receive a PR.

The engine, lobby, launcher and AI are separate repositories pinned by the [source lock](https://github.com/smallketchup82/ZkMacOS/blob/main/sources.lock.json). [Engine updates](Development-Engine-Updates) merge the next release tag required by Zero-K into the macOS fork.

These guides describe the current source. Older published releases may have fewer settings; check your installed release before reporting a missing option. See [Known Issues](Known-Issues) for the current limitations and [the README](https://github.com/smallketchup82/ZkMacOS#what-this-adds-to-zero-k) for the feature/difference list.
