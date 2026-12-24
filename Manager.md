# The Glass Manager

The Manager is a web application the plugin serves on its own port, 5582 unless the settings page says otherwise. It holds everything that manages the display rather than operates it. The settings page opens it in the same window (inside Volumio's iframe page, with its title bar and way back, which is how it is used on the player's own display) or in a tab of its own, and any browser on the network reaches it at `http://<player>.local:5582/`. Like Volumio's own interface it has no login: it is for the network the player is on.

A tab can be named in the address, `http://<player>.local:5582/#catalog`; otherwise the page opens on the tab last looked at in this browser.

Volumio's interface opens every `openUrl` button in a new tab; the "Open the manager here" button therefore uses the interface's `oauth` button type, the one it navigates in place, with the iframe page as its performer URL (the two query parameters it appends are ignored). Inside Volumio's page the Manager's inputs take the kiosk's on-screen keyboard through the `volumio-input-focus` and `volumio-keystroke` messages.

The port and the address are set on the settings page (`managerPort`, `managerHost` in the plugin's configuration). A new port is taken at once and the buttons follow; a port something else holds is refused and the old one stays. The address is the name the buttons and the status page use: empty is the player's name with `.local`, or an IP address or host name where `.local` names do not resolve.

The page is `plugin/manager/manage.html`, with no framework; it brings two scripts of the Manager's own, `face-page.js` (the Face tab, shared with Anymote) and `lookmodel.js` (the Screen tab's look panel). It reads the plugin's strings in the interface language through the API, so the Manager speaks the languages the plugin does.

## The tabs

| Tab | What it is for | More |
| --- | --- | --- |
| Themes | The themes on the player: put one on show, choose its meters, cut it to another size, package it, remove it; the edition tag rules; Car Dash. | [[Themes]], [[Tailor]] |
| Face | The player's meters live in the browser. | [[Anymote]] |
| Catalog | Themes from the community collection, installed at a press. | [[Catalog]] |
| Appearance | Where the theme sits on the screen, artist fanart, fonts. | [[Artwork]] |
| Backups | Named snapshots of the settings. | [[Backups]] |
| Screen | Whose the screen is, how it looks under glass-evo, what the browser views show, rotation, pointer, touch, and the meters ahead of the sound on a slow screen. | [[Screen]] |
| Video | The picture of a video file the player plays: the switch, the decoder, the sound's delay. | [[Meters-Reference]] |
| System | Releases of Glass and of glass-evo, the performance profile, interactive controls, the network share, logging. | [[Performance]], [[Logging]] |
| Remotes | Serving remote displays, and the remotes connected. | [[Remotes]] |
| Status | Find a problem, make a report, and the system sheet. | [[Troubleshooting]] |
| About | The Glass phoenix, the projects and their credits, the theme contributors, and the ways to support the work. | |

Installs, uploads, removals and upgrades run one at a time. Jobs are followed on the page while they download, check and unpack, and a failure says why: a checksum that does not match, a zip that is not a theme, a download that did not complete.

### Themes

<p align="center"><img src="images/manager-themes.png" width="720" alt="The Themes tab"></p>

Every folder under the meter templates, with the meters it holds and whether a spectrum twin stands beside it. The toolbar has a search over folder and meter names, **Upload a theme zip**, **Render missing previews** and **Refresh**.

Each theme's card offers:

- **Show this theme**: puts it on show.
- **Details**: its meters with their previews, the meter rotation (all meters at random, a list, or one, moving on a timer or with the title), and **Render previews again**.
- **Tailor**: a copy of the theme cut to another screen size and installed beside it, the size of the theme on show offered first, with a switch to stretch to the screen's shape instead of keeping the theme's. The [[Tailor]] page has what the cutter does, with pictures.
- **Package**: the theme's zip for the collection, with a preview of its meters tiled in one picture (the first nine where it has more), handed to the browser when the job is done and kept behind a Download link in the job's row.
- **Even out the bars**: there where the sections of the theme's spectrum name different numbers of bars, which the card says ("64 to 256 bars"). Each section shows its own number; this sets every section to the theme's biggest, as a theme written before a section followed its own number looked. The [[Spectrum]] page has the rule.
- **Remove theme**: the last theme stays, and removing the one on show moves the display to another first.

Tailor and Package run as jobs the tab follows, the package counting the meters shown with the seconds to go, and the theme's card says which job runs on it.

A theme's previews are drawn by Glass's own display, the theme alone, with no face over it: `glass --headless --snapshot` renders every meter of the theme and `--thumb` a thumbnail of each, one theme at a time, and the pictures are kept under `/data/INTERNAL/glass/previews/<theme>/`. When the theme's meters file or the plugin's version changes they are out of date: the pictures stay as they are until **Render missing previews**, or the theme's **Details**, renders them again.

Under the themes, **Theme settings** has the edition tag rules, "Do not switch themes by edition tag" (for reviewing a theme: the rules kept and not applied while it is on, the Status tab saying so) and "Do not delete themes", the same three settings as the settings page ([[Settings]] has them), and **Car Dash** puts a day theme and a night theme on show, at two times by the player's own clock or at sunrise and sunset (the [[Themes]] page has it).

A theme zip sent from the browser installs the way a catalog theme does, in any of the layouts the catalog holds: one folder, files at the zip root, a `templates/` prefix, a bundle of folders, or meter and spectrum twins.

### Face

<p align="center"><img src="images/manager-face.png" width="720" alt="The Face tab, here carrying the Glass interface: the theme with glass-evo's date, a flip clock and the bar of controls, the player standing still"></p>

The player's meters live in the browser: the theme on show and the meter the player shows, drawn by the display's own engine compiled for the browser, with the levels as they play. It follows the player's screen when the music stops: the persist countdown, then a banner that says the player is stopped or paused and the display has left, until it plays again.

With glass-evo installed, the tab can show glass-evo's face over the theme, the clock, the date and the controls as on the player's screen, and the banner is then left out. Whether it does is the Screen tab's choice, "The Face tab and Anymote show" (below, and on the [[Screen]] page). When the player plays a video file with the picture on, the tab shows the film in the theme's box as [[Anymote]] does: the browser plays the file itself, muted, in step with the sound in the room.

The tab brings the configuration, the theme, the fonts and the icons as a remote display does, keeps them in the browser by checksum so a second visit fetches only what changed, and takes the frames and the player's state from the Manager as one event stream; it follows the player's theme and meter as they change, and a button puts it full screen. The tab checks that the player is still there as [[Anymote]] does: when the player goes without a word the line under the face says "Waiting for the player" about a quarter of a minute later, the face shows that the player is away as Anymote's does, and the tab shows the player again within seconds of its return. A tap or a drag on the theme's controls acts on the player as on its own screen, through the Manager, when the controls are on (the [[Meters-Reference]] has the keys; the setting is the System tab's).

**Open Anymote** opens the same face on a page of its own, `/anymote` on the Manager's port, for any browser: it fills the window, one tap takes the screen, and a phone or a tablet keeps it on its home screen as a full-screen app. The [[Anymote]] page has the ways to full screen and the kiosk lines; the [[Contracts]] page has the module's contract under "The browser face".

### Catalog

<p align="center"><img src="images/manager-catalog.png" width="720" alt="The Catalog tab"></p>

The index that glass_templates publishes (`catalog/index.json`), fetched with its ETag and kept on the player. Entries are browsed by size, kind and state; the size filter starts at the size last chosen in this browser, else at the size of the theme on show. An install downloads the zip, checks its size and SHA-256 against the index once it has arrived, opens it, checks that the folders it holds are the ones the index names, unpacks each into the meter or spectrum tree through a staging directory that replaces the folder in one rename, records the checksum in `catalog/installed.json`, and draws the previews. A changed zip shows as an update; a folder that exists without a record shows as present. The [[Catalog]] page has the tab, its filters and what an install checks.

### Appearance

A header badge says when a newer Glass is known, and another when a newer glass-evo is; playback is paused before Glass restarts the backend (an upgrade or a rollback, a return to stable, the System tab's restart), so the backend goes down with the player at rest rather than mid-track, and the restarted backend stands stopped at the same track; the glass-evo release's manifest is read before any download, so the System tab says the least Glass a glass-evo needs before it is taken. A Display section first, the theme's place on the screen and nothing else: whether the theme is fitted to the screen, whether the album art shows blurred behind the theme, where it leaves part of the screen bare or its pictures are transparent, Scale, the theme at a share of its own size (10 to 99 percent, never larger; a share turns Fit off), Position, the centre, an edge, a corner or X and Y of your own (which may be negative), and Margin, a share of the screen's shorter side up to a quarter, one share for every edge or each its own, which insets a fitted theme on every edge (equal margins centring it, unequal ones shifting it, so a screen of any size is sized and placed in percent) and keeps a placed theme off the edges its position puts it against, none when centred; the plugin's settings page has the same choices but the margin, and the display starts again with the change. The Status tab's "On the screen" row says how the theme sits. The meters' lead on a slow screen is on the Screen tab, and the picture of a video file on the Video tab. Then the artist fanart settings and the clearing of the fanart cache, and the fonts: the face each text style is set in, built in, uploaded here or one of the player's own, and the upload of fonts of your own. The [[Artwork]] page has where the pictures come from, how to bring your own, and the fonts.

### Backups

<p align="center"><img src="images/manager-backups.png" width="720" alt="The Backups tab"></p>

The settings backups: create, restore, delete, download as a zip, and upload a zip as a backup (checked the way a restore checks it, and named by the file, without `glass-backup-` and `.zip`, with a number when the name is taken). Settings move from one player to another this way. The [[Backups]] page has the detail.

### Screen

<p align="center"><img src="images/manager-screen.png" width="720" alt="The Screen tab"></p>

What the display draws on now and whose the screen is, with a button to the screen's facts on the Status tab.

With glass-evo installed (the System tab gets it):

- **Who owns the screen**, the kiosk or glass-evo, with the button that hands it over, **Use glass-evo on the screen**, or back, **Give the screen back to the kiosk**; each asks first.
- **Face size**: Normal, Large (for a hand at arm's length) or Car (for a glance while driving), kept as chosen.
- **The Face tab and Anymote show**: whether the browser views carry glass-evo's clock and controls over the theme, kept as chosen, and followed at once by a page that is open. The line under it says what the pages carry now. The views are Glass's picture, never a copy of the player's screen: a kiosk's own pages do not appear in them.

| Choice | While glass-evo owns the player's screen | While the kiosk owns it |
| --- | --- | --- |
| the Glass interface while glass-evo holds the player's screen (as a player starts) | the theme with glass-evo's clock and controls over it | the theme alone |
| the Glass interface, always | the theme with the clock and controls | the theme with the clock and controls |
| the theme alone | the theme alone | the theme alone |

  Under a kiosk the first and the third choice show the same; they differ once the screen is handed to glass-evo. The choice is there with a glass-evo that carries its face for a browser; without one the pages show the theme alone. The [[Screen]] page has it [in full](Screen#the-face-tab-and-anymote-show).
- **How the screen looks**: a row of looks to choose from, a likeness of the player's screen with the theme's frame placed on it as the display places it (the bar of controls drawn as the screen shows it, and not at all in the idle likeness when the look lets the bar leave the idle screen, its band kept). **Save as a look…** keeps the look as adjusted under a name of your own among the looks on this player, written as a face theme (a folder with a face.txt under the player's faces), and its card is chosen at once; **Remove this look**, pressed twice, takes a saved look away (a look glass-evo ships, and the built-in, cannot be removed or written over) (fitted into the screen inset by the margins, or at its Scale at its Place off the edges, or at the set position, cropped where it runs past the screen), and a section each for Colours, Backgrounds, Clock, Date, Buttons, Lists, the shape the queue and the browser take on the screen, and More sheet, what the two arrows at the top of the More sheet step: the meters of the theme on show, as it comes, or the installed themes; with **Save** and **Put everything back**. The glass-evo wiki's Face-Themes page has it.

On a screen that is Glass's own, with no kiosk on it: the **rotation** and the **pointer**, with what the player's hardware suggests beside them, and **Touch**, the mapping from the panel to the picture (as the panel reports, swapped or mirrored, or calibrated) with **Calibrate on the screen**.

The [[Screen]] page has the detail.


The tab also switches the panel off and on and sets a backlight's brightness, while a display is on the screen: the state and the means it was switched by are shown, and a backlight may dim while nothing plays, a switch off unless turned on with its own brightness when idle; [[Screen-Power]] has the same through Volumio's endpoint, for an IR remote, a script or Home Assistant.

**The screen and the sound**, a panel of its own under the screen's: **Meters ahead of the sound**, 0 to 200 milliseconds, 0 unless set, for a screen whose own path to the eye runs behind the sound, a TV over HDMI among them; the tap publishes each measurement that much before its audio is heard, so the needles and the sound meet at the eye, whatever theme shows. Remote displays follow it, and the picture of a movie does too. The Status tab's Screen row says the lead in force.

### Video

The picture of a video file the player plays, everything of it in one place. **Show the picture of a video file** (off unless set): when the player plays a video file from a NAS, a USB drive or the internal storage, its picture is decoded beside the sound and shown where the theme on show gives it a box, the theme's `video.*` keys ([[Meters-Reference]]), held to the sound by the player's own clock with the sound's delay on this player measured from the film's own loudness against what the tap hears; the Light and Minimal performance profiles hold it off, and the Status tab's Movie row says what the display does with it. Under the switch the decoder's line and its button: the player's own decoder, evovpeg, is fetched by the player itself the first time the picture is wanted and none serves, or an older one than the release names (a fetch that failed is tried again an hour later), and by **Fetch the decoder** at once; from its release, one archive for the player's architecture, held to the release's signature by the project's key and to the signed manifest inside before anything is unpacked, and kept under the player's own folder; until it lands the image's own ffmpeg serves where the image has one. The player itself downloads the archive, the browser takes no part, and while the decoder this Glass names is not in place the tab says which file that is; a player that cannot reach GitHub takes the same file by hand through the System tab's Install from a file. **Remove the decoder** takes it away again and holds the fetch by itself off until the switch is turned off and on, or the backend starts again. **Sound output delay**, 0 to 2000 milliseconds, empty unless set: how far the sound at the output runs behind the player's position, for the movie's picture; left empty the player measures it and the Status row says measured or, until it has, assumed; a number set is kept as set, for a player where the picture and the sound do not meet. The plugin's settings page has the switch too. The display starts again with the change. The Face tab, [[Anymote]] and the [[Remotes]] show the film in the theme's box as the player's screen does.

**Which files.** A file the player plays from a NAS, a USB drive or the internal storage (its path under `mnt/`), with one of the suffixes `.mp4`, `.m4v`, `.mov`, `.mkv`, `.webm`, `.avi`, `.ts`, `.m2ts`, `.mpg`, `.mpeg`, `.wmv` or `.ogv`, in either case; a stream is never one, even with a picture in it. The player's screen and the Linux and Windows remotes decode all of them. The Face tab and Anymote show only what the browser plays itself: `.mp4`, `.m4v`, `.mov`, `.webm` and `.ogv`, with H.264, VP8, VP9 or AV1 in every browser and HEVC where the device has the block ([[Anymote]]); the others show on the player's screen only, and the page says so in its corner. Whether Volumio lists and plays a given file is Volumio's own; Glass shows the picture of what the player plays.

### System

<p align="center"><img src="images/manager-system.png" width="720" alt="The System tab"></p>

What acts on the player:

- **The player**, at the top: **Restart the backend**, Volumio's service started again with the player's interface and this Manager, in about half a minute; **Reboot the player**, through the backend's own reboot as the Volumio menu does it; and **Shut down the player**, through the backend's own shutdown as the Volumio menu does it. Each asks first, and the shutdown's question names the player. After a restart or a reboot the page says the player is going down and reloads itself when the player answers again. After a shutdown it says the player is shutting down and, once the player no longer answers, that it is off: the player starts again only at the player itself, by its power button or its power supply, and the page is reloaded by hand then. For a player with no keyboard and no Volumio page at hand, and for the maintenance of many players in a row.
- **Glass releases** and **glass-evo**, each with its installed version, the latest release, and the way back; "Offer test releases" and "Install from a file" (all below).
- **Back to the stable release**: the latest release that is not a test release in place, of both, and the settings back to its defaults, after asking what is kept ([below](#back-to-the-stable-release)).
- **Performance**: the profile that sets the frame rate, the rotation quality and the transitions together (Full, Standard, Light, Minimal, Auto for the board, or Custom, which keeps what the settings page says; the [[Performance]] page has the rows), and the governor's switch: the display lowers its rate when it cannot keep up with a theme, and the panel and the Status tab say "lowered to" while it does.
- **Interactive controls**: whether a theme's indicators and buttons act when tapped, as the theme says, on for every theme, or off for every theme (the [[Meters-Reference]] has the theme keys).
- **Themes over the network**: whether computers on the network may edit the theme folders through Volumio's Internal Storage share (the [[Skin-Creation-Guide]] has the workflow).
- **Logging**: the level of what Glass writes to the player's journal, errors only to trace, the targets at the fine levels, the last three hundred lines on the tab and the last thousand as a file (the [[Logging]] page has the levels and targets).
- **Language**: the words of this Manager, Anymote and the face's dates, as the player's language setting in Volumio or one of the eleven languages Glass ships, applied at once; the page loads again in the new words. The same setting as **Language** on the plugin's page ([[Settings]]); the Status tab's Player section says the language in force and whose word it is.

While PeppyMeter Screensaver's own folder still holds themes, a panel says how many and how much space, and wipes its two theme trees behind a confirmation; Glass copied them once at its first install and reads its own folder, so they only take space, and nothing else of that folder is touched.

### Remotes

Whether this player serves remote displays (off until turned on here), the three ports, pre-filled and applied at once with a port something else holds reported, the frames daemon's state, and the remotes connected: name, address, release, screen, since when, whether frames reach them, and a link to each remote's own settings page, opened in this window. The [[Remotes]] page has the wire, the client and its two flavours.

### Status

<p align="center"><img src="images/manager-status.png" width="720" alt="The Status tab"></p>

**Find a problem**, a guided diagnosis: pick what is wrong from thirteen symptoms (four of them glass-evo's own: the face on the screen, the look panel's likeness against the screen, the forecast, and browsing, search and the queue) and the Manager runs the checks it can run itself over what it knows, the sheet, the screen's facts, the release state and Glass's lines in the journal, and lists likely causes first, with a button to the tab where each is set; the [[Troubleshooting]] page has the checks in words.

Under the findings, **Make a report**: Glass logs in full while the problem is reproduced, the player's system log goes to Volumio's log server through Volumio's own submitter, and the report, your words, the window and the log level, the log's link, the findings and the sheet, is opened as a GitHub issue through its form with the boxes the player knows filled, copied for the forum or downloaded as a file; the log level goes back by itself.

Then the system sheet: a picture of the player in sections, Player, Screen, glass-evo, Audio, Themes, Network and remotes, Face and Anymote, Housekeeping, laid out so a screenshot or its text answers a support question in one go. **Copy as text** puts the whole sheet on the clipboard for a forum post, with a diagnosis's findings when one was run. The player's addresses, and the Manager's and Anymote's links in their address form, stay hidden until **Reveal addresses** is pressed, so a screenshot carries none unless the poster chose to; the copied text follows the same switch.

The rows: the plugin's version and binary, the last install since the backend started with a release zip kept for the other of the pair and what it waits for, whether the display is up, the theme on show, its rotation and the meter on show at the moment, Volumio's version, the board and the backend's uptime, the player's memory (all of it, in use, available, and swap in use) and the other plugins installed, each with its version, whether it is on and whether it puts itself in the audio path, the build the plugin zip carries, the addresses when revealed with the manager's and Anymote's links, the screen's size beside the theme's with the mouse setting and since when the display has been up, what the display draws on and through which renderer and whose the screen is, the kiosk service, the X server and the kiosk's plugins, the screen's rotation and pointer, the touch mapping and its calibration, the panels with their native sizes, the touch panels, mice and keyboards with their event nodes, the backlights, whether the tap is in the ALSA chain, where the switch of Volumio's own outputs leads at the moment (to the tap or past it, by the name Volumio gives the target) and what the player is set to play through, the format of what plays, the theme folders with how many themes and spectrum twins each holds, the face each text style is set in and how many fonts were uploaded, whether the themes are editable over the network share, Car Dash's period and next switch, the interactive controls setting, the Face tab's pages and whether frames flow to them, the artist fanart settings with the artists cached, the performance profile with its rate, the governor and the board, the player's state as the channel saw it last and whether what plays is measured (a live ring under `/dev/shm` while the player reports play; none means either that one of Volumio's own outputs is on and takes the sound above the tap, which the line says with the switch's target, or that the source plays below the tap and is heard but not measured), the displays connected to the channel, whether remote displays are served and on which ports and how many receive frames, each ring with its stream and whether it is live, the catalog, the free space in the player's internal storage, the manager's own address, the logging level, the last upgrade, the last install with its outcome (gone through, or failed or refused with the words), the newest backup, and the last three warnings or errors Glass wrote to the journal. Where glass-evo is on the player the Screen section also says who owns the screen, the component's version, what the last take changed and the face size; Housekeeping says which releases the player is offered; and a row says whether PeppyMeter Screensaver is still enabled.

The **glass-evo** section is the component's own page of the sheet: its version with the least this Glass works with, whether it is older than that, the Glass it needs and the version kept for going back; who owns the screen and how glass-evo holds it, on the screen itself or on an X server of its own; which binary the display runs, since when, and when the component was installed, with a word when the display started before that install and still runs the old one; what the Face tab and Anymote show and whose module they bring, with the pages open; the look chosen and where it comes from, your own, shipped or built in, or named but not installed, how many skies it brings, and whether the theme on show brings a look and skies of its own; the picture when nothing plays, found or missing; When the player stops; the face size; whether the look shows the buttons; and the forecast, its place hidden with the addresses until revealed, the unit, the span with today's place beside the week where one is chosen, the reading's age and the last request's error. Network and remotes also has the remotes connected, each with what it is, its version, whether a later release is out and, where its clock is five minutes or more from the player's, by how many minutes; Themes has the theme on show's own files, each found or missing where the display looks (every file it names, with the ones the display does without marked optional, see [[Themes]]); and Housekeeping has glass-evo's problems in words: a display older than the component's install, a component older than this Glass works with, a look or a picture named but missing, a place set with no reading.

### About

The Glass phoenix, opened full screen at a press, then the projects and their credits: Glass, glass-evo and the evo framework, each with its address and a QR code to scan from a phone; the theme contributors, credited through Glass Templates (formerly Peppy Templates); and the ways to support the work, Ko-fi and GitHub Sponsors, each with its code. The QR codes are drawn on the player, and every address is one of a fixed list the page knows. The phoenix is licensed artwork and may be used only in reference to Glass, glass-evo or the evo framework, and for nothing else; the tab says so at its foot.

## Upgrades

The System tab shows the installed version and the latest release on GitHub (checked a minute after the Manager starts, once a day after, and on demand; a newer release is announced in the page's header on every tab). When the release is newer, a press and a confirmation upgrade:

1. The plugin zip is downloaded and checked against the digest the release carries. A download whose connection breaks, stands silent for a minute or meets a failing server is carried on from where it stood: what has arrived is kept and the rest asked for, after 2, 4 and 8 seconds for tries in a row that brought next to nothing, and a failure is reported only when those run out. What had arrived is kept then too, and the next try carries on from it rather than from the first byte, so a slow or brittle link gets there in several goes; the whole is held to its digest before anything is installed, and a kept part that turns out not to be of the file is dropped and the file brought down once more. The same holds for the glass-evo component, for the movie's decoder and for a theme from the catalog.
2. A settings backup is written, named `before-<version>` after the version being installed, with the date and time behind it when that name is taken. These automatic backups are kept to the newest five; backups with a name of your own are never touched, unless the name has that form.
3. The meter and spectrum configurations are snapshotted, and the installed plugin is kept as a zip under `/data/INTERNAL/glass/upgrade/`.
4. The player's own plugin manager replaces the plugin and runs its install script (the settings in `/data/configuration` stay), the configurations go back, and the player's backend restarts so the new code loads.

The page follows the job, waits for the new version to answer, and reloads. The kept version can be put back the same way, from the same tab.

### glass-evo

<p align="center"><img src="images/manager-system-glass-evo.png" width="720" alt="glass-evo on the System tab"></p>

Under Glass's own release, the System tab has [glass-evo](https://github.com/foonerd/glass-evo), the Glass interface for the player's own screen: **Get** it, **Update** it, **Go back** to the version before, **Remove** it. The release is read from GitHub, its zip checked against the release's checksum, this player's binary and the module for a browser checked against the component's own list, and the version in place kept for going back. Getting it changes nothing on the screen: the screen is handed over on the Screen tab. Glass and glass-evo each name the least of the other they work with; a version outside that is not installed. The pair moves forward together: an upgrade of Glass brings glass-evo along to the release that goes with the new Glass, the one of its own version where published, else the newest it works with, installed first and put back when the upgrade does not go in. Where it cannot be brought along (its release out of reach, its zip not checking out), Glass goes in alone, the last-upgrade line under the release says glass-evo stayed and why, and Update brings it. A rollback of Glass takes glass-evo back with it where the one in place needs a later Glass. It is removed only while the kiosk owns the screen.

### Test releases

A release of Glass or of glass-evo is first published as a pre-release, tried on the project's own players, and then made the latest; until then no player is offered it. "Offer test releases" on the System tab is for a player that wants a release as soon as it is published: with it on, the Manager offers the newest of the repository's last ten releases, a pre-release among them, marked "test release" beside its version; with it off, as every player has it until someone turns it on, it asks for the latest as before. It holds for Glass and glass-evo alike, the choice is looked up the moment it is made, and going back to the kept version works as ever. The status sheet says which releases a player is offered. A remote display has the same switch on its own settings page, so a remote beside a player on test releases can follow it; the [[Remotes]] page has it.

### Back to the stable release

The System tab has one act that brings a player back to a known state: the latest release that is not a test release, of Glass and of glass-evo where it is installed, and the settings as that release comes with them. It is the way out for a player that took a test release, and the state to bring a player to before asking for help.

It asks first, part by part, what is kept. Each question is answered yes or no, and each comes with a suggested answer; a question is asked only where it means something on the player.

| Question | What it covers | Suggested |
| --- | --- | --- |
| Keep the screen's set-up? | Rotation, touch mapping and calibration, the pointer, the picture's position, the display's output. | yes |
| Keep the network set-up? | Remote displays served or not and their ports, the Manager's address and port, the themes on the network share. | yes |
| Keep glass-evo on the player's screen? | Asked where glass-evo holds the screen. No gives the screen back to the kiosk. | no |
| Keep the theme on show? | The theme and meter on show, the random choice, the rules by tag, the fonts, the fanart show. | no |
| Keep glass-evo's look? | Asked where glass-evo is installed: the look, the adjustments, the size, what the Face tab and Anymote show. | no |
| Keep when the display shows and what a touch does? | The delay, the persist time, what a touch does, the interactive controls, Car Dash. | no |
| Keep the performance and logging settings? | The profile, the frame rate and governor, rotation, spools and scrolling, the start animation, the log level. | no |
| Keep taking test releases? | Asked where the player takes them. No turns that off. | no |

Never touched, whatever is answered: the installed themes, fonts, looks and backups, the fanart key, and whether an uninstall leaves the themes.

After the last question the whole is said once: the versions each of the two goes from and to (a player already on the stable release keeps it), what is kept and what goes back to the defaults. Nothing has happened until **Go back to the stable release** is pressed. Then, in this order:

1. The stable Glass is downloaded and checked against its release's digest. Nothing is changed before it is there.
2. A settings backup named `before-stable` is written (with the date and time behind it when that name is taken). Without it nothing is changed.
3. glass-evo, where installed, is stepped to its stable release, the version in place kept for going back.
4. The screen is given back to the kiosk, unless glass-evo was kept on it.
5. The settings are written: the defaults of the stable release itself, read from its zip, with the kept parts laid over them. A setting a later release wrote and the stable one does not know goes.
6. Glass is replaced through the player's plugin manager, as an upgrade is, and the backend restarts. On a player that already runs the stable release only the backend restarts, on the new settings.

A step that fails puts the settings back from the backup and glass-evo back to the version before, and the job says what failed. To undo the act afterwards, restore `before-stable` on the Backups tab, and upgrade again from the System tab with "Offer test releases" on if a test release is wanted back.

### Play here

An extra, off unless set: the switch serves the player's sound to [[Anymote]], the Face tab and the remote displays ([[Remotes]]), where a **Play here** button then plays what the player plays on the device that shows the page or the remote, a quarter to half a second behind the room, at the stream's full level before the player's volume (the page and the remote have a volume of their own). The sound travels over the Manager's port only; a small server on the player (outcast-lite, shipped in the plugin) starts when the first listener asks and leaves half a minute after the last one. A listener whose device went without a word is let go within about half a minute, as one that left. Off, the button is hidden and the player refuses.

**Sends up to** caps the sample rate: a stream above the cap is resampled on the player to 16-bit at the cap, for a phone on weak Wi-Fi or a television that cannot take hi-res; a stream at or below it passes as it is. The player's own sound is never touched. The Status tab's Audio section says whether the sound is served, to how many, and in what shape; Find a problem has a symptom for it.

### Install from a file

An extra for a player that cannot reach GitHub's files or reaches them too slowly, while another machine in the house can: the release zips are downloaded there and installed from the System tab. It is off on every player until "Install from a file" is turned on; off, the player refuses such uploads rather than hiding the control. The files are the zips as GitHub publishes them, `glass-<version>.zip` and `glass-evo-<version>.zip`, and "Install the files" sends them to the player. Every Glass goes with a glass-evo of its own, so an upgrade by file from an older pair takes both zips, chosen together in the box or given one after the other: a zip that needs the other of the pair, a Glass wanting a newer glass-evo than the player has or a glass-evo wanting a later Glass than runs, is kept on the player until the other comes, and the two then go in together, the glass-evo first, held to the Glass that will run. The box says what is kept and what it waits for, with Discard; the Status tab's Last install row and Find a problem say it too. A glass-evo zip alone goes in at once when the Glass installed works with it, and a Glass zip alone goes in at once when the glass-evo installed works with it or, where the player can reach GitHub, with the glass-evo it needs fetched as the online upgrade fetches it.

Before anything is touched, each file is held to the signature it carries inside: every release archive holds a manifest of every file's digest and the manifest's signature, made with the project's key, and the Manager checks the signature with the public key it carries and every file against the manifest, with no network at all. A file that is not the release as published is refused and nothing is installed. An archive published before signing carries no manifest, and is looked up by the version it says it is and held to that release's digest on GitHub's API instead; where that is out of reach, such an archive cannot be verified and is refused. A Glass zip then goes in as the online upgrade does, the settings backed up, the installed plugin kept for going back, the backend restarted. Glass and glass-evo are a pair: a Glass that needs a newer glass-evo than the one installed takes the glass-evo zip given or kept with it, fetches the latest released where the player sees one that satisfies it, and is kept for the glass-evo zip otherwise; a glass-evo zip is held to the Glass installed as any release is, or kept for the Glass zip it needs. One zip of each kind is kept at most, the newer replacing the older; a kept zip survives a restart of the backend, goes in with an online upgrade of Glass that it fits before any is fetched, and is let go when it becomes moot, the version installed or older than the pair works with. Any version but the one installed can be given, an older one included, so a given release is a way back.

#### The movie's decoder

The same box takes the player's own decoder for the picture of a video file, the one component a player otherwise fetches from GitHub by itself. "Choose the decoder's archive" and "Install the decoder" send one file to the player: the decoder's release archive for the player's architecture, of the version this Glass names, as GitHub publishes it on the evovpeg release's page. The box names the file, such as `evovpeg-<version>-arm.tar.gz`, and its address, and says what stands on the player now. The player holds the file to the signature it carries inside, with no network, and puts it in place as a fetch does; the display starts again with it. Any other file is refused with the right file's name and nothing is touched: an archive for another architecture or of another version, a remote's archive, a zip, the decoder's sources. One download serves every player of the same architecture, so the file fetched once on a machine that reaches GitHub is carried to each player in turn; the decoder is not copied out of an installed player, since the installed copy no longer carries the signature another player needs. After an upgrade of Glass that names a newer decoder, the one installed keeps serving until the new file is given.

#### Archives for remotes

The same box has a shelf: the player keeps a release archive for each kind of remote and offers it on the network, so a remote that cannot reach GitHub upgrades from its player. The archives are the remotes' own from the release, `glass-<version>-<arch>.tar.gz` for Linux (`x64`, `armv8`, `armv7`, `arm`), the `windows-x64` zip for Windows, and glass-evo's for the bundle; an Android package is installed by hand and does not go on the shelf. "Choose a remote's archive" and "Put it on the shelf" send one to the player, which holds it to the signature it carries inside, names it by what it says it is, and keeps it. The shelf holds one archive per product and platform: a newer one replaces the older as it lands. A ceiling in megabytes bounds the whole, 128 MB unless set otherwise, 16 to 2048; the box shows what the shelf holds against it, and an archive that would not fit is refused until one is removed or the ceiling raised. A full set of both products for every platform weighs about fifty megabytes. The shelf is behind the "Install from a file" switch: off, nothing is served and a remote goes to GitHub as before.

A remote looks at its player first and at GitHub second, see [[Remotes]]. The recipe for a house whose players and remotes cannot reach GitHub while one machine can: download the release's archives on that machine, install the player from its zips as above, give it its movie decoder's archive, put the remotes' archives on the shelf, and press "Look for a later release" on each remote.

### Signed releases

Every release of Glass and of glass-evo carries `SHA256SUMS`, every asset's digest, and `SHA256SUMS.sig`, that file's signature made in the release workflow with the project's key (Ed25519); every archive in the release also carries, inside it, `MANIFEST`, every file's digest, and `MANIFEST.sig`, so an archive brought by hand is verified without any network. The Manager carries the public key and holds a release to its signature before installing it: from GitHub, the signature over the sums is checked and the zip's digest held to the line the signed sums give it; from a file, the manifest's signature inside the archive is checked and every file held to the manifest. A release whose signature does not verify, or whose sums name another digest, is refused and nothing is installed. A release published before signing carries neither file and installs as it always did, on the digest GitHub states, so going back to an older release keeps working. A remote display holds its own upgrade to the same signature, see [[Remotes]]. To check a release by hand, download the three files and run `sha256sum -c SHA256SUMS --ignore-missing` and `openssl pkeyutl -verify -pubin -inkey release-signing.pub -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig` with the public key from the repository's `keys` folder.

Where the Manager itself does not come up, the same act is run from a shell, as the volumio user on the player:

```sh
curl -fsSL https://raw.githubusercontent.com/foonerd/glass/main/get-glass.sh | sh -s -- --stable
```

It asks nothing and takes the suggested answers: the latest stable Glass in place, the settings as that release's own plan makes them with the screen's and the network's set-up kept and test releases off, after a backup named `before-stable`. It leaves glass-evo and whose the screen is as they are; the Manager, once it is back, has both.

## Files on the player

```text
/data/INTERNAL/glass/
  templates/              the meter themes
  templates_spectrum/     the spectrum themes
  backups/<name>/         the settings backups
  fonts/                  fonts uploaded to the player
  faces/                  face themes of the user's own
  catalog/index.json      the index as last fetched, with its ETag
  catalog/installed.json  what was installed from the catalog, by name and checksum
  catalog/thumbs/         catalog thumbnails as they were looked at
  catalog/downloads/      zips and staging folders while a theme installs, uploads, is cut or
                          packaged; a packaged theme's zip stays for its Download link
  previews/<theme>/       <meter>.png and <meter>.thumb.png, with a stamp
  upgrade/latest.json     the latest release as last checked
  upgrade/state.json      the kept version and the last upgrade's outcome
  upgrade/previous-<v>.zip  the plugin as it was before the last upgrade
  upgrade/config/         the meter and spectrum configurations across an upgrade
  evo/                    glass-evo, when got: manifest.json, bin/<arch>/glass-evo,
                          face/glass-evo-face.wasm, themes/, face.txt
  evo.prev/               the glass-evo before the last update, for going back
  evo-state/latest.json   the latest glass-evo release as last checked
  screen-owner.json       who owns the screen, and what the last take changed
  .preserve               there while "Do not delete themes" is on
```

Themes land in the trees the display reads, `base.folder` of the meter and spectrum configurations, `/data/INTERNAL/glass/templates` and `templates_spectrum` by default. Folders and files unpacked by the Manager belong to the player's user.

An uninstall of the plugin removes what is under `/data/INTERNAL/glass`, all but the settings backups in `backups/`, which stay through an uninstall always. With "Do not delete themes" on it removes only what Glass made and can make again (glass-evo, the decoder, the catalogue's cache, the previews, the kept downloads and the Manager's own state): the themes, the face themes, the fonts and your own files stay.

## The API

Every tab works through routes under `/api`, and so can anything else on the network. The [[Manager-API]] page has each route with its parameters, its answer and its errors.

## Theme zips

A zip holds one or more units: a directory with `meters.txt` (installed under `templates/`) or `spectrum.txt` (under `templates_spectrum/`). The unit's folder is the directory's name, or the zip's name when the directory is the zip root or a plain `templates/` or `templates_spectrum/` container. Everything under the unit's directory lands under its folder with paths kept. From an uploaded zip, entries that leave their directory, symbolic links, directories and `.DS_Store` files are left out; a catalog zip with such an entry is refused whole. An encrypted or damaged zip is refused. The same rule generates the catalog's index, so the two always agree.
