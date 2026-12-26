ZkMacOS lets you play [Zero-K](https://zero-k.info/) on an **Apple Silicon Mac running macOS 26 or newer**. You get the familiar Zero-K lobby, skirmishes, spectating and online matches, with Mac trackpad controls and Retina graphics. Intel Macs aren’t supported.

**[Download Zero-K for Mac](https://github.com/Neo-K-Labs/ZkMacOS/releases/latest)** · [Install guide](Installation) · [Troubleshooting](Troubleshooting) · [Discord](https://nk.smkt.ca)

> **Before you play ranked**
>
> This is an unofficial, experimental client. The Zero-K developers don’t endorse or support it. The port has been playtested in long sessions and multiplayer games, but only on a limited range of Macs. Expect bugs and possible crashes. If you play ranked, you accept responsibility for any resulting loss or Elo change. Send [port bugs to ZkMacOS](Reporting-Bugs), never to the official Zero-K developers.

## Getting started

1. [Install the Mac app](Installation). The download includes the launcher and engine. You don’t need Wine, Rosetta or a separate .NET installation.
2. [Open the lobby](Installation#first-launch) and try a skirmish against the AI. You’ll need an internet connection for setup and downloads. If you can’t press **Play**, [check the launcher message](Troubleshooting#play-is-unavailable).
3. Try [two-finger panning and pinch to zoom](Configuration-Trackpad). If you want sharper terrain as well as sharp text, [compare Retina modes](Configuration-Graphics#retina-modes-metalfx-and-fps).

## Where to configure

Start with [the settings guide](Configuration) to find the right menu. You can [turn off the shared commander marker](Configuration-Game-and-Interface#start-message-and-commander-marker), [manage downloads](Configuration-Game-and-Interface#map-downloads-and-storage) or [change what crash reports send](Telemetry). In [202612.26.0](https://github.com/Neo-K-Labs/ZkMacOS/releases/tag/202612.26.0) and later, automatic crash and error reporting default to on. Saved choices take priority; optional attachments default to off.

Already installed? [Update or remove the app](Updating-and-Uninstalling) without losing your [saves and replays](User-Data). For a problem, check [known issues](Known-Issues) or [get help](Getting-Help).

## Developing ZkMacOS

[Internals](Internals) traces Play from the launcher to a match, follows a frame from OpenGL to Metal and [points to the files behind each feature](Internals#where-to-make-a-change).

[Set up a Mac](Development-Setup), [find the component that owns your change](Development-Setup#fetch-the-component-repositories), then [build and test](Development-Build-and-Test). The [contribution guide](Contributing) covers pull requests and wiki edits.

Explore [MetalFX and frame pacing](Development-Rendering-MetalFX), [HDR](Development-Rendering-HDR) and [hardware checks](Development-Validation). Maintainers can [update the engine](Development-Engine-Updates), [package the app](Development-Distribution) and [prepare a release](Development-Releases).

The player guides cover [202612.12.1](https://github.com/Neo-K-Labs/ZkMacOS/releases/tag/202612.12.1). See [which versions you’re building](Development-Setup#which-versions-am-i-building) when comparing a development build with a release. See the [README](https://github.com/Neo-K-Labs/ZkMacOS#what-this-adds-to-zero-k) and [licenses, credits and AI disclosure](Licensing-and-Credits).
