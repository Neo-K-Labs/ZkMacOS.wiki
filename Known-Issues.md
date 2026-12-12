Long sessions and multiplayer games have been playtested. The main gap is **coverage across Mac models and displays**. This experimental port hasn’t had comprehensive testing. If you play ranked, you accept responsibility for any loss or Elo change caused by a crash.

## If the launcher asks for an update

A new Zero-K requirement can arrive before a matching Mac release. [Check the exact launcher message](Troubleshooting#play-is-unavailable) to decide whether to update, retry or ask for help. A newer version in the source tree doesn’t tell you whether your installed app can play right now.

## What to watch for

| Symptom | What we know |
| --- | --- |
| Buttons or text seem to float over the map | Some players have seen transparent panel backgrounds on a live join or rejoin. The same replay can look normal. [Capture the problem before reloading](Troubleshooting#ui-panels-become-transparent-or-disappear). The cause is still unknown. |
| A selection effect, Xray glow or nightvision looks wrong | Some optional effects still need graphics work. A deferred rendering widget can also log errors at shutdown. The port doesn’t support every OpenGL 4.6 feature. |
| An experimental graphics setting makes play slower | DisplayLink was slower in some early tests. GPU sharing, MetalFX and HDR depend on the scene and hardware. [Compare one change at a time](Troubleshooting#graphics-are-slow-distorted-or-missing). |
| Fullscreen or scaling changes when moving between displays | Refresh rates, notch placement, interface scale and unplugging a display during play need more testing. Record which screen you started on. |
| macOS asks for approval | The app lacks Developer ID signing and notarization. See [installation](Installation#approve-the-downloaded-app-in-macos). |

[Report a problem](Reporting-Bugs) even if it only happens occasionally. Developers can find reproduction notes and remaining hardware checks in [validation](Development-Validation).
