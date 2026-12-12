Open **Settings** in the graphical launcher to configure the app before starting Zero-K. These pages cover the macOS additions; Zero-K’s normal gameplay settings remain in the lobby and in-game menus.

| Launcher tab | What it covers |
| --- | --- |
| **General** | Launcher behavior, Steam integration and updates |
| **Game** | Display, trackpad, map downloads, start messages and experimental graphics |
| **Telemetry** | Reporting preferences and manual bug reports |
| **Maintenance** | User data and settings maintenance |
| **About** | App and component information |

| Page | What it covers |
| --- | --- |
| [Graphics and Display](Configuration-Graphics) | Retina modes, MetalFX, HDR, GPU sharing, DisplayLink, fullscreen and FPS |
| [Trackpad](Configuration-Trackpad) | Pan, zoom, tilt, sensitivity and momentum |
| [Game and Interface](Configuration-Game-and-Interface) | Start announcements, commander marker, cursor locking and Steam login |
| [User Data](User-Data) | Configuration paths, logs, downloads and backups |

## Defaults for a new profile

Before the lobby starts for the first time on each app version, a native
dialog repeats the warnings about this unofficial, experimental client and links to this project's issue tracker.
Choose **I Understand** to continue. Acknowledgments are
saved in `startup-warning-versions.json` in your Application Support data.

| Setting | Default |
| --- | --- |
| Lobby and game display | Windowed |
| Graphics preset | Low |
| Retina mode | Interface Only |
| FPS Limit | 60 FPS unless a value is already saved |
| Trackpad camera controls | Enabled |
| Three-finger tilt | Disabled; use Option + two fingers |
| Lock Cursor to Window | Disabled |
| Native FPS counter | Enabled |
| macOS HDR display output | Disabled |
| Experimental DisplayLink frame pacing | Disabled; toggle in Graphics (lobby) or Graphics → Display (game) |
| Game start warning and map marker | Warning off, map marker on; toggle separately in launcher **Settings → Game** |
| VSync | Forced on |

## Applying changes

Quit the running Zero-K game before enabling or disabling Retina or changing Notchful Fullscreen. You can switch between Interface Only and Full Retina while the game is running. MetalFX, HDR Output, GPU Resource Sharing, DisplayLink Frame Pacing, and trackpad toggles can be changed while the game is running. The start message settings apply when a match starts.

Updating the app preserves saved preferences. These defaults apply to a new profile, not every update.

If a setting is missing, compare your installed release with the wiki’s current-source instructions. Newer options may not be included in an older published build.
