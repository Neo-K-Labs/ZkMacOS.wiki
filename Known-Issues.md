The port is experimental. Local build/native checks do not establish that every effect, display configuration, match, or long session works correctly.

| Area | Current limitation |
| --- | --- |
| Multiplayer and long sessions | Broader full-match synchronization, stability, memory and power validation is still needed |
| Optional graphics effects | Some geometry-shader selection effects, Xray glow, nightvision and deferred-widget shutdown paths need compatibility work; complete GL 4.6 feature support is not claimed |
| Invisible Chili panel backgrounds | Reported during some live multiplayer joins/rejoins; replay tests have not established the same failure or a root cause |
| DisplayLink | Experimental and off by default; early static/replay measurements sometimes regressed |
| GPU sharing, MetalFX and HDR | Hardware- and workload-dependent; successful feature checks do not guarantee higher FPS or lower power |
| Multiple displays and notch behavior | More display-rate, density, disconnect, fullscreen and UI-scale testing is needed |
| Installation | No Developer ID/notarization; installation on additional supported Macs without developer dependencies still needs broader testing |

Use [Troubleshooting](Troubleshooting) for comparisons and [Reporting Bugs](Reporting-Bugs) for useful evidence. For the detailed validation backlog and reproduction notes, see [Development Validation](Development-Validation).
