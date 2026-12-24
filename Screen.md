# Screen

The Screen tab of the [[Manager]] is where the player's screen is set: what the display draws on, whose the screen is, and the settings the display reads, with what Glass suggests for them. Where [glass-evo](https://github.com/foonerd/glass-evo/wiki) is installed, the Glass interface, the same tab hands the screen to it and back, sets how it looks, and says what the Face tab and Anymote show. What the player has for a screen is described on the Status tab, in its Screen section, a button away from here.

| On this page | |
| --- | --- |
| [What the player has](#what-the-player-has) | What the Manager reads of the screen, and what it suggests. |
| [A picture of the screen](#a-picture-of-the-screen) | What the display shows now, as a picture. |
| [Whose the screen is](#whose-the-screen-is) | The kiosk's or Glass's, by fact. |
| [The settings](#the-settings) | Rotation and pointer, on a screen that is Glass's. |
| [Touch](#touch) | The mapping from the panel to the picture, and calibration. |
| [A screen with no kiosk](#a-screen-with-no-kiosk) | What the display does when the screen is its own. |
| [With glass-evo](#with-glass-evo) | The screen's owner, the face size, the look. |
| [The Face tab and Anymote show](#the-face-tab-and-anymote-show) | What each of the three choices means. |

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

## Whose the screen is

The screen is drawn by fact, never by choice. The kiosk, the Touch Display plugin's browser or the one an image ships, is the player's interface on the screen, at times the only way into the player, and Glass never takes it away by itself. The plugin reads the fact at every start and then every two seconds while the display draws on the screen itself, every five otherwise: an X server up, the kiosk unit running, starting or enabled at boot, the Touch Display or the Display Configuration plugin running or starting (its enabled flag alone counts only in the first two minutes after Glass starts, when plugins come up one after another at boot), a panel connected.

| The fact | The screen is | The display |
| --- | --- | --- |
| A kiosk runs, is on its way, or is enabled | the kiosk's | draws on the kiosk's X server as a screensaver over it, and leaves once the music has stopped and the persist time has passed. The tab shows no screen controls. |
| No kiosk at all, no X server, a panel connected | Glass's | draws on the screen itself through the kernel's KMS/DRM, stays on it, and turns the picture itself. The controls below apply. |
| The screen was handed to glass-evo on an x86 player | Glass's, through an X server brought up for it | draws on that X server, alone on it, stays on it and turns the picture itself. The controls below apply. |

The moment a kiosk comes back, the display steps aside, and starts the kiosk again if it failed against the display in between.

The tab says it in plain words at the top: what the display draws on now, as it reported when it opened the screen, or what it will draw on when it starts; and whether the screen is Glass's or the kiosk's. The facts behind that, the kiosk service, the X server, the two plugins, are on the Status sheet.

## The settings

| Setting | Values | What it does |
| --- | --- | --- |
| Rotation | 0, 90, 180, 270 | The picture and touch turned clockwise on a screen no X server turns: the panel's own turn, applied where Glass draws the panel itself (KMS, or an X server of its own); under a kiosk's X server the server turns the screen and this stays unapplied. The same angle the Touch Display plugin uses; the probe suggests it from the panel's shape, the Touch Display plugin's angle, or the kernel command line the Pi Screen Setup plugin writes. Shown when the screen is Glass's. |
| Pointer | Auto, Shown, Hidden | Whether the pointer is drawn on the player's window. Auto shows it with a mouse and hides it with a touch panel alone, resolved from what the player has at every save and at every start. Shown when the screen is Glass's. |

The display starts again with a change.

Rotation, pointer and touch are not on the tab while the kiosk is the player's interface: the Touch Display plugin or the Display Configuration plugin running or starting, the kiosk unit running or enabled at boot, an X server of the kiosk's up, or no panel connected. The kiosk's own settings turn its screen there.

The keys, in the display's configuration: `screen.driver`, `screen.rotation`, `screen.pointer` (the choice) and `screen.pointer.shown` (what the plugin resolved); with glass-evo, `face.size` and the `face.<name>` keys the look panel writes. The [[Manager-API]] page has the routes.

## A picture of the screen

**Picture of the screen** on the same tab asks the player's own display for the window's pixels as it shows them, at its next frame, and shows the picture under the button: for a report, or a look at a screen out of sight. It works on any screen the display draws on, the kiosk's X server or KMS alike, and for the glass-evo face as much as for a theme. While the kiosk alone is on the screen, or nothing plays and the display has left, there is no display to ask, and the tab says so. The picture is the display's own frame as drawn, the backdrop included, as the eye sees it: on a screen set turned the picture comes upright. The kiosk's page is never in it.

## Rotation with the display plugins

Two plugins may turn a screen before Glass draws on it: the **Touch Display** plugin on a Pi (its angle, through the kiosk's X server) and **Display Configuration** on x86 (an output's orientation through the X server, a touch matrix and a resolution in `/etc/X11/xorg.conf.d`, the boot console too), and on a Pi the **Pi Screen Setup** plugin writes the panel's turn into the kernel command line (a `rotate=` in its `video=` entry). Glass sits on whatever they set; it never fights a turn the system made. Every case:

| The screen | Who turns it | What Glass does | What to set |
| --- | --- | --- | --- |
| The kiosk's X server, any platform, with or without a plugin | The X server, as the Touch Display or Display Configuration plugin set it (or nobody, when none is on) | Draws over the kiosk's X as it stands; its own Rotation is not applied; touch is the X server's | Nothing in Glass; the plugin's own rotation and touch settings |
| Glass's own X server (x86 without a kiosk) | Nobody: both plugins bring the kiosk, so neither is on when the screen is Glass's | Turns the picture and the touch by its Rotation | Rotation to the panel's turn |
| Glass's own X server with Display Configuration's files left behind (the plugin off, its files under `/etc/X11/xorg.conf.d` still) | The files, applying a touch matrix or a resolution made for the plugin's turn | Draws by its Rotation; Find a problem notes the files | Turn the plugin on, or remove its files |
| The screen itself (KMS, a Pi with glass-evo on the screen) | Nobody: no X server runs | Turns the picture and the touch by its Rotation | Rotation to the panel's turn: the probe suggests the Touch Display plugin's angle, else the kernel command line's turn (Pi Screen Setup), else 270 for a portrait panel |

The picture of the screen (above) comes upright in every case, turned back by the Rotation Glass applied.

## Touch

How a finger's place on the panel becomes a place on the picture, set on the same tab:

- **As the panel reports**: right for most panels, and the default.
- **Swap or mirror**: for a panel whose touch frame is swapped or mirrored against the picture, three switches, applied in that order: swap the axes, mirror left and right, mirror top and bottom.
- **Calibrated**: for a panel that reports something else. **Calibrate on the screen** puts five targets on the player's screen, one after another, the four corners and the centre; touch the centre of each once. The display reads where the finger really was, computes the map that puts each touch on its target with the least error, keeps it, and uses it from that moment. The tab says when it is done and the worst error left in pixels, or why it could not fit: touches that do not fit one map, or none arriving within a minute and a half. Only touches made while the targets are on the screen count, and a map whose worst miss is more than a twentieth of the screen's diagonal is refused, the error shown and the mapping in force kept: calibrate again, touching the centre of each target.

Behind all three is one matrix of six numbers in the display's configuration, `touch.matrix` (`a,b,c,d,e,f`, the two rows of an affine map), applied to a finger's share of the panel before the rotation of the screen, so calibrate in the orientation you use. `touch.mapping` names which of the three is in force, `touch.swap`, `touch.flip.x` and `touch.flip.y` the switches, and `touch.calibrated` the matrix the wizard found, kept even while another mapping is chosen.

## A screen with no kiosk

On a player with a panel and no kiosk at all, no Touch Display plugin, no kiosk unit from the image, the screen is Glass's: the display draws on it through KMS/DRM, no X server involved, which on a Raspberry Pi 5 with the same theme and music means about 300 MB less in use than the same player with the kiosk, and the display's own cost unchanged. The picture is drawn in the panel's own orientation and turned by the rotation; touch is turned the same way.

When the screen is Glass's, the display never leaves it:

- **After a stop or a pause** it stays: the persist time passes as it is set on the settings page, with its countdown where that is chosen, and then the theme stands still on the screen, its meters at rest, until the player plays again. The console never shows.
- **A touch outside a control does nothing**, where under a kiosk it would end the screensaver.
- **A player standing still is drawn fifteen times a second**: three seconds after the player last played or the screen was last touched the display slows down, and it is back at its full rate with the next touch or the next note.
- **The display is started with the plugin** and started again whenever it is found gone. A display that dies as it starts is tried again after a wait that doubles each time, from a second up to a minute, so a screen it cannot open does not fill the player's log. The tries after the first ask the graphics libraries for their own words, and the log names what would not load.
- **It steps aside** the moment a kiosk wants the screen.

The card the screen is on is told to SDL by the display: the card of the connected connector, the first by name where two screens are connected, the same at every start. Left to itself SDL found the card or not by the order the system listed its cards in, which changes from one boot to the next, and a Raspberry Pi with its panel on DSI ended with "kmsdrm not available" after one boot and drew after another. `SDL_KMSDRM_DEVICE_INDEX` in the display's environment names another card.

Drawing on the screen itself needs three libraries: SDL2, EGL and OpenGL. A player with a kiosk has them through its X server; a player without one may not. The plugin's installer brings what is missing, which needs the player on the internet when Glass is installed, and says so when it could not.

Whether those libraries work on this player's screen is said on the status sheet, in the Screen section's **Graphics** row: whether drawing on the screen itself works and who renders, the GPU or the processor in software, the screen's kernel driver and connector, what the kiosk's X server says of itself, and Mesa's version. `glass --probe-graphics` on the player prints the same as one line, step by step. A screen with a KMS driver of any kind is drawn on, DSI, HDMI, DPI, an SPI panel or a USB display, by the GPU where Mesa pairs the screen's driver with it and in software where it does not; a screen with a framebuffer driver only is not, and stays the kiosk's.

`GLASS_GRAB=/path.png` in the display's environment writes the picture as shown, after the first frames, so a screen can be checked from a terminal.

## With glass-evo

[glass-evo](https://github.com/foonerd/glass-evo) is the Glass interface for the player's own screen: Glass's display with a face over it, a bar of controls, a clock, a date and a forecast, in the kiosk's place. It is got on the Manager's System tab, and nothing changes on the screen until the screen is handed to it here. On a player without it nothing of this section shows, and the kiosk stays the interface.

<p align="center"><img src="images/manager-screen.png" width="720" alt="The Screen tab with glass-evo on the screen: the owner, the face size, what the Face tab and Anymote show, rotation and pointer"></p>

With glass-evo installed the tab shows four more things:

- **The screen's owner**: the kiosk, or glass-evo. **Use glass-evo on the screen** hands the screen over; **Give the screen back to the kiosk** restores exactly what the take changed. Each asks once before it goes.
- **Face size**: Normal, Large (for a hand at arm's length) or Car (for a glance while driving). It scales every piece of the face together.
- **The Face tab and Anymote show**: whether the browser views carry glass-evo's face. It has [a section of its own](#the-face-tab-and-anymote-show) below.
- **How the screen looks**: a row of looks to choose from, a likeness of the screen, and a section each for Colours, Backgrounds, Clock, Date and Buttons. The clock has a face: in type, in 7 or 16 segments, a flip clock, or a dial with hands (Station, Numbers, Roman numerals, Marks only), each with its own colours behind "More"; the likeness shows it drawn by glass-evo itself. A size set here for the clock or the date is drawn as set, from half to four times the look's own: a clock can fill the screen and run over its edges. The buttons go from half to two and a half times, and their bar never takes more than a third of the screen. The likeness is the player's screen with the theme's frame on it as the display places it: the frame is the theme on show's size, the one every view lays the face out on, fitted to the screen with its shape kept or pixel for pixel, centred or at the position set on the Appearance tab, and cropped where it runs past the screen. The screen's edge and the frame's edge are green hairlines, the safe margins, laid over everything the likeness draws; what lies between them is what the screen shows, so a clock that runs over the frame's edge on the screen runs over it here too, and a 16:10 theme on a 16:9 screen shows its cut or its bars as they are. The **Safe margins** switch under the likeness hides them; it is on unless turned off, and the browser remembers the choice. In the Backgrounds section, **Screen off after** (minutes) turns the screen black after that long with nothing playing and no touch, for a screen that must not show the same picture for hours; a tap or music wakes it; 0, the default, never; **Over, milliseconds** is the fade it goes and comes back with, 500 unless said; **When the player stops** is whether the idle screen comes at once or after the plugin's persist period.

<p align="center"><img src="images/look-screen-off.png" width="640" alt="The Backgrounds section with Screen off after and Over, milliseconds"></p>

The Backgrounds section ends with **Guard against burn-in**, for OLED and plasma panels, off unless turned on: the clock, the date and the forecast, with their glass, shift as one by up to **Shift, pixels** (1 to 16, 6 unless set) every **Every, minutes** (1 to 30, 3 unless set), so no bright pixel stands still for long. The picture behind them does not move. The same keys (`idle.guard`, `idle.guard.px`, `idle.guard.every`) reach the Face tab, Anymote and the likeness, which shift too, each on its own clock; the Status tab's glass-evo section says whether the guard is on, and Find a problem notes it under the face and look symptoms.

The clock can stand on a **grid**: nine cells above the buttons, three rows by three columns in equal thirds. In the Clock section, "On the grid" is nine cells to press, one for a cell and then another for the block between them (the middle row for a flip clock, the lower right four for a dial); "As the look places it" takes the clock off the grid again. "Inside its cells" is where the clock stands in what it occupies, and "Margin" the room between its glass and the sides of its cells it is aligned to, in units of a 720th of the height: 20 unless said, 0 for the corner. A size the look comes with is fitted to the cells; a size you set is yours and runs over them, over the side it is aligned to, so that "top" always moves a large clock up and "left" always left. The likeness draws the clock in its cells as the screen does. The glass-evo wiki's [Face themes](https://github.com/foonerd/glass-evo/wiki/Face-Themes#the-clock-and-the-date-on-the-grid) page has the keys.

<p align="center"><img src="images/look-clock-grid.png" width="720" alt="The Clock section with On the grid, Inside its cells and Margin, and the likeness drawing the clock in its cells"></p>

The date stands on the grid the same way: the Date section has its own "On the grid", "Inside its cells" and "Margin", and "As the look places it" takes the date off the grid again, back to the look's own place; "Where" (top of the screen, above or below the clock) shows while the date is off the grid. The clock and the date on the same cells with the same alignment share one glass, the clock above the date. The likeness is drawn by glass-evo itself in every piece: the date and a clock in type are set in the look's own font, as the screen sets them, so what the likeness shows is what the screen shows.

<p align="center"><img src="images/look-date-grid.png" width="720" alt="The Date section with On the grid, Inside its cells and Margin, and the likeness drawing the date across the top row over a flip clock"></p>

The screen can show **today's forecast** for a place of your choosing. The Forecast section has the switch, a place found by name (type a town or a city, press Search, pick it from the list; "Turn off" clears it), the degrees in °C or °F, and the reading as the player holds it, with the "Weather data by" credit naming the source that served it. The Manager asks Open-Meteo every half hour once a place is set, keeps the reading across restarts and drops one older than three hours; nothing is asked before a place is set. Each reading goes to every display with the moment it ends, and a display lets go of it at that moment by its own clock: the player's screen, a remote and a browser page alike, also one whose player has been switched off and can no longer tell it. When Open-Meteo cannot be reached (a network that blocks it, an error, a timeout) MET Norway is asked in the same breath and serves the reading, the credit and the Status tab's Forecast row naming it, and the place search falls back to OpenStreetMap's Nominatim; the next half hour asks Open-Meteo again. Both sources are free, without a key, and ask for the credit; the player identifies itself to them as Glass. On the face the forecast is a sky, the temperature now, a sky, and today's low and high, drawn by glass-evo. It stands on the grid as the clock and the date do, with its own "On the grid" (the bottom row across the three columns unless you move it), "Inside its cells", "Margin" and size, and behind More its own colour, strength and background, from the look's Colours as every piece's. On the same cells as the clock or the date it shares their glass. The likeness draws it from the player's own reading, so it shows nothing until a place is chosen, on the likeness as on the screen. The glass-evo wiki's [Face themes](https://github.com/foonerd/glass-evo/wiki/Face-Themes#the-forecast) page has the keys.

<p align="center"><img src="images/look-forecast-grid.png" width="720" alt="The Forecast section with the place, the degrees, On the grid, Inside its cells and Margin, and the likeness drawing the forecast across the bottom row"></p>

The Forecast section has **What it shows**: today as a line, the next 24 hours every 2, 3, 4 or 6 hours, or the week. Today shows the weather now with NOW under its temperature and the day's lowest and highest with MIN and MAX under them; the hours and the week stand as columns in the forecast's cells, each its time, its sky and its temperature, the week each day's low and high. While it shows the week the section has **Today**, the weather now with the week: "Leads the week" sets the sky now large before the days and the temperature now in today's column; "A column before the week" adds a column of its own, NOW, with the sky and the temperature now; "A line above the week" sets today's line over the days; "None" leaves the week as it is, and is how it comes. The first two make the forecast about a column wider, the third about twice as tall. While the reading holds no temperature now the week shows as it is. The Manager asks for the hourly forecast beside the daily one in the same half-hourly request. The forecast's size sets the numbers of today's line and the skies of the columns; a size you set is yours and runs over the cells and the screen, as every piece's does.

<p align="center"><img src="images/look-forecast-span.png" width="720" alt="The Forecast section with What it shows set to the next 24 hours every 2 hours, and the likeness drawing twelve columns across the bottom row"></p>

The Forecast section has a **Heatmap**: every temperature the forecast shows in the colour of its degree, numbers only, from "Cold" at −10 °C, through the forecast's own colour at 12 °C, to "Warm" at 30 °C, each a colour of your own, blue and red unless said. "Also the week's days" colours the week's lows and highs too; "Also the date" sets the date in the colour of the temperature now, with the date's own colour in the middle of the scale. Every switch is off unless the look says. The glass-evo wiki's [Face themes](https://github.com/foonerd/glass-evo/wiki/Face-Themes#the-forecast) page has the keys.

<p align="center"><img src="images/look-forecast-heat.png" width="720" alt="The Forecast section with the Heatmap on, its Cold and Warm colours and the two switches, and the likeness drawing the temperatures in the colour of their degree"></p>

The Forecast section has three more switches. **Skies in colour** (on unless the look says): a yellow sun, red when scorching, a pale moon, clouds and fog in greys, drizzle and rain in blues, white snow, the storm dark with a yellow bolt, heavy weather murkier; off, every sky is in the forecast's colour. **Skies move** (on unless the look says): each sky keeps its shape and gains one small motion at its own pace, and the likeness moves with the screen while the panel is on show; off, every sky stands still and nothing about the screen's refresh changes. **Thunder flashes** (off unless the look says) lights the bolt and the cloud for a tenth of a second every eight to twenty seconds. The glass-evo wiki's [Face themes](https://github.com/foonerd/glass-evo/wiki/Face-Themes#the-forecast) page has the keys.

<p align="center"><img src="images/look-forecast-skies.png" width="720" alt="The Forecast section with Skies in colour, Skies move and Thunder flashes, and the likeness drawing the week's skies in colour"></p>

The **picture when nothing plays** reaches the Face tab, [[Anymote]] and the [[remote displays|Remotes]], behind the clock as on the player's screen.

The Backgrounds section has **When the player stops**: "The clock at once" (unless the look says) or "After the persist period", with which the screen glass-evo holds keeps the theme, with its countdown where the plugin's "Keep display active after pause/stop" says so, and shows the clock, the date, the forecast and the picture when that period ends. Kept with the look as every setting is.

<p align="center"><img src="images/look-idle-wait.png" width="720" alt="The Backgrounds section with When the player stops set to After the persist period"></p>

The Buttons section has, behind More, **Background** and **Background colour** as the other pieces have theirs: how solid the bar's glass is, as the Backgrounds section's How solid unless moved, and the bar's and the More sheet's colour, the look's unless said. How solid moves the forecast's background with the rest.

<p align="center"><img src="images/look-buttons-background.png" width="720" alt="The Buttons section with its More open: Colour, Strength, Background and Background colour"></p>
 After the looks stands a tile, **Picture when nothing plays**: a picture of your own, from `glass/backgrounds` on the player's share or uploaded there, shown behind the clock and the date in the theme's place while nothing plays (the glass-evo wiki's [Face themes](https://github.com/foonerd/glass-evo/wiki/Face-Themes#a-picture-when-nothing-plays) page has it with a picture). With more than one picture on the player, the Backgrounds section's **Pictures in turn** shows them all in turn, the chosen one first, each for **Change every** minutes, in the folder's order or **In random order**, with a **Transition** between them over so many milliseconds, and **Motion while a picture shows** for a slow drift and zoom, the Ken Burns way, which the Light and Minimal performance profiles hold off; off, the chosen picture shows alone. The pictures change on the player's screen, the Face tab, Anymote and the remotes without a restart. Where the theme on show brings a look of its own (a `face.txt` in its folder), a line under the looks says so, and the likeness shows that look over the chosen one with the adjustments over both. The glass-evo wiki's [Face themes](https://github.com/foonerd/glass-evo/wiki/Face-Themes) page describes the looks and how to make one.

<p align="center"><img src="images/screen-take-held-back.png" width="720" alt="The Screen tab where a take is held back: the reason the graphics check found, and the button to try anyway"></p>

The owner's lines and "The Face tab and Anymote show" are there wherever the component is. Face size and the look are shown where glass-evo has a binary for this player and the screen is its own or one it could hold. Where it could hold none, the tab says "This player has no screen glass-evo can draw on by itself" and offers no take.

### What a take does

- **What is turned off, and recorded.** The plugins that bring a kiosk, where they are installed and on: Now Playing, Touch Display and Display Configuration, each through the player's own plugin manager. Then the units behind the kiosk: `volumio-kiosk` and `getty@tty1`, the console that would show through an empty screen. Every change is recorded with what it was before, the tab lists what the take turned off, and giving the screen back restores each, in reverse order, where it is still as the take left it.
- **How the screen is held.** On a Raspberry Pi glass-evo draws on the screen itself, with no X server at all. On x86 the picture may reach the screen through X alone, the graphics card having no kernel driver, so there the kiosk and its browser are stopped and a plain X server is brought up in their place, with glass-evo as its only client; the way back stops it before the kiosk starts its own. The Screen tab says which it is.
- **No take where there is nothing to draw on.** A player with neither a screen the kernel drives nor an X server is told so, and nothing is turned off.
- **No take where the graphics do not work**. Where glass-evo would draw on the screen itself, the Manager asks first whether the player's graphics can: the display tries the steps without drawing, while the kiosk still has the screen. When they cannot, nothing is turned off and the tab says what was found, in the system's own words; **Try glass-evo on the screen anyway** is there for a check that should ever be wrong, and a failed try gives the screen back as below.
- **The screen goes back by itself.** While glass-evo owns the screen the kiosk is off, so the screen returns to the kiosk without being asked where glass-evo cannot hold it: it failed to start three times in a row (about ten seconds), its component is gone, or Glass was turned off or removed. An upgrade of Glass keeps the screen. The Screen tab says why it went back.
- **glass-evo is not removed while it owns the screen.** The System tab's Remove says so: give the screen back first.
- **Uninstalling Glass gives the screen back.** The uninstall restores, from its register and before it removes anything, what the take changed: the X server brought up for the face is stopped, the kiosk units started as they were, and the kiosk plugins the take turned off are noted for the next install to turn on. A player that went dark after an uninstall comes back to the kiosk by itself when a later release is installed, and the Status tab's Screen owner row says so.

While glass-evo holds the screen the display behaves as on [a screen with no kiosk](#a-screen-with-no-kiosk): it never leaves, and when the player stands still the theme stands with glass-evo's clock, date and bar over it. A clock that says the same and a bar nobody touches are not sent to the screen again at all.

Glass and glass-evo each name the least of the other they work with, and the Manager keeps to it on every install and upgrade. The status sheet's Screen section names the owner and what the last take changed.

glass-evo is verified on a Raspberry Pi 5 with a DSI screen and the Touch Display plugin, and on an x86 player; other screens are untried. The way back is on this tab, from any browser.

## The Face tab and Anymote show

The Manager's Face tab and [[Anymote]] are Glass's picture in a browser: the theme the player has on show, with its meters, drawn in the page by Glass's own engine. They are not a copy of the player's screen. What a kiosk shows on that screen, Volumio's interface or the Now Playing plugin's screen, never appears in them, whatever this setting says.

The setting decides one thing: whether glass-evo's face, its clock, its date and its bar of controls, is drawn over the theme in those pages.

| Choice | While glass-evo owns the player's screen | While the kiosk owns it |
| --- | --- | --- |
| **the Glass interface while glass-evo holds the player's screen** (as it comes) | the theme with the face over it | the theme alone |
| **the Glass interface, always** | the theme with the face over it | the theme with the face over it |
| **the theme alone** | the theme alone | the theme alone |

- **the Glass interface while glass-evo holds the player's screen** follows the owner of the player's screen, as the tab names it above. Once the screen is handed to glass-evo, the pages carry the face as the screen does. While the kiosk owns the screen, Glass's display there is the theme with no face, so the pages show the theme alone. On a player whose screen stays with the kiosk, this choice and "the theme alone" therefore show the same thing; they differ from the moment the screen is handed to glass-evo.
- **the Glass interface, always** puts the face in the browser whoever owns the player's screen. A phone or a tablet on Anymote is then a Glass interface by itself, with the player's own screen left to the kiosk.
- **the theme alone** keeps the face out of the browser, also while glass-evo owns the player's screen.

The line under the choice says which of the two the pages carry now. The choice is saved as it is made; an open page follows a change of it at once, and a change of the screen's owner within a few seconds.

<p align="center"><img src="images/anymote-glass-evo.png" width="720" alt="Anymote carrying the face: the theme with glass-evo's date, clock and bar of controls over it, the player standing still"></p>

With the face, a page shows what glass-evo shows on a screen: while the player stands still, the clock and the date with the bar of controls under them; while it plays, the theme alone until a touch or a click brings the bar, which leaves again by itself. The look and the sizes are the ones chosen for the player, a touch on a button acts on the player, and the clock tells the time of the device the browser runs on. It is drawn by glass-evo's own code, compiled for the browser.

The row is on the tab where a glass-evo that carries its face for a browser is installed. Without one the row is not shown and the pages show the theme alone. It does not depend on the player's own screen: a player whose screen glass-evo cannot hold still has the choice.

## When something is wrong

The [[Troubleshooting]] page has the cases: a portrait, cropped picture; no rotation, pointer or touch controls on the tab; nothing shown on a screen with no kiosk; touches landing in the wrong place; and glass-evo's.
