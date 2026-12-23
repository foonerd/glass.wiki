# Troubleshooting

Start at the [[Manager]]'s Status tab. **Find a problem** there asks what is wrong and runs the checks the Manager can run itself: is the player playing, is the display on the screen and did it die, does the audio tap head the sound path and is what plays measured, are the controls on and is there a panel to touch, whose is the screen and is it turned as the panel suggests, are remote displays served and receiving, did the display lower its frame rate, and glass-evo's own: is it installed and does it work with this Glass, does it hold the screen with a display started after its install and with its own binary, which module do the views and the look panel draw with, are the look and the picture chosen there, is a place set and its reading fresh, when does the clock come after a stop, does the look show the buttons, what does the player offer to browse, and did the last install go through or was it refused for the pair. It lists the likely causes first, then what is worth knowing, then what it checked and found right, each with a button to the tab where it is set; most of this page is those checks in words. When that does not settle it, **Make a report** under the findings captures the problem and builds the report to post; [Reporting a problem](#reporting-a-problem) has the steps.

<p align="center"><img src="images/status-find-a-problem.png" width="720" alt="Find a problem on the Status tab: the findings for a symptom"></p>

The sheet below it says whether the display is up, which theme is on show, whether what plays is measured, which displays and remotes are connected, and the last problems Glass wrote to the journal. The System tab's Logging panel shows the last three hundred lines Glass wrote and downloads a thousand as a file for a report; set the level to Info or Verbose there first, reproduce, then download. Most questions end there. The [[Logging]] page has the levels and what each line means.

<p align="center"><img src="images/manager-status.png" width="720" alt="The Status tab"></p>

A picture of the screen as the display draws it is one press on the Screen tab, **Picture of the screen**, for a report or a look at a screen out of sight; it comes from the player's own display, so there is none while the kiosk alone is on the screen. When asking for help, make a report there. For a quick question the sheet alone will do: "Copy as text" puts the whole sheet on the clipboard, with the findings of a diagnosis when one was run, or take a screenshot of the tab. The player's addresses stay hidden unless "Reveal addresses" is pressed first; a question about reaching the player from a phone is the one case that needs them.

## Installing

| Symptom | What to do |
| --- | --- |
| `volumio plugin install` ends with `mv: target '/tmp/plugins/glass.zip': No such file or directory` | The downloaded zip sits inside the folder being installed. The command compresses the folder into a zip and moves every zip it finds; remove the downloaded one from the folder, or unpack it from the parent directory as the [[Quick-Start]] shows. |
| The installer says PeppyMeter Screensaver is enabled | Disable that plugin first, then install Glass; Glass takes its themes and settings over, the themes copied into its own folder, that plugin's folder left as it was. |
| Glass is installed but stays disabled | The same: PeppyMeter Screensaver is still enabled. The settings page offers to disable it. |
| The installer says the player runs another Volumio than 4 | Glass runs on Volumio 4 (Debian bookworm) and nothing else. The sentence names the Volumio and the Debian the player says it runs, read from its `/etc/os-release`. Nothing was downloaded and no release is at fault: the cure is Volumio 4 on the player. |
| The installer says the player's openssl cannot check the signature a release carries | The check needs OpenSSL 3.0 or later, which Volumio 4 has; the sentence names the version found, and `openssl version` on the player shows it. Nothing was downloaded, and nothing says a release is bad. |
| The installer says a zip "did not come out whole" | The release is unpacked on the player's storage, in `/data/glass-installer`, to be checked, and there was no room for it; the sentence says how many bytes came out and how much room is left, and `df -h /data` shows the room. Nothing says the zip is bad. Make room on the player's storage, then run the installer again. |
| The installer says a zip could not be written or copied to `/tmp/plugins` | `/tmp` is the player's memory, and the zip lies there for the player's plugin manager to take; the sentence says how much room is left, and `df -h /tmp` shows it. Nothing says the release is bad. Restart the player and run the installer again before anything else fills `/tmp`. |
| The installer says `/data/glass-installer` could not be made | The release is unpacked there to be checked, so `/data` must be the `volumio` user's to write, as it is on a Volumio player; `ls -ld /data` shows whose it is. Nothing says the zip is bad. |
| A folder `/data/glass-installer` on the player | A run of the installer that lost power left it; a run that is cut off any other way removes it. The next run of the installer clears it, and it can be removed by hand. |
| After the one-line install Glass is listed but off, and its manager does not answer | The installer waits for the player's record of Glass as enabled before it restarts the player; an installer fetched earlier restarted first, which a fast player (x86) lost. Turn Glass on under Settings, Plugins, Installed Plugins. |

## Play here is silent or missing

Find a problem has a symptom for it, **Play here is silent or missing**, and says which of these it is:

| Finding | What to do |
| --- | --- |
| Play here is off | The Manager's System tab, **Play here**: the switch. Off, the pages hide the button and the player refuses the sound. |
| The sound server is missing from this build | The plugin zip did not carry `bin/<arch>/outcast-lite`; install Glass again from a release. |
| The player plays but the tap writes no audio ring | The tap is not in the ALSA chain yet (restart the player), or its snippet lacks `audio 1`, which Glass's own snippet carries. |
| The sound server failed | The journal has its words under `glass: play here`; the next tap of the button starts it again. |
| A DSD stream plays | One-bit audio is not sent; it plays on the player only. |
| Every listener slot is taken | Eight listen at once; the ninth is told so. |
| The page says this browser cannot play the rate | A 176.4 or 192 kHz stream some browsers refuse: set **Sends up to** on the System tab to 96 or 48 kHz. |
| A remote display is silent | Its own page ([[Remotes]]) has the switch under **Play here** and a Status row that says why: off on the player (this switch), not reachable (the Manager's port from the remote's machine), no audio output here (the remote's machine has no audio device SDL can open), plays on the player only (DSD), too many listeners. The remote's log carries the same line once per change. |
| A Linux remote does not play bit-perfect through the device named | The Status row says why and the sound went through the system's output instead: the device is held by the system's sound server (PulseAudio or PipeWire own `hw:` devices while they run; name the device they expose, or stop them for the remote), the device cannot take the stream's rate or width (the row names the shape), or the machine has no `libasound.so.2`. |

The sound reaches the page over the Manager's port alone; a page that opens Anymote at all can take it, and a phone keeps playing with its screen locked.

## The movie's picture does not show

Find a problem has a symptom for it, **The movie's picture does not show**, and says which of these it is:

| Finding | What to do |
| --- | --- |
| The picture is off | The Manager's Video tab, **Show the picture of a video file**; the settings page has the same switch. |
| Held off by the performance profile | Light and Minimal hold it off, since their boards cannot decode a movie beside the meters; Standard or Full on the System tab lets it through. |
| No decoder on the player | The image carries no `ffmpeg`, and the player's own decoder has not landed yet: the player fetches it by itself when the picture is wanted and tries again an hour after a failure; the Video tab's **Fetch the decoder** fetches it now, and the Status tab's Movie row says what stands. A player that cannot reach GitHub, or reaches it too slowly, takes the decoder from a file: the Video tab names the file, and the System tab's Install from a file, turned on, has "Choose the decoder's archive" and "Install the decoder". Until then it shows the picture through the image's own ffmpeg where the image has one. |
| "That is not the file this player takes" when installing the decoder from a file | The player takes one file alone: the decoder's archive for its own architecture, of the version this Glass names, a `.tar.gz` as GitHub publishes it, which the message and the box name. The Windows and Android zips travel inside the remotes, the sources are not installable, and an archive for another architecture or of another version is refused. "Not the release as published" is a file whose signature does not hold: download it again. |
| The picture shows through the image's own ffmpeg | A note, not a fault: the player's own decoder, evovpeg, is built for the player and verified; fetch it on the Display section and the display takes it. |
| The meter on show gives the picture no box | A theme shows the picture only where its meter names `video.pos` and `video.dimension` ([[Meters-Reference]]); choose such a theme or add the keys to this one. |
| The picture fills the whole screen and the theme is gone | A tap in the movie's box brought the picture to the whole screen, the theme and the face hidden under it by design; the Status tab's Movie row says so and Find a problem notes it. A tap on the screen brings the box, the theme and the controls back. |
| The player plays and the display says nothing of a picture | The file carries no video stream (the sound of a music file), or the display has not opened it yet. |
| A meter, a text or the foreground sits over the picture | The box's `video.zorder` is `background`: the film lies over the theme's background artwork and under what the theme draws after it, by design, so a bezel in the foreground frames it; `overlay` puts the film over everything the theme drew in the box ([[Meters-Reference]]). |

The picture runs behind the player's reported position by design, about a second and a half on a Raspberry Pi with the image's buffers: that is the sound's own delay on the way to the DAC, measured from the film and applied, so the lips and the words meet; where they do not, the Display section's Sound output delay sets the number by hand and the player keeps it. A screen whose own processing runs behind the sound, a television over HDMI, takes the same **Meters ahead of the sound** setting as the meters do.

## Fit and Position do nothing on the Face

They are for the player's own screen: how big the theme is drawn on it and where. The Face is a browser window looking at the same theme, and a browser window has no fixed size, so the Face always shows the whole theme sized to the window; there is nothing for an offset to act on. Expect the settings to work on the player and the Face to fill itself.

## The settings page's Fit switch will not turn on

The settings page's Display section sends the "Fit to screen" switch when saved, so the switch turns the fit on as well as off. A release whose Display section did not send it read every save as off: the switch could turn the fit off but never on, and the toast said there was nothing to change; upgrade. The Manager's Display panel sets the fit on any release.

## The theme does not follow the album's edition tag

The rules are held: "Do not switch themes by edition tag" is on under Theme settings, on the Manager's Themes tab or the settings page, for reviewing a theme. The Status tab's theme row says "the edition tag rules are held" and Find a problem notes it under the look. Turn it off and the rules apply again at once.

## A theme I removed is back

The install copies PeppyMeter Screensaver's themes and the four bundled ones into Glass's folder once, when Glass's theme folder is first made, so a theme removed from Glass's folder stays removed at the next upgrade; an install that copied them at every upgrade, without overwriting, brought a removed theme back while the old plugin's folder still held it. If the old plugin's folder still holds themes, the Manager's System tab says so and can wipe them.

## The meters never appear

| Check | What to do |
| --- | --- |
| Is Glass enabled? | Settings, Plugins, Installed Plugins. Glass stays disabled while PeppyMeter Screensaver is enabled; the settings page says so and offers to disable it. |
| Is music playing? | The meters appear while the player plays, after the screensaver timeout. |
| The timeout | The Display section of the [[Settings]] page. Set the Touch Display plugin's own screensaver longer than Glass's, or off. |
| The display output | Display :0 for the player's own screen. "No screen of its own" opens no window on purpose. |
| The theme on show | The Status tab's Display row reads "not showing · no theme to show" with the reason, and Find a problem names it: the theme the configuration names is not installed, has no meters.txt or no meter, or the meter chosen is not in it. The display is not started over the kiosk without a theme to show, so the kiosk keeps the screen (a release before 0.11.8 painted a dark screen over it instead). Pick a theme on the Themes tab, or put the theme's folder back; the display starts at the next tick. |
| The Status tab | The Display row says "showing" or "not showing" and after how long the display opens. The Recent problems row has the last warnings and errors Glass wrote, a display that died among them; Find a problem, "The display dies at once or keeps restarting", reads them for you. |

## The meters show but do not move

The Status tab's Player line says "measured", or why what plays is not measured, and Find a problem names the same. **The source plays below the tap**: it is heard but not seen. This happens when a source's own player was started before the tap joined the sound path, or picked its device while the player's ALSA file was half written at boot; the table says what to do by source. **The sound passes the tap, the measuring has stopped**: the tap hands the sound on and its measuring stands still, which is a fault in Glass. Stop and play again to bring the meters back, and make a report from Find a problem. **A format the tap does not measure**: the stream reaches the tap in a format it passes on untouched and does not read; Find a problem says which.

| Source | What to do |
| --- | --- |
| Soloist Connect, Spotify Connect, AirPlay | Restart that plugin, or the player. Glass nudges Soloist itself after every rewrite of the ALSA file, so this should not recur. |
| Local files, web radio, streaming services through the player | These pass the tap; check the Audio rings line for a live ring while playing. None means the tap is not in the sound path: restart the player once, which rebuilds it. |
| A DSP plugin in the chain | The tap sits at the head of the chain and measures before the DSP; FusionDSP and the like are fine. |

The needles' response is the Meter section's: Smooth needle for inertia, Meter sensitivity for quiet material.

The meters move a beat behind the sound on a TV over HDMI, or on any screen whose own processing runs behind the sound: **Meters ahead of the sound** in the Manager's Screen tab, under **The screen and the sound**, 0 to 200 milliseconds. The tap publishes each measurement that much before its audio is heard, so the needles and the sound meet at the eye; the Status tab's Screen row says the lead in force, and remote displays follow it. A measurement itself is never late: the tap times each hop to the moment its audio leaves the player.

## One meter reloads at every interval

The display moves on only to a meter that is not the one on show and stays put when the rotation holds no other: a theme with one meter, or one meter chosen from the Meter section's list, with a change interval set, is not loaded again at every interval. On a release that loads it again, a visible reload, upgrade, or choose two meters or the longest interval.

## The display dies at once or keeps restarting

The log names the reason, prefixed `glass:` or `glass-launcher:`:

| Line | Meaning |
| --- | --- |
| `the shipped binary for this machine is missing or is the wrong CPU` | The binary for this player's processor did not start: it is missing from the plugin, or a library it needs is. Install Glass again from the releases page (one zip holds every processor); the installer brings SDL2, EGL and OpenGL where they are missing, and says so when it could not. |
| `Authorization required, but no authorization protocol specified` and `x11 not available` | On a player whose image runs its own kiosk (x86, and the products with a built-in screen) the X server runs as root and admits only root. Glass's install admits the player's own user without waiting for the kiosk to start again; an install that waited for it showed nothing until then. Upgrade from the System tab, or restart the player once. |
| `no screen to draw on: no X server, no Wayland and no KMS/DRM device` | The player has nothing the display can open: no kiosk's X server is up and the kernel drives no screen (a graphics card with no kernel driver of its own, or no screen at all); the display says so rather than running and showing nothing. A player with no screen of its own is set so on the [[Settings]] page. |
| `SDL error: EGL not initialized`, at every start, on a player without the Touch Display plugin | The installer brings the two libraries the display needs to draw on a screen of its own, EGL and OpenGL; a player with a kiosk has them through its X server, and one installed by an installer that did not bring them lacks them. Upgrade Glass from the Manager's System tab (the upgrade installs them), or run `sudo apt-get install -y libegl1 libgl1` on the player; the display comes up at its next start. |
| `the display died N s after launch, K times in a row; next attempt in M s` | The display died as it started; the line before it says why. Each such death in a row doubles the wait before the next start, a minute at most. |

## Album art, artwork, fanart

| Symptom | Look at |
| --- | --- |
| Album art missing | The theme's `albumart.pos` and `albumart.dimension`; whether the player's own interface shows art for the track. |
| The cover blinks at every pause or change of volume, playing from a Lyrion server | The Squeezelite plugin gives the cover a new address with every state it pushes; the cover is kept while each is fetched. On a release that let it go dark meanwhile, upgrade Glass, and glass-evo where it holds the screen. |
| Album art missing when playing from a Lyrion (Squeezebox) server, while Volumio's own page shows it | The Squeezelite plugin hands the server's covers on without saying they are pictures; a cover is known by its content. On a release that took only what was called an image, where covers that came by a plain address, a radio station's for one, showed, upgrade Glass, and glass-evo where it holds the screen. |
| A folder picture missing | The file's name and case in the track's folder, and the theme's `folderlayer.N.files`. A stream has no folder. |
| The theme's own icon for web radio does not show | A theme's icon is read from `format-icons/webradio.png` as well as under the type's key, `radio` for web radio; a release that looked under the type's key only never read `webradio.png`. Upgrade, or name the file `radio.png`. |
| The clock shows no digits after choosing one of the player's fonts for them | A player font chosen for the clock digits on the Appearance tab is found; on a release that did not find it, upgrade. |
| No fanart | The Appearance tab's switch, and whether the theme has a `fanart.pos`; the [[Artwork]] page has where pictures come from. |
| The fanart starts again whenever the meter changes | The show carries on while the artist stays; on a release where every change of meter, by a timer or with the title, started the artist's pictures anew, upgrade Glass, and glass-evo where it holds the screen. |
| The display slow or the player short of memory with fanart | The Appearance tab's unlimited switch: leave it off, and clear the fanart cache. |

## The theme previews show a clock and buttons

The previews on the Themes tab are rendered the theme alone; a release that rendered them with glass-evo's clock, date and bar of controls over the theme, on a player whose screen glass-evo held, left such previews behind. Upgrade Glass, then press **Render missing previews** on the Themes tab: the previews made by an earlier version are rendered again, the theme alone.

## The theme previews are missing after an upgrade

The Manager tells which pictures a preview render made whatever the log level; a release that could not with the log level below Info gave up with "the render produced no pictures", for every theme, whenever an upgrade made the previews stale. On it, set Logging to Info on the System tab and open the Themes tab again; the previews render.

## A theme's folder pictures do not show for a CUE album

Volumio names a track inside a cue sheet in its own way; the sheet's folder is the track's, on the player's screen and on remote displays alike, so back.jpg and the other pictures a theme reads from the album's folder show for CUE + FLAC and CUE + APE albums as for single files. A release that took such a track for a stream with no folder never showed them; upgrade.

## A letter of a title is a grey smear

A letter drawn as a grey block with a faint shape in it, the w of "The Show Must Go On" in a theme's bold title for one, is a fault of an earlier release's text rasteriser for a glyph standing at an exact quarter or half of a pixel; rare, and the same wherever the theme was drawn. Upgrade from the System tab.

## Records, reels, the tonearm, text

| Symptom | Look at |
| --- | --- |
| Nothing turns | `albumart.rotation`, `albumart.rotation.speed`, `vinyl.center`, `reel.<side>.center` in the theme; the Rotation section of the settings page. |
| Turning about the wrong point | The centres are screen coordinates, not points inside the picture. |
| The arm off the record | `tonearm.pivot.image` and the three angles; 0 points right and negative angles turn clockwise. |
| The arm under a texture laid over the record | The texture is in the foreground, which is the top of everything. A theme puts it in a lens, `vinyl.lens.filename`, which lies over the record and the art and under the arm. |
| A lens missing, or the wrong size | The theme page's Files section says whether the lens file is there; it must be a PNG with alpha. Its size is `vinyl.lens.dimension`, else `vinyl.dimension`, else the picture's own; an art lens takes the art's box, a reel's lens its own size. |
| Text cut and not scrolling | `playinfo.<field>.maxwidth`; the Scrolling section's mode and speeds. |
| The sample rate stands left of where the theme puts it | The line is centred or right aligned as the theme's texts are, and `playinfo.samplerate.align` sets it by itself; a release that always drew it from the left of its box needs an upgrade. |
| The ticker missing | `playinfo.ticker = True` and `playinfo.ticker.pos`. |
| The window off the screen | The Display section's Meter position, which may be negative to move a theme up or left past the screen's edge, or a theme drawn for a larger screen: "Fit to screen" scales it. |
| A transparent part of the background or the screen picture shows white, or the dark colour where the album art was expected | What a theme's pictures leave transparent shows what is behind the theme: the album art blurred when the Manager's Display setting "Blurred album art behind the theme" (the remote's "Behind the theme") is on, else the display's dark colour. A release before 0.11.7 read the screen picture without its alpha, so the colour an editor leaves under a transparent area, often white, showed; the Status tab's "On the screen" row says what is behind the theme. |

The [[Meters-Reference]] has every key.

## Processor time

Glass repaints only what changed, so a still theme is nearly free. What costs is what moves: a large spectrum, records and reels, a fanart slideshow with fades.

| Lever | Where |
| --- | --- |
| Frame rate | The Frame rate section: 30 for needles, 20 on a Raspberry Pi 3 with a spectrum, 15 on a Zero 2 W. A record or a reel is turned at every frame, so the frame rate is its lever too. |
| The spectrum's size | The theme's `spectrum.size`; fewer or narrower bars in the spectrum theme. |
| The analyser's look | Fewer `bins`, plain bars rather than rounded or outlined ones, `bgr.alpha = 1`, and 30 frames a second; the [[Performance]] page has what each look costs. |
| The theme's size | An 800x480 theme on a small screen instead of a 1280x720 one scaled. |

`GLASS_PROFILE` in the display's environment prints where each frame's time goes; the [[Logging]] page has it.

## Remote displays

| Symptom | Look at |
| --- | --- |
| The remote finds no player | Serving is off on the player's Remotes tab, or the remote is on another network, where the beacon does not reach: add the player by name or address on the remote's settings page. |
| The remote shows the theme but nothing moves | The Remotes tab lists the remote as connected but not receiving frames: UDP to the frames port (5580) is blocked between the two machines, or the player's port was moved and the remote was started before it asked the manager. |
| Needles flying about on the remote while the player is smooth, or the remote stopping after a track change while the player goes on | A remote and a player at different releases. Upgrade both: the Manager's Remotes tab marks a remote for which a later release is out. |
| After a Glass upgrade the header badge says a newer glass-evo is known, or the last-upgrade line on the System tab says glass-evo stayed | An upgrade of Glass brings glass-evo along to the release that goes with it; where that release was out of reach or did not check out, Glass went in alone and the line says why, Find a problem notes it under every symptom, and Update under glass-evo on the System tab brings it. A Glass before the pair moved forward together left glass-evo where it worked; the first upgrade performed by a newer Glass brings it along. |
| No forecast with a place set, the Forecast section saying the service did not answer, on a network that cannot reach Open-Meteo | The Manager asks Open-Meteo first and MET Norway when Open-Meteo does not answer, in the same refresh; the credit under the place and the Status tab's Forecast row name the source that served, and Find a problem notes a reading from the second source with what the first said. A release before the second source showed nothing until Open-Meteo answered. Both unreachable means no forecast: the player needs a way to one of them, which is the network's business. Where the player has no network at all, as in the first seconds after it starts, the forecast is asked for again after ten seconds, then at twice the wait each time up to five minutes, so it comes within seconds of the network; a source that answers and refuses is asked again after five minutes. |
| The clock, the date and the forecast stand a few pixels off where they stood, or move slightly every few minutes | The burn-in guard is on: the look panel's Backgrounds section has "Guard against burn-in", for OLED and plasma panels, which shifts the three with their glass as one by up to the pixels set every so many minutes, so no bright pixel stands still for long. The Status tab's glass-evo section says it is on, and Find a problem notes it under the face and look symptoms. Turn the switch off if the movement is unwanted; it is off unless turned on. |
| With Today chosen on the forecast's week view, the forecast runs over the screen's edge or up over the clock | "Leads the week" and "A column before the week" are about a column wider than the week, and "A line above the week" is about twice as tall. A size the look comes with is fitted to the forecast's cells. A size of your own is kept as you set it and runs over: lower the forecast's size in the Forecast section, or clear it for the look's own. The cells are the forecast's alone: a clock that stands in the middle of the screen, off the grid, is not moved, so on a low, wide screen the line above the week can reach up under it; choose one of the other two there, or give the forecast fewer cells. The look panel's likeness shows the screen as it will be before you save. |
| A spectrum shows fewer bars than the same theme showed before | The sections of the theme's spectrum name different numbers of bars and each shows its own. A theme written before a section followed its own number showed its biggest number in every section; one brought in from an old zip, or copied in by hand, shows the numbers written in it. **Even out the bars** on the theme's card in the Themes tab sets every section to the theme's biggest; Find a problem names the theme and its numbers. The [[Spectrum]] page has the rule. |
| Changing `bins` in one section of a spectrum theme changes nothing | The display has not read the file again: it reads a theme when it starts and when the theme is applied. Or the number is above what the theme is measured in: a section never shows more bands than are measured, and that is the most any section of the theme names. |
| A remote's spectrum shows fewer bars than its theme's file says | The remote's page, Status, **Spectrum bars**: the sound is measured on the player for the player's own theme, and a remote's section that names more bands than that shows what is measured. A theme on the player that names as many is measured in as many. |
| The bars of a spectrum with decibel labels are narrower than they were, or begin further in | The labels of `scale.y` stand in a column of their own and the bars begin beside it, where a release before drew the bars under the labels. `scale.y = right` in the section puts the column at the right, `both` one on each side; a wider `spectrum.size` in the theme's `meters.txt` gives the bars their former width. See [[Spectrum]]. |
| The decibel labels of a spectrum are missing though `scale.y` is on | The box is too narrow: the labels' column would leave the bars less than half of their run, so the bars have all of it. A wider `spectrum.size`, a smaller `scale.size`, or one side instead of `both`. No labels either with `level.scale = linear`, `lumi` or the radial look. |
| The remote does not follow a theme change | The remote is set to a theme of its own; or its channel is down, which the Remotes tab shows. A remote hears the configuration on every connection. |
| A remote's picture stands still for seconds at a time while its player is switched off, a clock with seconds jumping | A remote at 0.11.84 or earlier: it tries for its player on the loop that draws, and a machine that is off answers nothing, so every try waits its whole time. Upgrade the remote (its settings page, Version); from 0.11.85 it tries beside its drawing and goes on drawing at its rate. |
| A remote goes on showing the last track, its page saying connected, after the player's power went (switched off at the wall, a cable pulled), and does not follow the player when it is back | A remote at 0.11.85 or earlier: its link has no check that the player is still there, and a machine whose power went says no goodbye. Start the remote again, then upgrade it (its settings page, Version); from 0.11.86 the link asks for a sign of life, the remote says "waiting for the player" some ten seconds after the player's last word, and follows the player within seconds of its return. |
| The Remotes tab lists a remote that was switched off at the wall, or whose machine fell asleep | A player at 0.11.85 or earlier: the same check was missing at the player's end, and such a remote stayed listed until the player's restart. From 0.11.86 it leaves the list about a quarter of a minute after its last word. Where the player wrote to it in the very seconds it went, it stays listed until the system gives up on that line, some minutes. |
| Anymote or the Face tab goes on showing the last track after the player's power went (switched off at the wall, a cable pulled), says nothing, and shows the player again only half a minute after its return, or on a reload | A player at 0.11.86 or earlier: the page's stream has no check of its own that the player is still there, and the browser's own takes a minute and more. Reload the page; from 0.11.87 the page says "Waiting for the player" in its state line about a quarter of a minute after the player's last word, and shows the player within seconds of its return. |
| The player's memory use climbs while a browser that has Anymote or the Face tab open sleeps or went (a phone with its screen locked, a laptop with its lid shut) | A player at 0.11.86 or earlier keeps what it sends to a page until the page takes it, without limit. Close the page, or restart the plugin; from 0.11.87 the player lets go of a page when more than a megabyte has waited for it for ten seconds and more without getting less, and the page asks again by itself when it is back. The plugin's log has a line for each page let go. |
| A theme picked in the Themes gallery on a remote changes that remote and not the player | By design where the remote is set to a theme of its own (its settings page, Theme): the gallery and the arrows on the themes act on the screen they are on. The player's theme changes from its own screen, the Manager's Themes tab, or a remote that follows the player. |
| The Themes gallery on a remote with a theme from a folder shows names without pictures | The remote draws those previews itself, one theme at a time, and they come in as they are drawn; its log, and so its report, says each drawing and the exact reason where one failed: the drawing's own last words, a folder or a thumbnail that is not there, or a picture that could not be put in place. The Android app draws them through the starter it carries among its libraries, and its log can name two reasons more: the app's libraries are not unpacked on the device, or the starter does not start. An app older than the pair this wiki describes carries no starter and shows the names alone: install the current package over it, the settings stay. |
| A Windows remote's window says Not Responding and stands frozen, while its settings page still answers and its log goes on | The settings page's report, **draws with** under Prerequisites: on a machine whose desktop is drawn by Microsoft Basic Display Adapter (no graphics driver), Direct3D runs on Microsoft's software rasteriser and the window stops answering Windows while the display runs. The display chooses SDL's own renderer there by itself and the line says "software on windows … the desktop drawn by Microsoft Basic Display Adapter"; `SDL_RENDER_DRIVER=software` in the environment forces it on any machine ([[Remotes]]). |
| A Windows remote upgraded from its Version panel shows the words in the movie's box, no decoder beside the display, although the release's archive carries one | The program that unpacks an upgrade is the one being upgraded from; one that reads Linux archives only cannot place the decoder from the Windows zip, and the remote receives it with its following upgrade. Running the installer from the release's zip places it at once, settings kept. |
| Recent problems on the Status tab shows a warning "channel: not a command" with a screen or showing line whenever a remote connects, and Find a problem notes the journal under every symptom | A remote's display tells the player of its own screen and its own meter as the player's display does; a release before this one logged those lines as a problem though they are none. Upgrade; the lines are taken quietly. |
| The Face row on the Status tab says "no frames" while nothing plays | The frames daemon sends frames only while music plays; the row says "the player stands still" then. "No frames from the daemon" while music plays is the problem the Face tab row above describes. |
| The logo of a track's kind vanishes after an automatic track change, or a track pushed from a DLNA controller shows its file name as the title, no artist, no cover | The player's state arrived without fields the player knows: Volumio builds the state from the queue entry after a prefetch, which some plugins leave without a track type, and a DLNA push reaches Volumio through MPD without the controller's names. A track browsed from a media server on the player's own Browse page is the same: the queue knows its names and the player loses them the moment it plays, pause and play bringing them back. Glass fills such fields from the player's own sources, its queue first, then MPD and the UPnP renderer on the player, the two only when they play the same track, so every Glass surface shows them; the Status tab's Player row says how many times and which fields, and Find a problem notes it. Volumio's own page still lacks them, which is the player's or the source plugin's to mend. |
| A name in a list or on the theme shows web markup, a `<span style=…>` tag before a track's name, or a badge word such as TRACK glued to a title | A source writes markup into its names for the player's classic interface to render: Bandcamp, Mixcloud, SoundCloud, Jellyfin and YouTube Music among them. Glass clears it where names enter, on every surface: tags, icons and pictures go, entities decode, and a badge before a name comes off it and gives the item its icon. Find a problem notes which sources did it and how many names. A player on a release before this one shows the markup as text; upgrade. |
| The theme looks jagged or pixelated on a large screen, a TV among them | A release before the scaler was made smooth drew a fitted theme pixel by pixel as blocks; upgrade, and Fit scales the theme smoothly, as a panel's own scaler does, on the player's screen and the remotes alike. A theme shown at its own size or at a share of it is never drawn larger than it is: on a remote, turn Fit off and set Scale and Place. |
| A fitted theme does not fill the screen, a band of picture or dark colour around it | A Margin is set, in the Manager's Appearance tab under Display or on the remote's settings page: fitted, the theme fills the screen inset by the margins, so it is sized and placed in percent of the screen. Set the margins to 0 and it fills the screen again. |
| The theme is small on the player's screen, with a picture or a dark colour around it | Fit is off, or a Scale is set, in the Manager's Appearance tab under Display (the settings page has Fit, Scale and Place too): a theme smaller than the screen is shown at its own size or at the share set, placed as Position says and kept off the edges by Margin, with the blurred album art or the dark colour around it. Fit on fills the screen, keeping the theme's shape. The Status tab's "On the screen" row says which is in force. |
| A dark blurred box around the theme on a track without a cover, a video file for one, with the album art set to show behind the theme | Volumio answers its own stand-in picture where a track has no cover, a dark artwork; the display learns the player's stand-ins and counts one as no cover, so the colour shows there, and the remote's Status row says "the dark colour: the track has no cover". A remote that still shows the box has not fetched a cover since its start; the log line "is the player's stand-in picture" says the stand-in was seen and refused. |
| The theme is small on the remote's screen, with a picture or a dark colour around it | Fit is off, or a Scale is set, on the remote's settings page: a theme smaller than the screen is shown at its own size or at the share set, placed as Place says and kept off the edges by Margin, with "Behind the theme" around it. Fit on fills the screen, keeping the theme's shape. The page's Status row "On the screen" says which is in force and whose word the backdrop is. |
| The remote's settings page does not open | It is served on port 5583 of the remote's machine, not the player's; the first screen names the address. |
| The page opens but every button says the remote did not answer | The remote has stopped (Q quits it, and so does the page's Quit) or its page moved: start it again and reload the page. During an upgrade's restart the page says "starting again as the new version" instead and reloads itself when the remote answers. Escape leaves full screen and keeps the remote running, so the page can be used on the same machine. |
| The remote vanished after an upgrade, its page left saying it did not answer | A remote at 0.11.1 or earlier, started from the desktop entry: at the restart it took a service's variable of gnome-shell's for a service of its own and left, expecting a start that nothing gave. Start it from the menu once; from 0.11.2 the display starts again in its own process however it was started. |
| A panel runs the remote full screen with no keyboard and no player, and nothing on it can leave | On the panel itself: hold a finger still for two seconds anywhere on the picture, and the display's own page comes up with **Leave full screen** (**Go full screen** when the remote is in a window), **Quit the remote** and **Cancel**, whatever the theme shows; the status screen says so, and so does a theme along its bottom for the first seconds after a start. From any phone or computer, the settings page on port 5583 of the remote's machine: **Quit** in its top bar closes the remote's window and the remote leaves (the user service is stopped where it runs under one), **Restart** starts it again, each pressed twice; **Close window** closes the page's own browser window, which the remote opens in a Chromium or Chrome of its own where one is installed, and which the page closes itself elsewhere where its browser allows. |
| The Android app closes the moment it is started, on a new phone | A phone whose Android runs with memory pages of 16 KB cannot load a library laid out for 4 KB, and an app from an earlier release carries one: Android's own loader stops as the app starts. Install the current app over it; the settings stay. |
| A bundle shows the theme alone, no clock and no controls | Its settings page's "The Glass interface" is at its first choice, "the Glass interface while glass-evo holds the player's screen", and the kiosk holds the player's screen. A fresh install begins at "the Glass interface always"; a remote that has its settings, or took a standalone's, keeps the choice it has. The page's Status row "Glass interface" says so: "not shown", the reason, and the choice that shows it. "The Glass interface always" shows it whatever the player's screen does. |
| A Linux remote shows part of the theme, cut off at an edge, the rest of the screen dark | Its X server runs with no window manager: a window asked to be full screen keeps the theme's size while the display draws for the whole screen. The page's Status has the row "Window" with both sizes, and the remote's log says the same. Start a window manager with the X server (any will do), or set Window to Windowed in the page's Display panel. A theme of the screen's own size shows whole either way. |
| The Themes gallery on a bundle shows no Player, Own and Folder in its header | The extra is off, as it comes: the remote's settings page, The Glass interface, "Change how this remote takes its theme from the Themes gallery". The page's Status says "Theme from the gallery", its ways offered or not offered. The three names stand on the gallery's first page; on a theme's page Apply theme stands in their place. |
| Folder in the gallery's header is dim and takes no touch | The remote's page names no themes folder: under Theme, "A theme from a folder on this machine", the folder's path and "Read the folder". A folder that holds no theme with meters changes nothing either, and the remote's log says so. |
| The sheet on a bundle has no Volumio tile, or the tile opens nothing | The tile is an extra, off as it comes: the remote's settings page, The Glass interface, "Open the player's Volumio page from the sheet", then Apply. The page's Status says "The player's page": where the tile leads and how its last press went. "handed to the system" with no browser coming means the machine has no browser set to open a link: on Linux, `xdg-open http://<player>:3000` in a terminal shows the same. "could not open it" carries the system's reason; on Linux that is mostly a machine without `xdg-open` (the package xdg-utils). "not offered: the Glass interface is not shown" means this remote shows the theme alone: its first choice in the same panel. |
| A bundle shows the clock and the date but no controls | "Controls on this remote" on its settings page is at hidden, or at "as the player's look says" while the player's look hides them, which the player's sheet says under glass-evo, "Buttons: hidden by the look". Shown is this remote's word over the look. |
| A touch on a bundle no longer plays or pauses | As it is meant where the Glass interface shows: a touch on the picture brings the bar of controls, and play or pause is a button on it, as on the player's own screen. The standalone remote, and a bundle set to the theme alone, play or pause on a touch. |
| Android will not install the other flavour | Android refuses an app built on an older Glass than the one installed. Install a flavour built on the same Glass or a newer one (the app's version names it), or uninstall **Glass Remote** first; its settings go with it. |
| The remote lists no themes from its own folder | The folder holds theme folders, or a `templates` folder with `templates_spectrum` beside it; a share must be mounted first, or named by its UNC path on Windows. "Read the folder" says what it found. |
| On Android, "Read the folder" says "Not read" with "Permission denied", or lists themes that cannot be read | Android has not given the app access to the device's files, and the line beside the button says so. Android's question for it opens on the device, over Glass: allow it there (the switch "Allow access to manage all files" from Android 11, **Allow** before it), then press "Read the folder" again. With the page in a browser on the same device, bring Glass to the front: Android opens the question only over the app that asks. Where the permission was refused for good, the app's own screen in Android's settings opens instead: Permissions there gives it. The page's Prerequisites says "access to the device's files given" once it is there, and its Status row "Themes folder" how the last read went. |
| On Android 10 a themes folder under Download stays "Permission denied" although the app has the storage permission | An app from an earlier release: on Android 10 it could not read what other apps put under Download whatever was allowed. Install the current app over it; the permission and the settings stay, and the folder reads. |
| Apply on a remote's page says "No theme is chosen" | The way chosen under Theme takes a theme of a list, and the list is empty: the player's themes could not be read (the player is off or away), no themes folder is named, or the folder could not be read, which the message says. Nothing is saved until there is a theme to send. A theme that was saved before stays in the list, marked, and applies as it is. |

## Controls and Car Dash

| Symptom | Look at |
| --- | --- |
| A tap on a control does nothing | The Interactive controls setting on the settings page or the System tab: "as the theme says" needs `interactive = True` (or buttons) in the meter's section under `config.extend = True`; "on" acts for every theme that draws indicators. The display's start line in the log says whether the controls are on and why. |
| A fader has to be dragged sideways, though it moves up and down | A bar is dragged the way it is drawn; a release that read a touch on a bar by the shape of its box, left to right in a box wider than tall, whatever the bar's own direction, needs an upgrade. |
| A tap on a control closes the display | The tap missed the control and the touch settings closed the meters. Controls answer within 48 pixels of what is drawn; move the theme's controls apart, or lower `touch.margin` in the meter if two sit close. |
| The bar moves but the volume or the position does not | The command reached the player over the channel; the Player line on the Status tab must show the channel connected. At Verbose the log says what each tap asked for. |
| Car Dash did not switch | The Themes tab's Car Dash panel says which period it is and when the next switch comes; the player's clock and time zone (Volumio's System settings) decide. By the sun, a place must be known: the zone's, or a latitude and longitude typed there. |
| The Face tab draws the theme but nothing moves, and its line says "no frames" | The frames daemon is not running or its socket is not reachable: the Status tab's Remote displays row says whether it runs, and the journal has its start line (`glass-serve:`) and `glass: face:` lines. It runs whenever the plugin does; a backend restart brings it back. Nothing moves either while the player is paused or the source plays below the tap: the Player row says "measured" when it is. |
| The Face tab says the release has no browser module | The plugin was installed from a checkout without `scripts/ship.sh`, which builds `face/glass-face.wasm` into the plugin; a release zip has it. |
| The Face tab is slow on a phone | It draws at the theme's frame rate on one thread; a lower frame rate on the settings page, or a smaller theme, costs the phone less. The theme is fetched once and kept in the browser; a first visit brings the fonts, about 60 MB with the built-in set. |

## The face and Anymote

- **The Face or Anymote stood still after the player stopped.** They show what the player's screen shows: the persist countdown after a stop or a pause, and then a banner saying the player is stopped or paused and the display has left the screen, until the player plays again; on a screen that is the display's own (glass-evo holding it, or a player with no kiosk), where the display stays on the screen, the banner says only that the player is stopped or paused. With glass-evo installed the pages show glass-evo's clock, date and controls themselves and there is no banner; if they show the theme alone, look at "The Face tab and Anymote show" on the Screen tab, and at the System tab for a glass-evo that needs updating.
- **The Face showed a track as just begun after a reload.** A page or a display that attaches mid-track starts at the player's position; a release that did not needs an upgrade.
- **A waterfall fills with green when the player stops or pauses.** In a look laid out for two channels that names only `palette.left` and `palette.right`, a release that took silence for a one-channel analyser wrote the silent rows across both sides in the one-channel palette's lowest colour, and one that took a mono recording the same way made its two sides one for as long as the track played. Upgrade Glass, and glass-evo for the player's own screen.

| Symptom | Look at |
| --- | --- |
| The Face tab or Anymote shows the theme, where Volumio's interface or Now Playing is on the player's screen | As it is meant. The pages are Glass's picture, the theme and its meters, not a copy of the player's screen: a kiosk's own pages never appear in them. "The Face tab and Anymote show" on the Screen tab only says whether glass-evo's clock and controls lie over the theme; the [[Screen]] page has each choice. |
| The Face tab and Anymote show no clock and no controls with glass-evo installed | "The Face tab and Anymote show" on the Screen tab is at "the theme alone", or at its first choice, "the Glass interface while glass-evo holds the player's screen", while the kiosk owns the screen: choose "the Glass interface, always", or hand the screen to glass-evo. The line under the choice says what the pages carry now. Where the row is not on the tab, glass-evo needs updating on the System tab. |
| The bar is gone from the clock, and a touch brings it back | As the look says: "While the player stands still, the bar" in the look panel's Buttons section is at leaves, so the bar goes by itself six seconds after the last touch while nothing plays, as it does while music plays. Stays is the other word, and the one a look starts with. The sheet's Buttons row says "away while the player stands still". |
| The Face tab and Anymote show the clock and the date but no bar of controls | The look hides the buttons: "Show the buttons" is off in the look panel's Buttons section, for a screen no finger reaches, and the pages follow the player's look. The sheet's glass-evo section says "Buttons: hidden by the look", and Find a problem names it under "Touch or the controls do not act as they should". A remote has a word of its own. |
| The face shows the theme but no title, time, volume or play state until something is tapped or the track changes | A new page gets the state the plugin holds at once; on a release where the state the player holds reached a page only on a push from the player, upgrade. |
| Anymote does not open full screen by itself | No browser lets a page take the screen without a touch or a click. Keep it as an app on a phone or a tablet, launch a computer's browser in kiosk mode, or press the button; the [[Anymote]] page has the three. |
| Anymote goes dark on a phone after a while | The phone's screen timeout: a page over plain HTTP may not keep the screen awake. Set the timeout longer in the phone's display settings while Anymote is the display. |
| The Face tab or Anymote says "The face could not start:" with words after it | The module that draws the face stopped, and the words are its own: the first thing that stopped it, with the place in the module. Reload the page. Where it comes back, copy the line into a report (see Reporting a problem). |
| A tap on a control does nothing on the face | The player's Interactive controls setting, as for its own screen: "as the theme says" needs the meter's `interactive = True` or buttons; "on" acts for every theme that draws indicators. The tab's line at the bottom says which meter is on show. |
| The face is slow or drops frames on a phone | It paints at the theme's frame rate on one thread; a lower frame rate on the settings page or a smaller theme costs the phone less. |

## The queue and the browser

Find a problem has a symptom for them, "Browsing, search or the queue shows nothing or will not play". Its checks: whether glass-evo is installed and works with this Glass, whether the look shows the buttons the More sheet opens from, whether the display is connected to the player so a tap reaches it, which module the pages draw with, and what the player offers to browse, counted and named. The glass-evo wiki's Home page has the queue, browsing and search as they work; what looks wrong but is as meant:

| Symptom | Look at |
| --- | --- |
| More, the queue, browse and search are nowhere on the face | The look hides the buttons, and the sheet with them: "Show the buttons" in the look panel's Buttons section. On a remote, "Controls on this remote" on its settings page. |
| Browse opens and lists nothing | The face lists what the player's own Browse page offers. Find a problem counts the sources and names them; none means the player's own settings: the music services and the library are set in Volumio's own settings, and a library not yet scanned, or services all off, show the same there. |
| A tap on a browsed track plays it with the rest of its list, and what was in the queue is gone | As meant: a tap on a row, and the play triangle at its right end, are clear and play, the player's own "Clear and play". The play in a circle adds and plays with the queue kept; the plus adds to the queue. |
| The browser can only be left with back, back, back | Every page below the first has a way out at the header's right end; the way back at the left goes up a page, and out at the first. A glass-evo with no way out below the first needs an update on the System tab. |
| A swipe on a queue row did nothing, or clear did nothing | A drag to the left on a row swipes it to its bin, and a tap on the bin takes the track out; a touch anywhere else lets the row back. Clear, at the header's right end, asks once: the header says how many tracks, a second press does it, a touch elsewhere withdraws it. |
| Covers come and go in the queue or a list on the Face tab and Anymote | The rows' covers have a cache of their own beside the album art's; a release that fetched both into one bounded cache had a page pushing one cover out to fetch another, round and round, while the player's screen and the remotes lost a cover instead. Upgrade Glass and glass-evo together. |
| A tap on a row or a verb does nothing on the player's screen | The display's connection to the player: the Channel row on the sheet, and Find a problem's channel check. The Face tab and Anymote send their taps through the Manager and need no channel. |

## The screen without a kiosk

- **The Screen tab shows no rotation, pointer or touch controls.** The kiosk holds the screen, running or on its way: the Touch Display plugin or the Display Configuration plugin is running or starting, the kiosk unit is running or enabled at boot, or an X server of the kiosk's is up; or no panel is connected. That is as it should be: the kiosk is the player's interface, and Glass runs as a screensaver over it. The controls apply only on a player with no kiosk at all, and the tab says which it is.
- **The picture is portrait and cropped.** With no kiosk the display draws in the panel's own orientation, and many panels are portrait by nature; X turned them for you before. Set the rotation on the Manager's Screen tab to the angle the Touch Display plugin used, which the tab suggests, and touch turns with it.
- **Save on the Screen tab answers "bad request".** One release read the face size of an unset key wrongly and refused every save of rotation or pointer. Upgrade from the System tab.
- **The theme is turned on its side under the kiosk.** A rotation kept for a panel the display draws on itself applies only where the display draws on the screen itself, not under X, where the X server makes the turn; a release that applied the same turn under X too, on top of the X server's, needs an upgrade.
- **The kiosk did not come back after turning its plugin on.** The display steps aside within two seconds of the kiosk's X server trying to start and starts the kiosk again if it failed in between; a release that could hold the screen while the X server tried to start needs an upgrade.
- **Touches land in the wrong place, or on the wrong side.** The panel's touch frame is not the picture's. On the Screen tab, under Touch, try the swap and mirror switches first; if the touches are off in a way those do not fix, calibrate on the screen: five targets, one touch each, and the display keeps the map.
- **The screen showed the console when the player stopped.** With the display drawing through KMS/DRM the screen is Glass's alone, so the display stays on it, the theme standing still once the player has stopped, and comes back by itself if it is ever gone; a release that left the screen to the console needs an upgrade.
- **Nothing shows on a screen with no kiosk.** The display logs "renderer ... on kmsdrm" when it opened the screen; `GLASS_GRAB=/tmp/shown.png` in the display's environment writes the picture as shown, after its first thirty frames, so it can be looked at from a terminal; `GLASS_GRAB_AFTER=240` waits that many frames instead.

## glass-evo on the screen

- **"Use glass-evo on the screen" is not offered, and the tab says the player cannot draw on its screen without the kiosk.** The Manager asks before a take whether the player's graphics can draw on the screen itself, and where they cannot it says what it found and turns nothing off. The reason is the system's own: a graphics library that will not load is named with the loader's words. The graphics libraries are the system's, not Glass's; the three faults seen so far and their cures are under [Known system issues](#known-system-issues-not-glasss) below, and **Find a problem** tells them apart and names the cure itself. The status sheet's Graphics row and **Make a report** carry the same.
- **The kiosk is back and glass-evo is gone from the screen.** The screen went back by itself, and the Screen tab says why: glass-evo could not start (the reason follows in brackets), its component was gone, or Glass was turned off. Fix the cause, then hand the screen over again.
- **glass-evo will not take the screen, or lost it after a restart of the player: "kmsdrm not available".** On a Raspberry Pi whose panel is on DSI (or any player with a second graphics card that has nothing connected), the display is told the card and does not search for it. A release that searched depended on the order the system listed its graphics cards in, which changes from one boot to the next, so the same player worked after one start and not after another, and a display on a player with no kiosk died at every start the same way. Upgrade Glass, and glass-evo, which carries the same in itself.
- **The screen went black for a minute or more after "Use glass-evo on the screen", then the kiosk came back.** glass-evo could not start on this screen. The kiosk has the screen back in about ten seconds, and a second try straight after is as quick as the first; a release whose three tries stood the screensaver's delay apart kept the screen black for a minute or more.
- **The reason reads "SDL error: Can't load EGL/GL library on window creation".** The display could not open the screen itself: a graphics library is not on the player, or the graphics driver refused the screen. The reason on the Screen tab goes on to say which: what Mesa reported, and a library the player lacks by name, with the line that installs it (`sudo apt-get install -y libegl1 libgl1`). Where the reason adds nothing, look at the kiosk's own X log, `grep -n -E "glamor|eglGetDisplay|swrast" /var/log/Xorg.0.log`: `glamor initialized` is a player whose graphics work; `eglGetDisplay() failed` and `swrast` is one where the kiosk itself draws without the GPU, and glass-evo, which draws through the same libraries, cannot start until the system is repaired. Where the reason names a `libgallium` that will not load, see **Known system issues** below: the Mesa packages are out of step with one another, and the cure is there. Upgrade Glass, hand the screen over once more, and read the reason again; **Make a report** on the Status tab carries the log with it.
- **"This player has no screen glass-evo can draw on by itself."** The player has neither a screen the kernel drives nor an X server installed. The kiosk stays the interface there.
- **On x86 the theme is cut off or stands small under glass-evo, and "fit the theme to the screen" does nothing.** One release brought up the X server for glass-evo with no window manager, so the window kept the theme's size. Upgrade, then give the screen back and hand it over again.
- **The More sheet's arrows show another meter, not another theme.** As meant: the two arrows step the meters of the theme on show, one touch to the meter before or after the one on show (in the list's order where a list of meters is set, else in the theme's; where one meter is set, the meter stepped to becomes that one). The Themes tile beside them opens the gallery of themes. To have the arrows step the installed themes, the Screen tab's How the screen looks has More sheet, "The arrows step"; the Status tab's glass-evo rows say which stands.
- **The More sheet's arrows do nothing.** They step the meters of the theme on show and that theme has one meter, or the list set holds one: there is nothing to step to. Find a problem says so under the touch, the face and the look. The Themes tile opens the gallery; the look panel's More sheet section sets the arrows to step the installed themes.
- **Next theme on the More sheet skipped a theme, or the gallery shows a theme without a picture.** With the arrows set to step the installed themes, Next and Previous step them in the order the Manager lists them, the empty folders left out, and apply at once with the theme's own mode. The gallery's pictures are the Manager's previews, fetched as the covers are; a theme whose previews the Manager has not rendered yet shows a blank card until they are, which the Themes tab's preview state says. A variant tapped sets the theme to that variant alone; Apply theme keeps the theme's mode as the Manager has it.
- **Power on the More sheet did nothing on one touch.** As meant: the Power page asks before it acts. On a second screen, a large Power off and a Cancel, the question cancelling by itself after eight seconds; or the tile held for two seconds while a ring fills, as the look's "Power asks" under Buttons in the look panel says. Off and Reboot run Volumio's own actions, the plugins' hooks first; Standby shows only where the board has a standby handler, the units whose MCU puts them to standby, and a plain board has none.
- **The panel is dim while the clock shows, and bright again when music plays.** As set: "Dim while nothing plays" on the Screen tab, with its brightness when idle, is on. The Status tab's Panel row says "dimmed to … while the player stands still", and Find a problem notes it with both levels. Off, the one brightness holds always; a panel without a backlight has no such switch.
- **The clock flashes and the bar comes up at every change of track.** An out-of-date glass-evo takes the moment the player says "stop" between two tracks for the player standing still. Update glass-evo on the System tab.
- **The clock cannot be made to fill the screen, or stops growing as its size goes up.** A size you set is the size you get: the controls reach four times the look's own size, the clock fills the width at the size that takes, and past it runs over the screen's edges, which the likeness shows before you save. A glass-evo that keeps a margin and its glass's room about the clock whatever size is asked for, and never lets it be taller than half the picture, is out of date: update glass-evo and Glass on the System tab.
- **glass-evo is "older than this Glass works with".** Update it on the System tab; where no newer release is out yet, the tab says so.
- **glass-evo will not be removed.** It owns the screen: give the screen back to the kiosk first, on the Screen tab, then remove it on the System tab.
- **glass-evo keeps dying and the screen went back.** After three failed starts in a row the screen returns to the kiosk. Installing glass-evo again, or putting the kept version back, starts the count afresh; hand the screen over again after it.
- **Find a problem says the kiosk service has failed, with glass-evo on the screen and nothing wrong.** On a player whose image runs its own kiosk (x86), a release that left the kiosk's unit standing as failed on handing the screen to glass-evo had the diagnosis take that for the cause. Upgrade Glass; the finding goes at once, and the unit's state at the next take or restart.

## Known system issues, not Glass's

Faults of the player's own system that Glass's checks bring to light. None is in Glass or glass-evo, and none is repaired by anything Glass does; Glass names them so they can be put right. They were found together on one player and are written up in the order they were cured there; a player may have one, or all three. Read the Screen tab's reason first: it says which.

### Mesa out of step: `libEGL_mesa.so.0 would not load: libgallium-….so: cannot open shared object file`

**What it looks like.** glass-evo will not take the screen, or takes it and gives it back within seconds, the reason reading `SDL error: Can't load EGL/GL library on window creation`. The Screen tab's Graphics row and the status sheet say it in the loader's words:

```
EGL gave no display for /dev/dri/card0 (EGL_SUCCESS); the EGL vendor library libEGL_mesa.so.0
would not load: libgallium-24.2.8-1~bpo12+rpt4.so: cannot open shared object file: No such file or directory
```

and the kiosk's own X server draws in software (`eglGetDisplay() failed` in `/var/log/Xorg.0.log`). The kiosk still shows: it does not need the GPU. glass-evo draws through the same libraries and cannot start without them.

**What it is.** The system's Mesa packages are from two different builds. The EGL vendor library asks for a `libgallium` of the exact build it was packaged with (here `rpt4`), and the `libgallium` on the player is a later one (`rpt5`). Nothing above them reaches the GPU. Seen where the Touch Display plugin was installed on an earlier Volumio, bringing the Mesa packages of that day for its X server, and the player was then brought up through updates to an image whose `libgallium` had moved on. A fresh image does not have it.

**See it for yourself**, over SSH, and post the output as text when asking for help:

```
dpkg -l | grep -E "mesa|libgallium|libegl|libgbm" ; ls -l /usr/lib/*/libgallium*
```

Packages all at one build suffix and the file on disk at the same: fine. Packages at one and the file at another: this fault.

**The cure.** Bring the six Mesa packages up to the build the archive offers today, over SSH:

```
sudo apt-get update && sudo apt-get install --only-upgrade libegl-mesa0 libgbm1 libgl1-mesa-dri libglapi-mesa libglx-mesa0 mesa-libgallium
```

Read what `apt` says it will do before it does it: those six packages upgraded to one build, and nothing more. If it wants to remove anything, or install a long list of other packages, answer no and ask for help with its output as text. Then reboot, and **Use glass-evo on the screen** on the Screen tab. Run the check above afterwards: all at one build and glass-evo on the screen is the mark of a repair.

Two things that do **not** cure it, so you need not try them: uninstalling and reinstalling the Touch Display plugin leaves the Mesa packages as they are, since `apt` finds them installed already; and the factory reset works, but only because it replaces the whole system, which the one line above does without it. If `apt` itself refuses, see the Python entry below first.

### No GPU on a Raspberry Pi 5 with a DSI panel: `/dev/dri/card0 could not be opened: Permission denied`, or no `renderD128`

**What it looks like.** glass-evo gives the screen back at once, the reason reading `Permission denied (os error 13)` on `/dev/dri/card0`, or `Failed to get evdev touchscreen name`; the kiosk draws in software. The user and the device permissions are all in order, and `ls -l /dev/dri/` shows one `card0` and no `renderD128`, where a working Pi 5 shows `card0`, `card1`, `card2` and `renderD128`. `lsmod | grep -E "v3d|vc4"` shows `vc4` with nobody using it and no `v3d` at all.

**What it is.** The one `card0` is the DSI panel's own driver (`drm-rp1-dsi`), which the kernel brought up; the Pi 5's GPU driver, `v3d`, never loaded, so there is no render device and nothing above it reaches the GPU. Volumio's own boot file carries `dtoverlay=vc4-kms-v3d` under `[pi5]`, but on this player, with the panel's overlay in `userconfig.txt`, that was not enough. Seen on a Pi 5 with the Raspberry Pi Touch Display 2 on DSI.

**The cure.** Keep a copy of the file, then add one line to `/boot/userconfig.txt`, directly above the panel's own `dtoverlay=` line, exactly as written:

```
sudo cp /boot/userconfig.txt /boot/userconfig.txt.bak
sudo nano /boot/userconfig.txt
```

```
dtoverlay=vc4-kms-v3d-pi5,cma-512
```

Change nothing else; a wrong line in a boot file and the player does not boot. Reboot, then `ls -l /dev/dri/; lsmod | grep v3d`: `renderD128` in the list and a `v3d` line is the GPU up. The copy is the way back if the player does not return; on an NVMe system that means reaching the boot partition from another machine, so say so when asking for help before doing anything else.

### The package manager refuses every plugin: `libpython3.11-stdlib : Depends: libpython3.11-minimal (= …) but … is installed`

**What it looks like.** Installing or reinstalling a plugin that brings system packages (the Touch Display plugin among them) fails at `Installing necessary utilities` with `apt` saying `You might want to run 'apt --fix-broken install'` and a list of Python packages depending on versions of one another that do not match. The plugin's own files were fine; the system would not take anything new, and the failed install's own cleanup then removes the kiosk's files and the user's graphics rights, which the next successful install puts back.

**What it is.** Python's own packages on the player are caught between two versions, half upgraded, and `apt` installs nothing until they agree. Seen on Volumio 4 where FusionDsp was installed first and a plugin needing Python was installed after it. Not Glass, not glass-evo, not the display.

**The cure**, over SSH, in this order:

```
sudo dpkg -i --force-overwrite /var/cache/apt/archives/libpython3.11-stdlib_3.11.2-6+deb12u8_armhf.deb
sudo apt install -f
```

The first line puts the stuck package in place from the copy `apt` already fetched; the second lets `apt` finish. If the first says the file does not exist, the version on your player differs from this example: `ls /var/cache/apt/archives/libpython3.11*` shows what is there, and the `apt` message names the version it wants. Then install the plugin that failed, and go back to the Mesa cure above if that is what brought you here.

**Afterwards.** With glass-evo on the screen the display's processor share drops from the kiosk's software drawing to a few percent; and a portrait panel shows the theme turned until the rotation is set on the Screen tab.

## The face, the look panel and the forecast

Find a problem has four symptoms of glass-evo's own: the clock, the date, the forecast or the picture wrong or missing on the screen; the look panel's likeness and the screen disagreeing; the forecast missing, stale or for the wrong place; browsing, search or the queue showing nothing or not playing. Their checks read the status sheet's glass-evo section and say, in words with a button to the tab:

| What the check finds | What it means |
| --- | --- |
| glass-evo is not installed | The clock, the date, the forecast and the picture are glass-evo's; without it the theme stands alone. Get it on the System tab. |
| glass-evo is older than this Glass works with, or has no binary for this player | Update it on the System tab; a release without a binary for the player's processor cannot run the face. |
| The kiosk owns the screen | The face shows only where glass-evo holds the screen. Hand it over on the Screen tab. |
| The display started before glass-evo was installed | The version before still runs on the screen until the display starts again: save any change on the Screen tab, or restart the plugin. The status sheet's glass-evo section carries both times. |
| The display runs Glass's own binary while glass-evo owns the screen | No face is drawn. Give the screen back and hand it over again; if that does not take, the component's binary for this player is missing. |
| glass-evo carries no module for a browser | The Face tab, Anymote and the likeness show the theme alone with "the Glass interface" chosen. Update glass-evo. |
| The views draw the theme alone | "The Face tab and Anymote show" on the Screen tab is at the theme, or at its first choice while the kiosk owns the screen; the likeness follows the same choice. |
| This page drew the likeness with an older module | The browser kept glass-evo's module from before an update. Reload the page. |
| The theme is fitted inset by the margins, shown at a share at its place, or placed at a position | The Display section on the Screen tab sets it, and the likeness places the frame the same way: fitted into the screen inset by the margins, at its Scale at its Place off the edges, or at the set position. Where the likeness and the screen still disagree, reload the page: the browser kept the Manager from before an update. |
| The Audio rings row names an `evoaudio` ring | A tap in the chain was asked for the audio ring (`audio 1` in its snippet): another plugin or a tool is taking the stream's bytes from it. Glass's own snippet never asks; the row says the ring's tag, format and whether it is live. The [Tap](Tap) page has the layout and `evotap-cat`. |
| The Audio rings row says a ring was made again after a logout removed it | A shell session as the `volumio` user closed, and systemd-logind cleared that user's shared memory, the rings of Soloist or AirPlay with it (MPD runs as its own user). The tap made the ring again within half a second; the meters paused for a moment and went on. Nothing to do. The [Tap](Tap) page says more. |
| The screen is black after Glass was uninstalled, with no kiosk, and stays so through a reboot or a reinstall | An earlier release was uninstalled while glass-evo held the screen: its uninstall cleared the register that says what to switch back on before the plugin's own way back could run, and the X server brought up for the face stayed. Install the latest release: its start finds the leftover, stops that X server and starts the kiosk by itself; then hand the screen to glass-evo on the Screen tab if the face is wanted. |
| The Status tab's Screen owner row says a leftover X server was stopped and the kiosk started | A player that went dark after an older uninstall (the row above) was healed at the plugin's start. The kiosk has the screen; hand it to glass-evo on the Screen tab if the face is wanted. |
| The look chosen is not installed | The built-in look draws while the panel shows the name: choose a look, or put its folder back under `faces`. |
| The theme on show brings a look of its own | Its `face.txt` lies over the look chosen on the Screen tab: where the screen and the panel disagree, that is why; the panel says which keys the theme sets. |
| The picture when nothing plays is missing | The file is gone from the player's pictures and the theme shows instead: upload it again or choose another. |
| Files under `skies` that are no sky's name | Not drawn. The names a theme's skies may have are on the glass-evo wiki's Face themes page. |
| The theme on show names files it does not have | Every file the theme's text calls for is looked for where the display looks: a picture that is not there is a cause, the display draws without it and the theme has a hole; a file the display does without, a field's own font or a knob's picture, is a note, optional. The theme's **Details** on the Themes tab list every file, see [[Themes]]. (Checked under "The meters never appear", "The picture is turned, cropped or in the wrong place", "A remote display, the Face or Anymote", and "Something else".) |
| No place is set | No forecast shows. Set one in the Forecast section of the Screen tab. The place itself is never in a finding, as the addresses are not. |
| No reading, a stale reading, a request that failed | The player asks the weather service every half hour over the network; no reading means no way to the internet or a service that refuses, with the last request's error in the finding. A reading older than three hours is stale. |
| The forecast left a remote's screen, or a browser page, while the player was off | A reading is shown for three hours from when it was read. The player says that end with each reading and every display lets go of the forecast then, by its own clock, with or without the player. It comes back with the player's next reading. A remote's log has the line "the last reading is over". |
| A remote's clock is not the player's | Named by Find a problem under the remotes and under the forecast, with the remote and the minutes, from five minutes; the status sheet's Connected row says the minutes beside that remote. A display lets go of a forecast by its own clock: a remote that is ahead lets it go that much early, and shows none once the clocks are more than three hours apart; one that is behind keeps it that much longer once the player is away. Set the clock of that machine, or the player's. A remote that does not say its clock is not judged. |
| Today is chosen to show with the week, and the reading holds no temperature now | The week shows as it is. The weather service sometimes answers without the temperature now; the choice takes hold by itself with the next reading that brings one. Nothing to set. |
| When the player stops, the clock comes after the persist period | As set on the Screen tab: the meters stand for the persist period from the settings page, then the clock, the date, the forecast and the picture come. With a persist period of 0 s the clock comes at once whatever the choice. |
| The skies move on a small board | A note under "It is slow": the forecast's moving skies cost on a board where frost over a moving theme does not suit either. The switch is in the Forecast section. |
| The look hides the buttons | "Show the buttons" is off in the look panel's Buttons section: no bar, no sheet and no touch on the face, so no browse, no search and no queue, on the screen, the Face tab and Anymote alike; a remote shows them by its own word. The cause under "Touch or the controls do not act as they should" and under the browse symptom, worth knowing under the face, the look and the remotes. The sheet's glass-evo section has a Buttons row. |
| The player offers nothing to browse | Under the browse symptom: the sources of the player's own Browse page, counted and named when there are any; none is the player's own, set in Volumio's settings. |
| The last install was refused for the pair, or failed | Under every symptom. Refused: one zip of the two was given alone, and the way out is both zips in the one box on the System tab; failed otherwise, the install's own words, with the player running what it ran before. The sheet's Housekeeping has a Last install row with the same, kept until the next install or a restart of the backend. |

## Upgrades

The System tab upgrades Glass to the latest release and goes back to the kept version. The backend restarts a few seconds after the job says so; the page waits for the new version and reloads. A backup named `before-<version>` is written first and is on the Backups tab. If the player's backend does not come back within a minute, restart it from the command line:

```sh
sudo systemctl restart volumio
```

| Symptom | Look at |
| --- | --- |
| Something went wrong after a test release, or a setting nobody remembers changing | **Back to the stable release** on the System tab puts the latest stable release of Glass and glass-evo in place and the settings back to its defaults, after asking what to keep; a backup named `before-stable` holds the settings as they were. Where the Manager itself does not come up, `get-glass.sh --stable` does the same from a shell. The [[Manager]] page has both. |
| A release is marked "test release" | **Offer test releases** is on, on the System tab: the player is then offered Glass and glass-evo as soon as they are published, while they are still being tried on the project's own players. Turn it off to be offered only what is released to everyone; going back to the kept version works as ever. |
| The download fails | A download whose connection breaks is carried on from where it stood, and the job fails only after three tries in a row that brought next to nothing. What had arrived is kept: pressing again carries on from there, so on a slow or brittle link a few presses get the file down. Check that the player reaches GitHub, then **Check now** and upgrade again. |
| The upgrade is refused, or installs glass-evo first | Glass and glass-evo each name the least of the other they work with. An upgrade of Glass that needs a later glass-evo installs that first; a glass-evo that needs a later Glass is not installed until Glass is upgraded. |
| An install by file ends "kept for the other zip", and the player runs what it ran | The zip needs the other of the pair: a Glass wanting a newer glass-evo than the player has, or a glass-evo wanting a later Glass than runs. It is kept on the player; the System tab's files box says what it waits for, with Discard, and the sheet's Last install row and Find a problem name it under every symptom. Choose the other zip in the same box and the two go in together, the glass-evo first, held to the Glass that will run; or discard the kept zip. A player that reaches GitHub takes a Glass zip alone at once, fetching the glass-evo it needs as the online upgrade does, and a kept glass-evo goes in with an online upgrade of Glass that it fits. A player still on a release that refuses such a zip, with "choose both zips", takes both zips chosen together in the box. |

## Starting over

Restore a backup from the Backups tab, or remove the plugin and install it again. The themes and the backups are under `/data/INTERNAL/glass/`. The settings backups stay through an uninstall always. With "Do not delete themes" on, only what the plugin made and can make again goes, glass-evo and the decoder (fetched again at a press), the catalogue's cache, the previews, the kept zips and the Manager's own state; everything else under Glass's Internal Storage stays, the meter and spectrum themes, the face themes, the uploaded fonts, your own pictures for the screen, the forecast's place, a development key and any file you put there. With the switch off everything but the backups goes. A reinstall takes its settings from the newest backup, so a player comes back as it was; to start truly afresh, remove the backups from the Backups tab before the uninstall.

## Reporting a problem

**Make a report** on the Status tab, under Find a problem's findings, builds the report for you, whatever the checks said:

1. **Start.** Glass logs in full from here, and the display starts again so its own lines are full too. The log level goes back by itself: when the report is made, on Cancel, after ten minutes, and after a restart of the player in between, which is a fair way to reproduce a problem that shows at start.
2. **Reproduce.** Do what goes wrong. When it has happened, say in a line what you did and what you saw, and press the button.
3. **The system log.** The player's system log is sent to Volumio's log server through Volumio's own submitter, the one the player's dev page uses: the kernel's and the player's journal, with Glass's lines of those minutes in it, the configuration and the network details, passwords left out. Its link joins the report.
4. **The report.** Your words, the minutes it was reproduced in by the player's clock and the log level Glass wrote at in them, the log's link, what the checks found, and the status sheet as it stands, its glass-evo section with it; the addresses and the forecast's place stay hidden in it unless revealed.

<p align="center"><img src="images/status-report.png" width="720" alt="The report: the user's words, the window, the system log's link, the findings and the sheet"></p>

Hand it over one of three ways. **Open a GitHub issue** at [foonerd/glass](https://github.com/foonerd/glass/issues) for a defect: the issue opens through GitHub's form with the boxes the player knows filled, the Volumio and Glass versions, the device and its RAM, the screen, the theme on show, the source while something plays or is paused, the performance profile and the log's link. What happened holds your words and the report's head; the whole report is on the clipboard, and the box says to paste it there where the address cannot carry it. What you expected, the steps and the tick for full logging are yours to give there, and nothing is sent until you send it on GitHub. **Copy for the forum** for a question or anything else, and paste it into a post on the community forum; a report longer than a post takes is cut at a line with a word that the file has the whole. **Download the report** saves the whole as a text file named by the player and the minute, for an attachment or a mail.

On a player with no way out to the internet the log cannot be sent: the report says so, and **Download the system log** gives the file to attach. The addresses in the status sheet stay hidden unless "Reveal addresses" is pressed; the system log itself carries the player's network details, as every Volumio log does.
