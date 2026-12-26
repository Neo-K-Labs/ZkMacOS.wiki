The **launcher** is the Mac window with the **Play** button. Click the **Settings** gear beside **Play** to change how Zero-K runs on your Mac. The **lobby** is where you sign in and choose a game. Once you’re playing, the in-game menu has the usual controls and interface settings.

| I want to… | Where to go in the launcher |
| --- | --- |
| Sharpen text, change FPS or use the space around the notch | [Game → Display](Configuration-Graphics) |
| Try HDR, GPU sharing or DisplayLink | [Game → Experimental](Configuration-Graphics#macos-hdr-display-output) |
| Change how the camera moves | [Game → Input](Configuration-Trackpad) |
| Limit map storage or change the download source | [Game → Downloads & Storage](Configuration-Game-and-Interface#map-downloads-and-storage) |
| Stop the map marker or announce in chat | [Game → Start Messages](Configuration-Game-and-Interface#start-message-and-commander-marker) |
| Choose what opens or closes automatically | [General → Launcher or Steam Integration](Configuration-Game-and-Interface#steam-login) |
| Check for a newer app | [General → Updates](Updating-and-Uninstalling#in-app-updates) |
| Review reports and attachments | [Telemetry](Telemetry) |
| Find saves, clear cached maps or reset settings | [Maintenance](User-Data) |
| Check app, game and engine versions | [About → Version](Reporting-Bugs#find-version-information) |

For window mode and mouse capture, see [window and cursor behavior](Configuration-Game-and-Interface#window-and-cursor-behavior).

## Defaults for a new profile

A fresh setup starts windowed on **Low** graphics with **Interface Only** Retina, a **60 FPS** limit and the FPS counter visible. VSync stays on. The optional graphics effects in the launcher start off.

Trackpad controls are on, three-finger tilt and cursor locking are off. Your commander gets a shared start marker, but there’s no automatic all-chat message. In releases since 202612.26.0, [automatic crash and error reporting](Telemetry) default to on. Saved choices take priority; optional files default to off.

Updating keeps your saved choices, including an existing FPS limit. If you see the [startup warning](Configuration-Game-and-Interface#first-launch-warning) again, that doesn’t mean the update reset your settings.

## Applying changes

| When | What you can change |
| --- | --- |
| While playing | Switch between **Interface Only** and **Full Retina**, change FPS, trackpad settings, MetalFX, HDR, GPU sharing and DisplayLink. |
| Before the next match | Choose your start message and marker. |
| After quitting the game, with the launcher open | Switch Retina to or from **Off**, change Notchful Fullscreen, ZkLib CDN Downloads or Steam login. Start the game again afterward. |
| With a full app restart | Follow the [telemetry instructions](Telemetry#reporting-controls) when changing the master switch. |

If a control stays dimmed, [check what’s running](Troubleshooting#a-display-setting-does-not-apply). Older releases can have different labels and fewer options.
