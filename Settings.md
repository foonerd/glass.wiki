# Settings

The plugin's settings page, under Settings, Plugins, Installed Plugins, Glass, holds what operates the display. What manages it is in the [[Manager]], which the page opens: themes and Car Dash, the catalog, artwork and fonts, backups, the screen, remotes, the network share, the performance profile, logging, upgrades of Glass and of glass-evo, and the status sheet with its diagnosis.

<p align="center"><img src="images/settings-page.png" width="720" alt="The settings page"></p>

Each section has its own Apply. A change to the display's own settings applies at once: a display that is on the screen starts again with it, and one that is not reads it at its next start. A change to the Manager's port applies at once too.

While PeppyMeter Screensaver is still enabled on the player, the page opens with one section more, "PeppyMeter Screensaver is enabled", and its button **Disable PeppyMeter Screensaver and start Glass**: the two cannot share the audio path, and Glass stays off until that plugin is.

## Glass Manager

| Setting | Default | Meaning |
| --- | --- | --- |
| Manager port | 5582 | The port the Manager listens on, 1024 to 65535. A new port is taken at once and the buttons follow; a port something else holds is refused and the old one stays. |
| Manager address | the player's name with `.local` | How browsers reach this player. Enter the player's IP address or a host name on a network where `.local` names do not resolve. |
| Language | As the player's | The words of the Glass Manager, Anymote and the face's dates: as the player's language setting in Volumio, or one of the eleven languages Glass ships, applied at once. The same setting is on the Manager's System tab. This settings page itself keeps Volumio's language. |
| Open the manager here | | Opens the manager in this window, inside Volumio's own page, with its way back. This is the button to use on the player's own screen. |
| Open the manager in a new tab | | Opens the manager in a tab of its own. |

## Display & Activation

| Setting | Default | Meaning |
| --- | --- | --- |
| Screensaver timeout | 60 s | Seconds without a touch before the meters appear while music plays, 0 to 3600. A touch or a click brings Volumio's interface back, and the timeout runs again. Set the Touch Display plugin's own screensaver longer than this, or turn it off, so the two do not fight. |
| Fit to screen | off | The theme scaled to the screen with its shape kept, so any size in the catalogue can show; the bars left over take the background colour. Touches land on the theme's controls as before. |
| Blurred album art behind the theme | off | Where the theme does not cover the screen, the album art blurred and dimmed instead of the dark colour, as Volumio's own page shows it behind its controls. Nothing the theme paints changes: a theme's own screen picture and everything over it stay as they are, so a theme that fills the screen looks the same either way. Without a cover the colour stays: Volumio's own stand-in picture, which it answers where a track has no cover, counts as none. The Manager's Screen tab sets it too. The Status tab says which of the two shows behind a theme that leaves the screen bare, and Find a problem names the switch when such a theme shows the dark colour. |
| Show the picture of a video file | off | When the player plays a video file from a NAS, a USB drive or the internal storage, its picture is shown where the theme gives it a box (the theme's `video.*` keys, [[Meters-Reference]]), in step with the sound: the sound's own delay on the player is measured from the film's own loudness against what the tap hears, and the meters' lead applies to the picture too. The Light and Minimal performance profiles hold it off. The same switch is on the Manager's Video tab. |
| Scale | 100 | The theme at a share of its own size, 10 to 100 percent, never larger: a theme on a screen bigger than it is can sit smaller still, with the backdrop around it. Below 100, Fit to screen is off. |
| Place | centred | Where a theme that does not fill the screen sits when the position is centred: the centre, an edge or a corner. The Manager's Appearance tab has the same, with a margin that insets a fitted theme on every edge and keeps a placed theme off the edges. |
| Meter Position | centred | Where the theme goes, fitted or not: centred (then placed as Place says), or its top left at Position X and Y, a fitted theme pushed to the top or a corner as much as anywhere else. |
| Position X, Position Y | 0, 0 | The window's top left when the position is manual: X from -3840 to 3840, Y from -2160 to 2160 on this page (the Manager's Appearance tab takes twice that). Either may be negative, to start a theme left of the screen's corner or above it. |
| Mouse support | on | On a touch screen, a touch dismisses the meters. Off for an HDMI screen without touch, so no pointer shows. |
| Interactive controls | As the theme says | Whether a theme's play, mute, shuffle and repeat indicators, its volume and progress bars and its buttons act when tapped: as the theme says (the meters that ask for it), on for every theme that draws them, or off for a pure screensaver. A tap outside a control still does what the touch settings say. Remote displays and the browser face ([[Anymote]]) follow this setting. The [[Meters-Reference]] has the theme keys. |
| Displayport | Display=0 | Which X display the window opens on: `Display=0` is the player's own screen, `Display=1` a second one; a change holds from the display's next start. "No screen of its own: remote displays only" opens no window at all: the tap measures as ever and the player serves remote displays, for a player in a rack. |
| Format / type display | Icon | How a theme's type area shows the format or service: an icon, a text label, or both. A theme may fix its own with `playinfo.type.mode`. |

<p align="center"><img src="images/display-backdrop.png" width="720" alt="A 1280x400 theme on a 1280x720 screen with the album art blurred and dimmed behind it, the switch on"></p>

## Theme

| Setting | Default | Meaning |
| --- | --- | --- |
| Active meter folder | the theme on show | The home theme: the one shown when no edition tag rule matches. The Manager's Themes tab sets it too, with previews. The plugin ships with its bundled `800x480` theme on show. |
| Edition tag themes | empty | Rules that pick a theme from a bracketed tag in the album or folder name, so a vinyl rip opens a turntable theme and a tape rip a cassette, or from the source the music plays from where the name carries no tag, so a web radio stream opens a radio theme; 800 characters at most. See below. |
| Do not switch themes by edition tag | off | For reviewing a theme: on, the edition tag rules are kept and not applied, so the theme on show stays whatever plays; the Status tab's theme row says "the edition tag rules are held" and Find a problem notes it. Off, the rules apply again at once. |
| Do not delete themes | off | On: an uninstall keeps the themes, the face themes, the uploaded fonts and your own pictures under `/data/INTERNAL/glass`, and removes only what Glass made and can make again: glass-evo, the decoder, the catalogue's cache, the previews, the kept downloads and the Manager's own state. Off: an uninstall removes them too. The settings backups stay either way, and an install or an upgrade never overwrites a theme that is there. |

### Edition tag themes

Entries are separated by commas or new lines:

```text
Vinyl=1920x1080_name_Vinyl, Tape=1920x1080_name_Tape, SACD=1920x1080_name_Sacd
```

The left side is the text inside the brackets, matched without regard to case; the right side is a theme folder as the Manager lists it, which must be installed. At the start of playback the album name is read first, then the folder that holds the file; the last `[...]` group in the name is the tag, and anything after the bracket is ignored.

| Name | Tag |
| --- | --- |
| `The Dark Side Of The Moon [Vinyl]` | Vinyl |
| `Meddle [Tape] 1971` | Tape |
| `[1973] The Dark Side Of The Moon [SACD] MCH` | SACD |
| the album `The Dark Side Of The Moon`, in a folder `[1973] The Dark Side Of The Moon [Vinyl] 2016` | Vinyl, from the folder, since the album name has no tag |
| `Dark Side Vinyl` | none: a word outside brackets does not match |

Where the name carries no tag, the source the music plays from stands in as the tag, since a web radio stream or a YouTube video has no album or folder of the listener's making. A tag written in the name wins over the source. Each source answers to a word of its own and to the service id the player reports; a source without a word answers to its id alone, so a plugin that comes later needs no change here.

| Word | Source |
| --- | --- |
| Radio | web radio (`webradio`), the RTL-SDR tuner, and every radio plugin, Radio Paradise, Radio Browser, FIP, Radio France, Personal Radio, Calm Radio, Controradio, JP Radio, Mother Earth Radio and Radio 357 among them |
| FM, DAB | the RTL-SDR tuner (`rtlsdr_radio`), by the station playing; a rule for FM or DAB wins over Radio |
| YouTube | the YouTube plugin (`youtube2`) |
| YouTubeMusic | the YouTube Music plugin (`ytmusic`) |
| Spotify | the Spotify plugin (`spop`) and Soloist Connect (`soloist_connect`) |
| Bandcamp, SoundCloud, Mixcloud, Jellyfin, Podcast | those plugins, by the same names |
| AirPlay | AirPlay (`airplay_emulation`) |
| Local | the files on the player and its shares (`mpd`) |
| any other | its service id, as the player's state reports it: `tidal`, `qobuz`, `radio_paradise` |

A rule by a source's own id wins over its family word, and the most particular word wins: FM over Radio for a station on the tuner.

The words are the listener's own: Glass matches whatever is in the brackets. A vocabulary that keeps rips named alike across a library, as examples rather than a list Glass enforces: for the medium, Vinyl, Tape, Cassette, Reel, 8Track, CD, HDCD, SACD, DVDA, BR, MiniDisc, DSD, MQA, HiRes; for the edition, Live, Mono, Demo, Bootleg, Remaster, Box, Single, EP; for the sources, the words above.

```text
Vinyl=1920x1080_g5_TurnTouch, Tape=1920x1080_g5_TapeTouch, SACD=1920x1080_g5_CdTouch, CD=1920x1080_g5_CdTouch, Radio=1280x720_radio, YouTube=1280x720_tube
```

The Status tab's Theme on show row says when a rule picked the theme, which tag and whether it came from the album name, the folder name or the source; Find a problem notes it under the look.

The Manager's Themes tab has the same three settings, the rules, "Do not switch themes by edition tag" and "Do not delete themes", under "Theme settings".

A match puts that theme on show for the album, as choosing it in the Manager would; the home theme stays what it is, so the next album without a tag comes back to it. A remote display that follows the player follows the change.

## Meter

| Setting | Default | Meaning |
| --- | --- | --- |
| VU-Meter | Random | Which meter of the theme shows: one by name, `Random` for all of them in turn, or `List` for the ones named below. The Manager's Themes tab sets the same with previews. |
| VU-Meters for list | empty | The meters for `List`, separated by commas; the available names are listed under the field. |
| Random Mode | On Title Change | Whether the next meter comes with the next title or after the interval ("Interval"). Shown while the meter is Random or List. |
| Random Interval | 60 s | Seconds between meters, 15 to 1000. |
| Smooth Needle | 2 | The needles' inertia, 2 (quick) to 15 (lazy): how many measurements are averaged. |
| Meter sensitivity (dB) | 0 | -12 to 12 dB. Adds to or takes from the needles' deflection without touching the sound: positive for quiet or ReplayGain-normalised material, negative for hot masters. |

## Frame rate

| Setting | Default | Meaning |
| --- | --- | --- |
| Frame rate | 30 | Frames a second, 10 to 60. Needle meters need no more than 30; records, reels and the analyser look smoother at 60. Glass paints only what changed, so a still theme costs little at any rate; the analyser repaints its box every frame, so 30 suits it on a Raspberry Pi 4; 20 suits a Pi 3 with a large spectrum, 15 a Zero 2 W. |

The Manager's System tab sets the frame rate, the rotation quality and the transitions together as a profile; a value changed here by hand makes the profile Custom. The [[Performance]] page has the profiles.

## Rotation & Reels

| Setting | Default | Meaning |
| --- | --- | --- |
| Rotation quality | Custom | How often turning pictures are redrawn: Low at 4 times a second, Medium at 8, High at 15, or Custom with the values below. A performance profile from the Manager's System tab sets Low, Medium or High; the shipped configuration is Custom at 25. |
| Rotation FPS | 25 | The custom rate, 4 to 30. |
| Vinyl rotation speed | 2.0 | A multiplier on the theme's record speed, 0.1 to 5, with Custom quality. |
| Left spool speed, Right spool speed | 1.0 | Multipliers on the theme's reel speed, with Custom quality. |
| CD changer rotation speed | 1.0 | A multiplier on the theme's disc speed in a CD changer, 0.1 to 5, with every quality. The vinyl and spool multipliers are separate. |
| Adaptive spool speeds | on | Reels turn as real ones do: a full reel slowly, an empty one fast, with the progress of the track or the queue. |
| Reel rotation direction | Counter-clockwise | The reels' direction, for themes that do not say. |

## Text Scrolling

| Setting | Default | Meaning |
| --- | --- | --- |
| Scrolling mode | Custom | Where the scrolling speed comes from: the theme's `meters.txt` (40 when it says nothing), the default of 40, or the three values below. |
| Artist scrolling speed, Title scrolling speed, Album scrolling speed | 10, 8, 8 | Pixels a second, 5 to 200, with Custom mode. |

Scrolling direction and the ticker are the theme's; the [[Meters-Reference]] has them.

## Animation settings

| Setting | Default | Meaning |
| --- | --- | --- |
| Start/Stop Animation | on | Fade the meters in when they appear and out when they leave. |
| Transition effect | Fade | Fade, or none. |
| Transition duration | 0.5 s | 0.1 to 5 seconds. |
| Transition colour | Black | The colour faded through, black or white. |
| Transition opacity | 100 percent | How solid the fade is, 0 to 100. |

The same fade plays between meters when the theme rotates them.

## Playback Behaviour

| Setting | Default | Meaning |
| --- | --- | --- |
| Keep display active after pause/stop | 30 seconds | How long the meters stay after playback pauses or stops, so a track change (which the player reports as stop then play) does not blink the screen, and a short pause does not restart the display. "Disabled (stop immediately)", 5 seconds, 15 seconds, 30 seconds, 1 minute, 2 minutes or 5 minutes. |
| Time display during persist | Freeze track time | While paused: "Freeze track time" keeps the track's time as it was, "Show persist countdown" counts down to when the display leaves. |
| Queue progress mode | Single Track | Whether reels and the tonearm follow the track ("Single Track") or the whole queue ("Full Queue"). A stream, or an empty queue, follows the track. |

## Where the settings live

| File | Holds |
| --- | --- |
| `/data/configuration/user_interface/glass/config.json` | The settings page's values and the manager's own. |
| `/data/INTERNAL/glass/config/meter.txt` | The display's meter configuration: the theme on show, the meter selection, and the values above that the display reads. |
| `/data/INTERNAL/glass/config/spectrum.txt` | The spectrum configuration: where the spectrum themes live, and under `[current]` the `size`, the number of bars a theme of the previous engine's kind draws (20 unless set). |

The three are what a backup holds; the [[Backups]] page has how they move between players.
