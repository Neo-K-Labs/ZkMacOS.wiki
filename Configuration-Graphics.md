For sharp text with less work for your Mac, leave **Retina mode** on **Interface Only**. If the terrain looks soft, try **MetalFX Upscaling** or **Full Retina**. You can compare both in the same skirmish.

## Start with the defaults

Open **Settings → Game → Display** in the launcher. A new setup starts windowed with Low graphics, Interface Only and a 60 FPS limit. Updates preserve a saved limit. Higher presets and extra effects can slow the game down or expose [rendering problems](Troubleshooting#graphics-are-slow-distorted-or-missing).

## Retina modes, MetalFX and FPS

| Launcher → Retina mode | In-game → Retina rendering | What changes |
| --- | --- | --- |
| **Off** | **Standard** | Everything draws at standard resolution. This uses the least graphics bandwidth. |
| **Interface Only** | **Retina text and UI** | Text and menus draw at full display resolution. The world draws at standard resolution. |
| **Full Retina** | **Full Retina** | The map and units draw at full resolution too. This costs more GPU time. |

You can switch between the two Retina options mid-game. [Quit the game first](Configuration#applying-changes) to switch Retina on or off.

**MetalFX Upscaling** starts off. It sharpens the lower-resolution world in Interface Only on a Retina display, leaving text and menus alone. In the other modes there’s nothing for it to upscale. If it can’t run, the game logs a warning and returns to ordinary bilinear scaling.

**FPS Limit** controls how often Zero-K draws a frame. The simulation runs at the same speed. Choose **Refresh Rate** to follow the display, a fixed **30 FPS**, **60 FPS** or **120 FPS**, or **Unlimited** to turn off display pacing. A limit is a ceiling. Your actual rate can be lower.

In the game, open **Settings → Graphics → Display → Show native FPS counter** or enter `/fps`. The counter shows FPS, average time per frame and the current Retina mode. Compare the same view of the map each time.

## macOS HDR display output

Under **Settings → Game → Experimental**, turn on **HDR Output** for brighter highlights on a supported display. In the game it’s called **macOS HDR display output**. It works in all three Retina modes and starts off.

The menus stay at normal brightness. HDR preserves bright highlights the game already draws. It can’t bring back detail an effect has already clipped. If the display or graphics path can’t provide HDR, the game uses standard brightness (SDR). Available brightness can change with display and power settings.

The game’s **HDR (experimental)** setting controls older lighting and bloom effects. The newer GL4 lighting system replaces that renderer when available. Dynamic lighting needs the game’s deferred rendering buffers. [How HDR works](Development-Rendering-HDR) explains the difference.

<a name="gpu-resource-sharing"></a>

### Neo renderer

In the same **Experimental** section, try **Neo renderer** to reduce copying between the CPU and GPU. It’s off by default and was called **GPU Resource Sharing** in 202612.12.1 and earlier. It can help with ordinary display output and MetalFX, but waiting for the GPU still takes time. HDR uses sharing even with this switch off.

If sharing fails, ordinary output falls back to CPU transfers and may slow down. Look for `[MacGPUSharing]` in the [game log](User-Data#collect-logs). You can turn sharing off and back on to retry.

## Experimental DisplayLink frame pacing

**Settings → Game → Experimental → DisplayLink Frame Pacing** times frame starts to the display’s refresh cycle. It’s off by default. **Unlimited** overrides it. It can work with GPU sharing, HDR or the normal Metal upload path.

Compare smoothness as you pan and how quickly the camera responds. The FPS counter alone can miss uneven presentation. In [early tests](Development-Rendering-MetalFX#experimental-cametaldisplaylink-2026-10-27), some scenes ran slower with DisplayLink on.

## Notchful fullscreen

Quit the game. In the launcher, turn on **Settings → Game → Display → Notchful Fullscreen**, start Zero-K and select fullscreen. This option starts off and uses the current desktop without creating a separate macOS Space.

When the window covers the camera notch, the metal and energy bars sit on opposite sides. The game follows the current display and scaling, with a small gap around the camera. Hover over the compact icons for tooltips. Ctrl-click still sets reserves.

The rest of the interface keeps its usual layout. A window, a fullscreen view below the notch or a display without a notch keeps the standard resource bar too.

## macOS Game Mode

Use the Mac window’s full-screen button and keep the game in front. Press **Command-Esc** and open **Settings → Game Mode** in Game Overlay. macOS remembers if you turned it off for Zero-K. Windowed play doesn’t activate it. See [Apple’s Game Mode guide](https://support.apple.com/en-us/105118).

## Manual configuration

Prefer the controls above. For a manual comparison, quit the app and back up [`springsettings.cfg`](User-Data#location-and-contents). The shipped values are

```ini
MacRetinaMode = 1
MacMetalFXSpatial = 0
MacHDR = 0
MacGPUSharing = 0
MacDisplayLink = 0
MacFPSLimit = 60
MacNotchFullscreen = 0
ShowFPS = 1
VSync = 1
```

`MacRetinaMode` uses `0` for Off, `1` for Interface Only and `2` for Full Retina. `MacFPSLimit` uses `0` for Refresh Rate, `-1` for Unlimited and `30`, `60` or `120` for a fixed limit. The other switches use `0` for off and `1` for on. Keep VSync on. Old lobby preferences don’t override the shared macOS display settings.
