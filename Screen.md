# Screen

The Screen tab of the [[Manager]] is where the player's screen is set: what the display draws on, whose the screen is, and the settings the display reads, with what Glass suggests for them. What the player has for a screen is described on the Status tab, in its Screen section, a button away from here. It matters most on a screen with no X server, where Glass draws through the kernel's KMS/DRM directly and turns the picture itself; under X the server does the turning and the tab says so.

## What the player has

When the Status tab opens the Manager reads the kernel and the system and says what it found in the sheet's Screen section, in plain words:

- **Drawn on**: what the display draws on now and through which renderer, or what it will draw on when it starts, and whose the screen is, Glass's or the kiosk's.
- **Kiosk**: the kiosk service as systemd states it and whether it is enabled at boot, whether an X server is up, and whether the Touch Display plugin (with the angle it has on file) and the Display Configuration plugin are on.
- **Screen settings** and **Touch mapping**: the rotation, the pointer as set and as resolved, the mapping in use, and the calibration as it stands.
- **Panels**: every connector the kernel knows, connected or not, with its native size; a panel taller than wide is named portrait by nature, which many small DSI and DPI panels are.
- **Inputs**: the touch panels, mice and keyboards by what they are, each with its event node. An HDMI remote arrives as a pointing device and is named as a remote, not a mouse.
- **Backlight**: each backlight with its brightness and its greatest.

**Refresh** on the Status tab reads it all afresh, after a mouse is plugged in or a plugin turned off, and **Copy as text** carries it into a report.

<p align="center"><img src="images/status-screen.png" width="720" alt="The Status tab's Screen section"></p>

From what it found the Manager suggests a rotation and a pointer, beside the controls on the Screen tab: a portrait panel suggests the angle the Touch Display plugin has on file, or 270 when it has none, the way the common panels are mounted; a mouse suggests the pointer shown, a touch panel alone suggests it hidden.

## The settings

The screen is drawn by fact, never by choice. The kiosk, the Touch Display plugin's browser or the one an image ships, is the player's interface on the screen, at times the only way into the player, and Glass never takes it away. The plugin reads the fact at every start and every two seconds: an X server up, the kiosk unit running, starting or enabled at boot, the Touch Display or the Display Configuration plugin running or starting (its enabled flag alone counts only in the first two minutes after Glass starts, when plugins come up one after another at boot), a panel connected. While the kiosk runs or is on its way, Glass draws on X as a screensaver over it, and the tab shows no screen controls. Only when no kiosk uses the screen at all is the screen Glass's: the display draws on it through KMS/DRM, stays on it, and the controls below apply. The moment the kiosk comes back, the display steps aside, and starts the kiosk again if it failed against the display in between.

The tab says it in plain words at the top of the settings: what the display draws on now, as it reported when it opened the screen, or what it will draw on when it starts; and whether the screen is Glass's or the kiosk's. The facts behind that, the kiosk service, the X server, the two plugins, are on the Status sheet.

<p align="center"><img src="images/manager-screen.png" width="720" alt="The Screen tab: what the display draws on and whose the screen is"></p>

| Setting | Values | What it does |
| --- | --- | --- |
| Rotation | 0, 90, 180, 270 | The picture and touch turned clockwise on a screen no X server turns; the same angle the Touch Display plugin uses. Shown when the screen is Glass's. |
| Pointer | Auto, Shown, Hidden | Whether the pointer is drawn on the player's window. Auto shows it with a mouse and hides it with a touch panel alone, resolved from what the player has at every save and at every start. Shown when the screen is Glass's. |

The display starts again with a change.

The keys, in the display's configuration: `screen.driver`, `screen.rotation`, `screen.pointer` (the choice) and `screen.pointer.shown` (what the plugin resolved). The [[Manager-API]] page has the routes.

## Touch

How a finger's place on the panel becomes a place on the picture, set on the same tab:

- **As the panel reports**: right for most panels, and the default.
- **Swap or mirror**: for a panel whose touch frame is swapped or mirrored against the picture, three switches, applied in that order: swap the axes, mirror left and right, mirror top and bottom.
- **Calibrated**: for a panel that reports something else. **Calibrate on the screen** puts five targets on the player's screen, one after another, the four corners and the centre; touch the centre of each once. The display reads where the finger really was, computes the map that puts each touch on its target with the least error, keeps it, and uses it from that moment. The tab says when it is done and the worst error left in pixels, or why it could not fit: touches that do not fit one map, or none arriving within a minute and a half. Only touches made while the targets are on the screen count, and a map whose worst miss is more than a twentieth of the screen's diagonal is refused, the error shown and the mapping in force kept: calibrate again, touching the centre of each target.

Behind all three is one 3x3 matrix in the display's configuration, `touch.matrix`, applied to a finger's share of the panel before the rotation of the screen, so calibrate in the orientation you use. `touch.mapping` names which of the three is in force, `touch.swap`, `touch.flip.x` and `touch.flip.y` the switches, and `touch.calibrated` the matrix the wizard found, kept even while another mapping is chosen.

## A screen with no kiosk

On a player with a panel and no kiosk at all, no Touch Display plugin, no kiosk unit from the image, the screen is Glass's: the display draws on it through KMS/DRM, no X server involved, which on a Raspberry Pi 5 with the same theme and music means about 300 MB less in use than the same player with the kiosk, and the display's own cost unchanged. The picture is drawn in the panel's own orientation and turned by the rotation; touch is turned the same way. `GLASS_GRAB=/path.png` in the display's environment writes the picture as shown, after the first frames, so a screen can be checked from a terminal.

When the screen is Glass's, the display never leaves it: after a stop or a pause it shows the persist countdown as before and then black, not the console, and it stays on the screen with the player stopped, so the screen is never empty; a touch outside a control does nothing there, where under a kiosk it would end the screensaver. The display is started with the plugin and started again whenever it is found gone, and steps aside the moment a kiosk wants the screen.

The [[Troubleshooting]] page has the cases: a portrait, cropped picture; KMS/DRM refused; nothing shown; touches landing in the wrong place.

## With glass-evo

[glass-evo](https://github.com/foonerd/glass-evo) is the Glass interface for the player's own screen: Glass's display with a face of controls over it, in the kiosk's place. From 0.7.97 the plugin carries its side of it, and on a player that has the glass-evo component the Screen tab shows three more things; on a player without it nothing of this shows and the kiosk stays the interface.

- **The screen's owner**: the kiosk, or glass-evo. Handing the screen to glass-evo turns the kiosk and the plugins that run one off and records each change; giving it back restores exactly what was changed. Each asks once before it goes.
- **Face size**: normal, large for a hand at arm's length, car for a glance while driving.
- **How the screen looks**: a row of looks to choose from, a likeness of the screen, and the adjustments a section for each part. A size set here, of the clock, the date or the buttons, is drawn as set (from glass-evo 0.1.13): a clock can fill the screen and run over its edges, and the likeness shows it. From 0.8.12 with glass-evo 0.1.15 the clock has a face: in type, in 7 or 16 segments, a flip clock, or a dial with hands (station, numbers, Roman numerals, marks only), each with its own colours behind "More", and the likeness shows it drawn by glass-evo itself. The glass-evo wiki's [Face themes](https://github.com/foonerd/glass-evo/wiki/Face-Themes) page describes the looks and how to make one.
- **What the Face tab and Anymote show** (from 0.8.10, with a glass-evo that carries its face for a browser, 0.1.14 or later): what the player's screen shows, the Glass interface always, or the theme alone. An open page follows the choice at once.

The status sheet's Screen section names the owner and what the last take changed.

On a screen that is the display's own, a player standing still is drawn fifteen times a second (from 0.8.2): three seconds after the player last played or the screen was last touched the display slows down, and it is back at its full rate with the next touch or the next note. A clock that says the same and a bar nobody touches are not sent to the screen again at all.

From 0.8.0 the component is got on the Manager's System tab, and three things hold on every take:

- **How the screen is held.** On a Raspberry Pi glass-evo draws on the screen itself, with no X server at all. On x86 the picture may reach the screen through X alone, the graphics card having no kernel driver, so there the kiosk and its browser are stopped and a plain X server is brought up in their place, with glass-evo as its only client; the way back stops it before the kiosk starts its own. The Screen tab says which it is.
- **No take where there is nothing to draw on.** A player with neither a screen the kernel drives nor an X server is told so, and nothing is turned off.
- **The screen goes back by itself.** While glass-evo owns the screen the kiosk is off, so the screen returns to the kiosk without being asked where glass-evo cannot hold it: it failed to start three times in a row, its component is gone, or Glass was turned off or removed. An upgrade of Glass keeps the screen. The Screen tab says why it went back.

glass-evo is a preview: verified on a Raspberry Pi 5 with a DSI screen and the Touch Display plugin, and on an x86 player; other screens are untried. The way back is on this tab, from any browser.

From 0.7.99 the display can be told, by `GLASS_SCREEN_OURS=1` in its environment, that the X server it draws on is there for it alone, with no kiosk on it. It then treats that screen as one it draws on itself: it stays on it, shows black after the countdown, and turns the picture itself. The plugin says so only for an X server it brought up for glass-evo; under a kiosk's X server nothing changes.

