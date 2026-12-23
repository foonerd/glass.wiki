# Remote displays

A remote display is Glass on another machine, showing a player's meters with the player's theme, or a theme of the remote's own, and the player's fonts and icons, drawn by the same pipeline the player draws with. The player provides five things; the remote brings the rest into a home directory of its own and reads it as it would read the player's. For a device with nothing installed, a phone, a tablet or any browser, [[Anymote]], any remote, a remote from anywhere, is the same face on a page the player's manager serves.

1. **Frames**: the tap's measurements, one datagram per hop over UDP.
2. **The channel**: the player's state and commands, over TCP, as the local socket carries them.
3. **Configuration and assets**: the meter and spectrum configurations, the theme on show, the fonts (the multi-script set among them), the player's web fonts, the fonts uploaded to the player and every format icon the player has, over HTTP from the manager.
4. **Artwork**: album art by the player's own URL; artist fanart through the player's endpoint.
5. **A beacon**: how a remote finds a player on the network.

Serving remotes is off until the manager's Remotes tab turns it on; the tab also sets the three ports, pre-filled with 5580 (frames, UDP), 5581 (channel, TCP) and 5579 (beacon, UDP), which must differ from each other and from the manager's port. A change applies at once: the daemon, the channel and the beacon start again on the new ports, and a port something else holds is reported on the tab. In the plugin's configuration these are `remotesEnabled`, `remoteFramesPort`, `remoteChannelPort` and `remoteBeaconPort`. A LAN with no remote carries no frames: frames go only to remotes that subscribed.

A player with no screen of its own, a headless box in a rack, sets its display to "no screen of its own, remote displays only" on the settings page: it opens no window, the tap measures as ever, and the remotes are served. That is PeppyMeter's server mode.

## Two flavours

A remote comes in two flavours. Both are the same display with the same settings page, configuration and menu entries, and one is installed in the other's place whenever wanted: the settings stay.

- **Standalone**, from [Glass's releases](https://github.com/foonerd/glass/releases): the player's theme and nothing over it.
- **Bundle**, from [glass-evo's releases](https://github.com/foonerd/glass-evo/releases): the same display with the Glass interface in it, a clock and the date when the player stands still and a bar of controls (previous, play or pause, next, volume, and more), in the player's look. It shows them where the player's own screen shows them, which is when glass-evo holds that screen; the remote's settings page can have them always, or never. The controls need a touch screen or a mouse on the remote; the clock needs neither. The glass-evo wiki's [On a remote display](https://github.com/foonerd/glass-evo/wiki/On-a-Remote-Display) page has the bundle in full.

| | Standalone | Bundle |
| --- | --- | --- |
| Linux (x64, armv8, armv7) | yes | yes |
| Windows (10 or later, 64 bit) | yes | yes |
| Android (7 or later) | yes | yes |

On Android both flavours are the one app, **Glass Remote**, under the one key: one installs over the other and the settings stay. Android itself refuses an app built on an older Glass than the one installed, so change flavour to one built on the same Glass or a newer one, or uninstall first.

For a device with nothing installed, [[Anymote]] can show the Glass interface in any browser: the player's Screen tab says when ([[Screen]], "The Face tab and Anymote show").

## Running a remote

```text
glass --remote                         # as the remote's settings say; a first start shows where the settings page is
glass --remote living-room.local       # add this player and show it
glass --remote discover                # listen ten seconds for players' beacons and add the first
glass --remote --settings              # the settings page in a browser, of the remote already running or of this one
glass --remote --dev                   # a movable window at the theme's exact size, titled with the meter on show; the window's mode is not kept
glass --remote 192.168.1.20 --manager-port 5590 --name Kitchen --cache /var/lib/glass-remote --config /etc/glass-remote.json
```

A remote is set up on a page of its own, served by the same `glass` process on port 5583 (`page_port` in its configuration) at `http://<remote>:5583/`, and reachable from any browser on the network; the manager's Remotes tab links to it.

<p align="center"><img src="images/remote-page.png" width="720" alt="The remote's settings page, the standalone remote"></p>

The page holds:

- **Players.** The players this remote knows, by name and address, with one on show; a player is found on the network (its beacon, six seconds of listening) or typed as a host name or address with its manager port. A player named by hand is asked, through its manager, which ports it uses, so ports moved on the Remotes tab are found.
- **Theme.** Follow the player: its theme, its meter selection and the rest of its meter configuration, as the player has them; when any of it changes the remote starts its session again with it, and the player sends its configuration to every display that connects to the channel, so a change made while the remote was away is taken up when it returns. With "Show the same meter as the player" on, as it is by default, the remote shows the meter the player's own display shows and moves when it moves, and a step by hand on the remote (a theme's own next and previous buttons, or the More sheet's arrows) moves the player's screen and every other view with it; where one meter is set on the player, a step there or here makes the meter stepped to that one, and the remote carries on without starting its session again. Off, the remote rolls its own meter of the theme under a random or list selection, and a step by hand is the remote's alone. Or an own theme: one of the player's installed themes, kept whatever the player shows, with this remote's own meter rotation (all at random, a list, or one meter, on a timer of 15 to 1000 seconds or with the title); the theme's files come from the player. Or a theme from a folder on the remote's own machine: name the folder on the page (a disk of that machine's, or a network share mounted there; on Windows a UNC path such as `\\player\Internal Storage\glass` serves) and choose one of the themes it holds, with the same meter rotation. The page reads the folder when this way is chosen, when another folder is named, and at "Read the folder"; the line beside that button says what the read found or why it failed, and the page's Status row "Themes folder" says how the folder's last read went, whoever read it. A theme that is saved stays the page's choice while its list cannot be read (the player off, the folder away), marked so in the list, and Apply leaves it and its meters as they are; a way with no theme to send is not applied, and the page says what is missing. The folder holds theme folders, or a `templates` folder with `templates_spectrum` beside it, as the player's own data folder under Internal Storage is laid out; naming that `templates` folder itself finds the twins beside it. Such a theme is read where it is, so a skin edited in that folder shows on the remote when it starts its session again; the fonts and icons still come from the player. A remote with an own theme, or a folder's, keeps that theme whatever the player shows, and takes everything else the player hands a display as it changes: who holds the player's screen, the look of the Glass interface, the settings every display takes. It starts its session again for those, and for nothing of the player's theme or meters.
- **The face's Themes tile.** Where the display carries a face (glass-evo), the More sheet's Themes tile and its arrows set to the themes act on the themes of the screen they are on. On a remote that follows the player those are the player's: the gallery lists the player's themes, and a pick or a step changes the player's theme, which the remote follows. On a remote with an own theme the gallery lists the player's themes with the player's previews, the one framed as on show is the remote's own, and a pick changes the remote alone: a variant makes that theme with that one meter the remote's own, Apply theme makes the theme the remote's own with all its meters at random at the pace the remote has, and the arrows step through the player's themes. On a remote with a theme from a folder the gallery lists the folder's themes, and a pick or a step changes the remote alone; the previews there are the remote's own, drawn by the remote itself the way the player's Manager draws its own and kept in its cache until the theme's `meters.txt` is newer, on Linux, Windows and Android alike; each comes onto its card as it is drawn. In both the player is not told: its theme changes from its own screen, from the Manager, or from a remote that follows it. The setting a pick makes is the one this page shows and saves, and the remote starts its session again with it. A pick leaves the gallery, on a remote as on the player's screen, and the theme picked stands in full view. The interface over a remote stays as it is through every start of its session: the bar where it was, and a gallery that stands open while the session starts again for another reason, the remote's settings saved or the player's changed, answered again by itself.
- **The theme's way, from the gallery.** An extra, off unless turned on: on a bundle's page, in the panel The Glass interface, "Change how this remote takes its theme from the Themes gallery". On, the header of the Themes gallery on that remote names the three ways of Theme above as **Player**, **Own** and **Folder**, the one in force lit, and a touch on another changes to it; the gallery stays open and shows that way's themes. Each way keeps the theme and the meter rotation it had: coming back to Own finds the own theme again while the player still has it, coming back to Folder the folder's while the folder still holds it; a way taken for the first time starts from the theme the player shows, or the folder's first. Folder takes a touch only where the page names a themes folder. The player is never told: Player means this remote shows what the player shows from then on, and carries nothing of the remote's to the player. The page's Status panel says "Theme from the gallery", its ways offered or not offered.
- **The player's Volumio page, from the sheet.** An extra, off unless turned on: on a bundle's page, in the panel The Glass interface, "Open the player's Volumio page from the sheet". On, the sheet behind More on that remote has one more tile, **Volumio**, at the top of a column of its own at the sheet's left, and a touch on it opens the player's own page in the browser the machine opens an address with: on Linux through `xdg-open`, on Windows as the system opens a link, on Android as Android does, with no permission the app did not have. The address is the player's own, port 3000 unless the player says another. Which browser comes, and whether it fills the screen, is that browser's own setting. The sheet shuts, the remote keeps running behind the browser, and the player is never told. The other tiles stand where they stand without it, and the cells under the tile are empty. The page's Status panel says "The player's page": where the tile leads and how its last press went, or that it is not offered while the remote shows the theme alone.
- **Spectrum bars.** A section of a spectrum theme draws the number of bands its own `bins` names, on a remote as on the player, from what the player measures for its own theme: a remote's theme at 64 beside a player's at 256 shows 64. The Status panel's **Spectrum bars** says how many the section on show draws of how many are measured, and says where a section names more than are measured, which it cannot show. The [[Spectrum]] page has the rule, and what a remote does once with the numbers in a themes folder of its own.
- **Display.** Full screen (the theme fitted to the screen, keeping its shape, or pixel for pixel, centred), a window, or a frameless window at a fixed position; a frame rate of the remote's own, else the player's. With Fit off, Scale shows the theme at a share of its own size, a tenth to 99 percent, never larger, and Place puts it in the centre, at an edge or in a corner; a share set turns Fit off. Margin, a share of the screen's shorter side up to a quarter, one share for every edge or each edge its own, works in both modes: fitted, the theme fills the screen inset by the margins, its shape kept, equal margins centring it and unequal ones shifting it, so a screen of any size is sized and placed in percent; placed, the theme keeps off the edges its place puts it against, none when centred, and never past the opposite edge. What fills the screen around a smaller theme, and shows through what its pictures leave transparent, is "Behind the theme": as the player says for its own screen, a dark colour, or the album art blurred, the remote's own word. A window that is not full screen is made at the size the theme is shown at. The page's Status says how the theme sits and what is behind it. On an X server with no window manager a window asked to be full screen keeps the theme's size while the display draws for the whole screen, and a theme of another size than the screen shows cut: the Status then has the row **Window** with both sizes, the remote's log says the same, and the ways out are a window manager started with the X server, or Window set to Windowed. On the keyboard, Escape leaves full screen and keeps the display showing in a window, so this page can be used in a browser on the same machine; F takes the screen again; Q quits the remote. "Leave full screen now" and "Full screen now" on the page do the same for a touch screen. These are for the run; the Display setting is what the next start takes. The remote governs its rate as the player does (the [[Performance]] page has the governor), and its page's Status shows the rate it draws at. On a machine with more than one screen, "Screen" picks the one the window opens on, by the system's count; the list fills once the window has opened.

<p align="center"><img src="images/remote-fitted.png" width="640" alt="A 1024x600 theme fitted to a 1280x720 screen"></p>

- **Levels.** A gain from minus twelve to plus twelve decibels for this remote's needles and bars; the player's display and its audio are not touched. A spectrum decay of this remote's own, 0.5 to 0.99, lets a bar fall by at most that share of its height per frame (0.85 fast, 0.98 slowly); empty or 0 shows the bars as the player sends them.
- **Play here.** The player's sound on this remote, through the machine's own audio output, while the player's System tab has **Play here** on ([[Anymote]] has the player's side): a switch and a volume from 0 to 100, both applied at once and kept across runs, never through Apply. The stream comes as the player serves it, over its Manager's port, a quarter second behind the room, converted on the remote to what its output takes. A bundle with the Glass interface has the same under the face's Play here tile beside Mute, the host's word on the tile and the volume on its page. The Status panel's **Play here** row says what the sound is doing: off; off on the player; reaching the player's sound; waiting for the stream; playing, with the stream's shape and the volume; the player stands still; plays on the player only (a DSD stream); too many listeners on the player; not reachable; no audio output here. The remote's log says the same once per change. A player that went without a word (its power lost, a cable pulled) is noticed within about ten seconds: the remote lets its audio output go, the row says not reachable from about a quarter of a minute after the player's last word and for as long as the player is off, and the sound plays again by itself within seconds of the player's return. At a player whose eight places are taken the row says too many listeners on the player for as long as it is so; the remote asks again by itself, a second later, then two, then every four seconds, and plays within seconds of a place coming free. On Linux, **Bit-perfect through ALSA** names a device as `aplay -L` lists it (`hw:0,0`, `hw:CARD=DAC`): the remote opens it directly at the stream's own rate and width, with no resampling and no conversion, so the bits reach the DAC untouched at a volume of 100 (below 100 the samples are scaled on the remote); the Status row then says "bit-perfect through" the device. A device the system's sound server holds, or one that cannot take a stream's shape, is said in the row and that stream goes through the system's output; a machine without ALSA's library says so too. Empty, the sound goes through the system's output, converted to what it takes.
- **The Glass interface**, on a bundle only (the line under the page's title then ends "with glass-evo" and its version). "This remote shows": the Glass interface while glass-evo holds the player's screen (the theme alone when the kiosk does), the Glass interface always (the face whoever holds the player's screen; as installed), or the theme alone (`face` in the configuration: `follow`, `always`, `off`). A remote that has its settings keeps its choice through an upgrade, and a bundle installed over a standalone takes the standalone's settings, which follow the player's screen. The Status panel says whether it is shown now and why: the row "Glass interface" reads "shown" or "not shown" with this remote's choice and who holds the player's screen, and where the kiosk holds it, the choice that shows the interface whatever the player's screen does. The remote's log says the same. Under that row the Status says how the bar of controls was composed: shown or hidden, by the look's word or by this remote's own; the journal says the same once per change.
- **Controls on this remote**, on a bundle: as the player's look says, shown, or hidden. The look's own word is "Show the buttons" under Buttons in the Manager's look panel; this is the remote's word over it, for a screen that takes a finger while the player's does not, or the other way round.

<p align="center"><img src="images/remote-page-bundle.png" width="720" alt="The settings page of a bundle: the Glass interface panel, and the Status row that says whether it is shown"></p>

- **This remote.** Its name, as the player's manager lists it, and the page's port. The language of the face's dates on this remote: as the player's, or one of the eleven languages Glass ships, this remote's own whatever the player's Language setting says; the Status panel's "Language of the dates" row says the one in force. The log level of this remote (error, warn, info, verbose, trace) applies at once, over the environment's `GLASS_LOG`. "Download the configuration" saves it as a file and "Upload a configuration" applies one from this or another remote at once; folder paths in it are kept as they are.

A change applies while the display runs: the session starts again in the same process with the new settings, and the window stays up when its mode has not changed. The configuration is `$XDG_CONFIG_HOME/glass-remote/config.json` (`~/.config/glass-remote/config.json`; `%APPDATA%\glass-remote\config.json` on Windows), or the file `--config` names; `--remote HOST` and `--remote discover` add to it and `--name` sets the name in it. When no player is set, or the player cannot be reached, or its theme cannot be brought, the window says so and where the page is, and tries again every five seconds.

On start the remote reads the player's configuration and theme from the manager into `<cache>/<player>/` (`config/meter.txt` and `config/spectrum.txt` pointed into that home, with the theme, meter and rotation as the page says, `templates/<theme>/`, `templates_spectrum/<theme>/`, `fonts/`, `format-icons/`, `webfonts/`, `customfonts/`, and on a bundle `faces/<name>/face.txt`, the player's look where it is a face theme; a style set in an uploaded font is pointed at the copy under `customfonts/`), each file kept with its checksum so a later start brings only what changed. It then subscribes to the frames, connects to the channel, says who it is and where its page is, and draws. A tap on one of the theme's controls acts on the player through the channel, when the controls are on (the player's "Interactive controls" setting, which the remote follows); any other touch on a standalone remote plays or pauses the player. On a bundle showing the Glass interface a touch on the picture brings its bar or sends it away and does not play or pause, as on the player's own screen. `--cache` defaults to `$XDG_CACHE_HOME/glass-remote` or `~/.cache/glass-remote`. Starting a second remote on a machine where one runs opens nothing: it says where the running one's page is, and with `--settings` opens it.

Every other switch of `glass` applies: `--headless`, `--output`, `--fps`, `--meter`, `--theme` (a theme the remote has in its home).

## Installing a remote

The standalone remote is installed from [Glass's releases](https://github.com/foonerd/glass/releases) as below. The bundle is installed the same way from [glass-evo's releases](https://github.com/foonerd/glass-evo/releases), with `glass-evo-<version>` in the place of `glass-<version>` in every file name: the installers are the same ones.

### On Linux

The release carries one archive per processor, `glass-<version>-<arch>.tar.gz`: `x64` for a PC, `armv8` for a 64-bit Raspberry Pi OS, `armv7` for a 32-bit one (`arm` holds the same 32-bit build under the name Volumio gives that architecture; there is no build for an ARMv6 board). Each holds `remote/linux/install.sh`: run from the unpacked archive as the user who will run the display, it puts `glass` in `~/.local/bin` and two entries in the applications menu, **Glass Remote** (the display) and **Glass Remote Settings** (the page in a browser, starting the display when it is not running), with an icon; `--service` adds a user service that starts the display with the session and keeps it running (`sudo loginctl enable-linger $USER` for a screen that must come up before anyone logs in). SDL2 is the one library needed (`libsdl2-2.0-0`). `uninstall.sh` removes it all; `--purge` also the configuration and the cache. `remote/README.md` in the repository says the same. The installer installs whichever flavour its archive holds, Glass's or glass-evo's, and says which.

### On Windows

The release carries `glass-<version>-windows-x64.zip` with `glass.exe`, the `SDL2.dll` it loads and `remote\windows\install.ps1`. Unpack it and run the installer in a PowerShell window as the user who will run the display:

```powershell
powershell -ExecutionPolicy Bypass -File glass-<version>-windows-x64\remote\windows\install.ps1
```

It puts `glass.exe`, `SDL2.dll` and the movie's decoder beside them (`evovpeg.exe` and `evovprobe.exe`, signed as the display is) under the user's programs folder (`%LOCALAPPDATA%\Programs\Glass Remote`) and two entries in the Start menu, **Glass Remote** and **Glass Remote Settings**; `-Startup` also starts the display with the session, and `-Check` only says where the files would come from and which flavour they are. The installer installs whichever flavour its archive holds, Glass's or glass-evo's, and says which. Nothing needs administrator rights and nothing else needs installing; Windows 10 or later, 64 bit, is what the binary runs on. `uninstall.ps1` takes it out again, `-Purge` also the configuration (`%APPDATA%\glass-remote`) and the cache (`%LOCALAPPDATA%\glass-remote`). The binary also runs straight from the unpacked folder, `glass.exe --remote`, with every switch of the Linux one.

On a machine with no graphics driver, where Windows draws the desktop with its own Microsoft Basic Display Adapter (a virtual machine, a server, a card whose driver is not installed), the display draws its window with SDL's own renderer instead of Direct3D, and says so in its log and on the Status panel's **draws with** line; Direct3D there runs on Microsoft's software rasteriser, which leaves the window unresponsive to Windows while the display runs on. `SDL_RENDER_DRIVER` in the environment (`software`, `direct3d`, `direct3d11`, `opengl`) names a renderer and overrides that choice either way.

The Windows binary is the same display, cross-compiled with MinGW-w64 against the SDL project's MinGW package (`scripts/ship-windows.sh`; the builder image of `scripts/builder/Dockerfile` for a machine without MinGW). It is a remote only: the tap, the ring and the player's side are not in it. It is a windowed program: no console opens behind the meters when a Start menu entry starts it; started from a PowerShell or cmd window, it writes its lines to that window (the prompt comes back at once, since Windows does not wait for a windowed program), and `glass.exe --help` answers there. The executable carries the remote's icon and a version block, so Explorer, the taskbar and the file's Properties show what it is.

Two things Windows itself does on a first start:

- **Windows Defender Firewall** asks whether `glass` may accept connections on private networks. Allow it: players announce themselves with a broadcast to port 5579, and a remote that may not listen finds no player on the network (it can still be added by name or address); and the frames come in over UDP to the remote's own port, 5585, which a firewall that was not allowed drops without a word. The channel needs no rule of its own; the remote opens it. The page's Connection panel says what is blocked, and prints the rules to enter.
- **The signature.** The binary and the installer scripts are signed through Azure Artifact Signing, under Microsoft's public root and timestamped, so SmartScreen does not ask and Smart App Control lets the program run; the file's Properties show the signature on the Digital Signatures tab. A build made by hand from the source is not signed: SmartScreen then warns about a program it has not seen, "More info" and "Run anyway" let it run, and Smart App Control, where it is on, refuses it.

### On Android

The release carries `glass-<version>-android.apk`. Download it on the phone or tablet, open it, and allow the install when Android asks about apps from this source; the app is not in the Play Store. It is one APK for every supported device, with builds for arm64-v8a, armeabi-v7a and x86_64 inside it, and it needs Android 7.0 or later: an older Android stops at the install with a parse error before it looks at the CPU, and a 32-bit x86 tablet has no matching build in it. On such a tablet the player's Anymote page in the browser, `http://<player>:5582/anymote`, is the same face with nothing to install. Open **Glass Remote**. The first start shows the settings page's address on the screen, the device's own address on its network; open that page in the phone's own browser at `http://127.0.0.1:5583/`, or from any machine on the network at the address shown, and add the player. The app runs landscape with the theme fitted to the screen, keeps the screen on while it shows, and holds a Wi-Fi multicast lock so the players' announcements reach it; it asks for no permission beyond the network until a themes folder on the device is read. Android lets an app read what other apps put under Download only with access to the device's files, and Android's own question for it comes up on the device whenever the folder is read at the user's word and the access is missing: from the page (the folder's way chosen, another folder named, "Read the folder"), from the Themes gallery opened on the folder or turned to Folder, and once at the app's start where a theme from the folder is set. It is the screen "All files access" from Android 11 and the storage permission's question before it; where that permission was refused for good Android asks nothing, and the app's own screen in Android's settings opens instead, where Permissions gives it. The question opens over Glass: asked from the page in a browser on the same device, it comes when Glass is in front again. The access can also be given at any time in the system's settings for the app, and a theme that is set shows as soon as it is there, with no restart. The page says how things stand: beside "Read the folder" what is missing and what to do, under Status "Themes folder", and under Prerequisites the Android's API level and whether the access is given. Its configuration and what it brings from players live in the app's own storage, removed with the app. Its lines go to the system log under the tag `glass`, read with `adb logcat -s glass`. Android 7 or later; 64 bit arm, 32 bit arm and x86_64 devices.

The app is SDL's Android activity around the same display: the display is built as a library, `libmain.so`, that the activity loads and enters, and it runs as a remote with the settings above. Beside it the app carries a starter, `libglassdraw.so`: a small program under a library's name, which Android unpacks with the app's libraries and lets the app run from there. A remote draws a folder theme's previews by starting the display a second time without a window, and an app cannot be started that way; the starter loads `libmain.so` and enters the display for that drawing. The app's libraries are therefore unpacked when it is installed, not read from inside the package. `scripts/ship-android.sh` builds it, `scripts/android/Dockerfile` is the image with the Android SDK, NDK and emulator for a machine without them, and the release workflow builds and signs it. Every version carries the project's signing key, so an update installs over the previous one.

## Upgrading a remote

**Windows remotes from before the decoder shipped.** A Windows remote at 0.11.41 or earlier cannot bring itself to the current release from its Version panel in one piece: the program that unpacks an upgrade is the one being upgraded from, and those releases read Linux archives only, so the movie's decoder is left out; and on a machine with no graphics driver the old display can stop answering Windows at its restart. Bring such a remote to the current release once by running the installer from the release's zip, as under [On Windows](#on-windows), which keeps its settings, its players and its menu entries; from then on the Version panel's upgrades work as described here and carry the decoder. Linux and Android remotes are not affected.

A remote on Linux and on Windows brings itself up to date from its own settings page. The **Version** panel says what the remote is, Glass or the display built with the Glass interface and the Glass it is built on, and looks at the latest release of exactly that on GitHub: when **Look for a later release** is pressed, a minute after every start, and once a day. Where a later release is there, **Upgrade to** it:

1. fetches the archive for the machine and checks it against the size and the checksum the release states;
2. takes the display's binary out of it and tries it: it must start on this machine and say the release's version;
3. puts it in place of the one that runs, the one before kept beside it as `glass.prev`;
4. starts the display again as the new version, in its own process, however it was started: from the desktop entry, from a terminal, or by the user service, which sees its process go on. The settings page says "starting again as the new version" and follows: when the remote answers again the page reloads itself as the new version's, on the new port where the settings moved it.

The top bar has **Restart** and **Quit** beside Apply, for a panel with no keyboard, where Escape and Q cannot be pressed: Restart starts the display again as the binary in its place; Quit closes the window and the remote leaves, and where it runs under the user service the service is stopped, so nothing starts it again until asked. Each must be pressed twice within six seconds, so a touch by accident does nothing. On the remote's own screen, for a panel with only its touch screen and no other device at hand: hold a finger still for two seconds anywhere on the picture, and the display shows a page of its own over it with **Leave full screen** while the window is full screen or **Go full screen** while it is not, **Quit the remote** and **Cancel**; Quit asks once more. Go full screen takes the screen as the F key does, for this run; the Display setting decides how the next start opens. It is there whatever the theme shows and whether or not the Glass interface is on, and the screen says so where the user looks: the status screen shown with no player carries the words, and a theme on show carries them along its bottom for the first ten seconds after the remote starts, gone at the first touch. The top bar's **Close window** closes this page's own browser window: the remote opens its settings page in a Chromium or Chrome of its own where one is installed, in app mode with a profile of the remote's own, so that window is the remote's to close, and a second "Glass Remote Settings" launch asks the running remote to open it the same way; `GLASS_BROWSER` in the remote's environment names another program to open the page with. Where the page was opened the system's way instead, in the default browser, the page closes itself if its browser allows a page to do that, and says so if not.

The settings, the players and the cache stay as they are. A remote is offered the latest release, never a test release, unless **Offer test releases** on its Version panel is on: then, as on the player's System tab, it is offered the newest of the repository's last ten releases, a test release among them and said so, as soon as it is published; the switch is applied with the other settings.

<p align="center"><img src="images/remote-version.png" width="720" alt="A remote's Version panel with Offer test releases on"></p>

The standalone and the bundle each follow their own releases: an upgrade never changes the flavour.

A new version that cannot hold on does not stay. Until a start has lived a minute the upgrade is on trial, and the third start that finds it so puts the version before back and runs it; the one given up is kept as `glass.failed`. To go back by hand: stop the display, `mv ~/.local/bin/glass.prev ~/.local/bin/glass`, start it.

What the page can ask for is narrow on purpose. Its two routes take nothing from the request: the repository, the archive's name and the file inside it are fixed by what the display is, and the address must be the release's own on GitHub. Anyone who reaches the page on the network can start an upgrade, to the latest release and to nothing else.

On Windows the release's zip takes the archive's place, the display that runs is renamed to `glass.prev.exe` (a running program can be renamed there, not written over), the new one takes its name and is started while the old one leaves; `glass.failed.exe` is the one given up; `SDL2.dll` stays as installed.

A remote and its player still read one protocol: after a player's upgrade that changes it, upgrade the remotes too. On Android the panel says when a later release is out and links its package: opening it hands it to Android's own installer, which asks, checks the package's signature against the installed app's, and installs it over the app with the settings kept. The app installs nothing by itself.

### Signed releases

A release carries signed sums, see the Manager page's "Signed releases", and a remote holds its upgrade to them: the archive's digest as the release states it, then the signature over the sums with the project's public key the remote carries, then the archive's digest against the signed line for it. An archive that fails any of the three is not installed and the page says which. A release published before signing installs as before. The bundle does the same, with the same key.

### Install from a file on a remote

An extra, for a remote that cannot reach GitHub: "Install from a file" on the Version panel, off until turned on and applied with the other settings; off, the remote refuses such uploads. On, the panel takes this machine's archive from the release, downloaded on another machine: on Linux `glass-<version>-<arch>.tar.gz` (the bundle's `glass-evo-<version>-<arch>.tar.gz`), on Windows the `windows-x64` zip. The archive is held to the signature it carries inside, with no network, the binary for this machine is taken out of it, tried and put in place as an upgrade from GitHub is, the one before kept beside it, and the remote starts again as the new version. An archive of the other kind, Glass's on a bundle remote or glass-evo's on a Glass one, replaces this remote with that kind, settings kept, once the page has asked and you have said so. An archive published before signing carries no signature and is refused. On Android the app is installed by hand.

### The player's shelf

A remote looks for its release on the player first and on GitHub second. The player's Manager keeps archives for remotes on its System tab, under "Install from a file", see the Manager page's "Archives for remotes": one per product and platform, each held to the signature it carries inside. "Look for a later release" asks the player for this machine's archive, then GitHub, and offers the newer of the two; at the same version the player's copy, which is on the network here. The panel says when the release offered is from the player's shelf. An archive from the shelf is held to the signature inside it before its binary is tried, as one brought by hand is, and goes in the same way. A player with "Install from a file" off offers nothing, and the remote goes to GitHub as before. The remote needs no switch of its own for this. The bundle does the same.

## What is blocked: the Connection panel

The remote's page has a **Connection** panel, so a remote that shows nothing can say why without guessing. **Check now** tries each path to the player from the remote's side and judges the frames path from both ends:

| Path | How it is tried | What the row says |
| --- | --- | --- |
| The player's Manager, TCP 5582 | a connect with a three second limit | open, with the time it took; refused (the player is not listening there: serving is off, or the ports on its Remotes tab are others); timed out (dropped on the way: a firewall on the player, or a router between networks); unreachable (no route, or a name that does not resolve) |
| The player's channel, TCP 5581 | the same | the same |
| The player's own web, TCP 3000 | the same | the same; album art comes this way |
| The player's frames, UDP to this remote's port | the player is asked, over the channel, to send three probe datagrams to this remote's frames port | OPEN: they arrived; BLOCKED: the player sent them and none arrived, so a firewall on this machine drops UDP in on that port (or a router between networks does); NOT TESTED: the player could not send, or the channel is down |
| The player's beacon, UDP 5579 | not tried | used only to find players on the network; a player added by name needs it not |
| This page, TCP 5583 | not tried | reached from another device only where a firewall here allows it in |

Each row carries a sticker, green for a part that works, orange for a part that fails, grey for one not tested or only informative, and the panel's own sticker says connected, problem, or no connection in red when nothing answers.

The frames come in on one fixed port, 5585 unless the remote's configuration says another (`frames_port`; 0 lets the system choose), so a firewall rule can name it; a port in use falls back to one the system chooses, and the panel shows the one in use. Under the rows the panel prints the **firewall rules for this remote** in the terms every firewall takes, Bitdefender, Windows Defender Firewall, ufw and the rest: the program's full path, the direction, the protocol and the port, for the frames in, the beacon in (optional), this page in (optional), and the Manager, the channel and the web out. The ports are the player's own as its Remotes tab sets them, read from the player, never assumed.

<p align="center"><img src="images/remote-connection.png" width="720" alt="The Connection panel: each path tried, the frames path judged from both ends, the firewall rules"></p>

## Assets and prerequisites

The page has an **Assets** panel: every file the theme on show names, each brought here as the player offered it, failed (offered, and the fetch failed, with the reason), missing (the theme names it and the player does not have it, so the player's own screen lacks it too), or elsewhere (a path on the player, not a theme file); with the count of files the player offered and how many are here. A file that cannot be brought does not stop the sync: the display shows with what came, the Status row says how many failed, and the file is tried again at the next sync. The theme's own text is the one file without which nothing is shown. Each row carries a sticker, green brought, orange failed, red missing, grey for optional and elsewhere, the missing first; a file the display does without, a field's own font or a knob's picture, is **optional** rather than missing; and the theme row's own sticker is red with a file missing, orange with one failed, green with the theme whole. Each row names the meters whose lines name the file, and the files brought are listed only with **Show every file** on, a switch this browser remembers: what failed, is missing, optional or elsewhere always shows, and a whole theme is two lines. A report carries what is not fine; the downloaded one carries every file. The player's Manager lists the same files under a theme's **Details**, see [[Themes]]. The **Prerequisites** panel says what this machine has for the display to run: the program and how it was started (by hand or under the user service, with the version before kept beside it, or an upgrade on trial), what draws the frames and whether in software, the screens, the fonts brought, and the folders the remote keeps things in, with the free space; on Android also the system's API level and whether the app has access to the device's files.

## Reporting from a remote

The page has a **Report** panel, the remote's side of [[Troubleshooting]]'s "Reporting a problem". Say in a line what you did and what you saw and press **Make a report**: the report holds this remote's Status, Connection with the firewall rules, Assets, Prerequisites and Version panels as text, the player's side as far as the remote can read it from the player's Manager (Glass and glass-evo versions, who owns the screen, the theme on show, remote displays served and on which ports, the player's state, its recent problems), and this remote's last log lines. **Copy for the forum** puts it on the clipboard, cut to a post's size with a word on the file when it is longer; **Open a GitHub issue** opens one at the repository of what the remote is, Glass for the standalone and glass-evo for the bundle, through its form with the boxes the remote knows filled (its own version and the player's, its machine and the player's device, its screen, the player's theme, source and profile) and the report on the clipboard to paste into What happened; **Download the report** saves the whole as a text file, named by the remote and the minute, with the player's sheet under it as its Manager answered it. Addresses and host names stay hidden in all three unless **Reveal addresses** is pressed. The player's own report, made on its Status tab, is the other half: a problem seen from a remote is best posted with both.

<p align="center"><img src="images/remote-report.png" width="720" alt="The Report panel on a remote's page: the report made, with its buttons"></p>

The bundle behind it is `GET /api/support` on the remote's port, JSON: the remote (name, release, protocol, face, product, page), the player (name, host, address, release, its Manager's status sheet whole, or the reason it did not answer), the configuration, the status, the connection, the assets, the prerequisites, the upgrade state, and the last log lines with their times.

## The manager's Remotes tab

Turns the serving of remotes on, sets the three ports, and lists the remotes connected to the channel (name, address, what the remote is, the standalone at its Glass or the bundle by its face's name and version, its screen, since when, and a link to each one's settings page; a remote for which a later release of what it is has come out is marked, with how it is brought up to date: the Manager only says so, a remote upgrades itself) and those receiving frames (with the count sent), and whether the frames daemon runs. A remote that went without a word, its machine switched off at the wall or asleep, leaves the list within about a quarter of a minute.

<p align="center"><img src="images/manager-remotes.png" width="720" alt="The Remotes tab"></p>

## How a remote starts

```mermaid
sequenceDiagram
    participant R as Remote (glass --remote)
    participant M as Manager (port 5582)
    participant D as Frames daemon (UDP 5580)
    participant C as Channel (TCP 5581)
    R->>M: GET /api/remote/status (ports, name)
    R->>M: GET /api/remote/config, theme files, fonts, icons
    M-->>R: what changed since last time, by checksum
    R->>D: subscribe, every 5 s
    D-->>R: one datagram per hop, at most 60 a second
    R->>C: hello (name, screen, settings page)
    C-->>R: state, config, showing
    Note over R: draws. A config line with another version starts the session again, a showing line switches the meter
```

A remote that runs outlives its player's absence: while the channel is down it goes on drawing at its rate, its page says "waiting for the player", and it tries for the channel again two seconds after each try ended, beside its drawing, so a player that answers nothing holds nothing up. It follows the player again within a few seconds of its return.

The link itself checks that its other end is still there, at both ends. A machine whose power went, or that fell asleep or out of the network's reach, says no goodbye. So after five seconds of silence the link asks the other end for a sign of life, and when the asks stay unanswered the link is over: a remote says "waiting for the player" some ten seconds after its player's last word and tries for it from then on, and the player's Remotes tab lets go of a remote about a quarter of a minute after that remote's last word. The asking is TCP's own keepalive, done by the two systems with nothing said on the channel, so a remote and a player of different releases check each other, and one that is only busy is never taken for gone. One case takes longer: a line the player wrote to a remote that went in the same seconds is the system's to give up on, and that remote stays listed until it does.

The configuration's version covers the theme, the meter configuration, whose the player's screen is and the look chosen for glass-evo, so a remote starts its session again when any of them changes: a bundle following the player's screen puts its face on, or takes it off, within a few seconds of the screen changing hands.

## The wire, protocol 2

All integers little-endian. Protocol 2 carries the bank per channel with its peak hold; protocol 1 carried the raw spectrum of the channels' average. A remote reads one protocol only, so a remote and its player upgrade together: a remote of an earlier release ignores the player's frames and its beacon until it is upgraded.

### Frame packet (UDP, player to remote)

One per tick of the daemon's rate (`--rate`, 60 by default, 1 to 200), carrying the hops since the last merged by maximum, as the display merges the hops between two of its frames.

| Offset | Type | Field |
| --- | --- | --- |
| 0 | u32 | magic `GLSF` |
| 4 | u8 | protocol, 2 |
| 5 | u8 | flags: bit 0, one-bit audio (the peaks are density levels and the bands empty); bits 4 to 7, the onsets of the sub-bass, bass, mid and high groups |
| 6 | u16 | N, the bands per channel |
| 8 | u32 | seq: the daemon's own count of datagrams, wrapping; not the ring's, which starts again with every stream |
| 12 | u64 | the player's monotonic time, ns |
| 20 | u32 | rate, Hz |
| 24 | u8 | channels of the stream |
| 25 | u8 | L, the channels of the bank: 1 when the two read alike, else 2 |
| 26 | u16 | frames in the hop (the ring's count since the last datagram, not its running total) |
| 28 | f32 x2 | peak left, right (1.0 full scale) |
| 36 | f32 x2 | RMS left, right |
| 44 | u8 | the scale: 0 log, 1 mel, 2 linear |
| 45 | u8 | the FFT window as a power of two |
| 46 | u8 xNxL | the bank, channel by channel: 255 full scale, one step a quarter decibel down, 0 quieter than 63.75 dB down |
| 46+NxL | u8 xNxL | the peak hold, the same way |

At most 256 bands of two channels: 1070 bytes, one datagram inside an Ethernet frame. The peaks and RMS, which the needles follow, travel exact; the bands' quarter-decibel steps are finer than a pixel on any bar under 240 pixels per 60 dB. A remote takes a packet as the frame the player's own display reads, a one-channel bank standing for both; peaks and RMS are clamped to 0 to 4 on the way in and a value that is not a number reads as 0. A player whose audio process still runs the previous tap's ring has its raw spectrum projected onto the default bank (128 log bands, two channels) before it is sent.

When the player's ring goes quiet the daemon sends one frame of silence, which a remote takes as a stop; a remote that hears nothing for half a second shows silence anyway. A remote times its meter decay by the players' stamps on the packets, the time between two at the stream's rate, so a dropped datagram lengthens the decay of the next rather than losing it; the frames field stands in for the first packet and when the stamps are out of order. A remote orders packets by those stamps too, the count breaking a tie, so a daemon that numbered by the ring still feeds it across a track change.

### Subscribe (UDP, remote to player, to the frames port)

JSON, every five seconds: `{"glass":"subscribe","protocol":2,"id":"<stable id>","name":"<shown name>","release":"0.11.27"}`. Frames go to the datagram's source address until fifteen seconds pass without one; a subscribe of another protocol is dropped. A datagram from any other address than the player's is ignored by the remote.

### Beacon (UDP broadcast to the beacon port, from the player)

JSON, every five seconds and when the configuration changes, to the network broadcast address and to each interface's own:

```json
{"glass":"player","protocol":2,"name":"living-room","host":"living-room.local",
 "frames_port":5580,"channel_port":5581,"manager_port":5582,"player_port":3000,
 "release":"0.11.27","config":"9746a5ec","theme":"1280x720_custom_3","meter":"random"}
```

A remote talks to the address the beacon came from. A beacon with another protocol is not a player of this build.

### The channel over TCP

The [[Contracts]] page's channel, line for line, on the channel port; that page lists every line. The ones a remote adds or leans on are these. Up, once after connecting, from a remote:

```json
{"kind":"hello","remote":{"id":"hall-pi","name":"Hall","page":"http://192.168.1.31:5583/","release":"0.11.27","screen":[1280,720]},"clock":1798002446}
```

`page` is the remote's settings page, left out when it serves none. Beside `remote` the line carries `"clock"`, the remote's own clock in seconds since 1970 as the line is written: the player holds it against its own, and Find a problem names a remote whose clock is more than five minutes from the player's. A bundle adds `"face":"glass-evo 0.11.27"`, the face it was built with; the standalone remote leaves it out.

Down, when the configuration changes:

```json
{"kind":"config","version":"9746a5ec","theme":"1280x720_custom_3","meter":"random"}
```

The display on the player's own screen tells the plugin which meter it moves to, on its own channel (a run that draws previews for the Manager holds no screen and tells nothing):

```json
{"kind":"showing","theme":"1280x720_custom_3","meter":"gold"}
```

and the plugin passes that line down to every remote, and to a remote that connects, so a following remote shows the same meter.

### HTTP, from the manager

| Route | What it gives |
| --- | --- |
| `GET /api/remote/status` | The ports, the beacon as it is sent, the frames daemon's subscribers, the remotes on the channel, any problem the daemon or the channel reported, whether the player is headless. |
| `GET /api/remote/settings`, `POST /api/remote/settings` | `enabled`, `framesPort`, `channelPort`, `beaconPort` (and the manager's port, read-only). A post applies at once; `GLASS.MANAGER_RM_PORTS_INVALID` or `GLASS.MANAGER_RM_PORTS_CLASH` when refused. |
| `GET /api/remote/config` | `version`, `release`, `theme`, `meter`, `files.meter` and `files.spectrum` (the configuration texts), `face` (for a display built with a face: `owner`, `glass-evo` where its face holds the player's screen, and `theme`, the face theme the settings name as `name` and `text`, or null), `assets.fonts`, `assets.icons`, `assets.webfonts` and `assets.custom` (name, sha256, bytes): the plugin's fonts, the format icons (the plugin's own, then Volumio's), the player's web fonts, the font files in the directory the meter configuration's `font.path` names, and the fonts uploaded to the player. |
| `GET /api/remote/asset/font/:name`, `GET /api/remote/asset/icon/:name`, `GET /api/remote/asset/webfont/:name`, `GET /api/remote/asset/custom/:name` | One of the plugin's fonts, format icons, the player's web fonts or the uploaded fonts. |
| `GET /api/remote/track-file?uri=...&name=...` | One picture from the playing track's folder, by the track's location as the player reports it and a plain picture name; what a remote's folder layers, album records and reels are brought from. 404 otherwise, and for any folder but the playing track's. |
| `GET /api/themes/:folder/files` | The theme's files with checksums, and its spectrum twin's under `spectrum`. |
| `GET /api/themes/:folder/file?tree=templates\|templates_spectrum&path=...` | One file of the theme, only from inside it. |

## On the player

`glass-serve` is the frames daemon, started by the plugin as the player's user: `glass-serve --rate 60 --status /tmp/glass_serve.json --face /tmp/glass_face.sock` with `--port 5580` while remote displays are served, or `--local` when only the browser face is. It reads the live ring the way the display does, keeps the subscriber table, sends the frames, serves the same datagrams to browser pages on the face socket, and writes its state to the status file every two seconds: `port`, `rate`, `protocol`, the `subscribers` (address, id, name, release, seen, since, sent), the `ring` (path, rate, channels, bins, seq, live), `sent`, `pages` and `at`. The plugin starts it again after it leaves: five seconds the first time, doubling to a minute while it keeps leaving, back to five once a run lasts half a minute.

## The remote's page API

The page's routes, on the remote's own port, answer JSON: `GET /api/state` (`config`, the configuration; `status`: phase, player, channel, frames a second, theme, meter, screen, what the last sync brought, the rate in force, the page's address, and `face_shown`; `release` and `protocol`; `face`, the face a bundle was built with, null on the standalone; `product` (`name`, `repository`, `asset`, `binary`, `version`: what the remote is a release of, null where it is offered no upgrade) and `upgrade` (`phase`: `idle`, `checking`, `downloading`, `installing` or `restarting`; `latest`, the release last seen with its `version`, `bytes` and `sha256`; `available`; `checked_at`; `done`, the bytes fetched; `error`); `configPath` and `cache`), `POST /api/config` (the whole configuration, checked and kept, applied at once), `POST /api/player` (`host`, `manager_port`, `name`: added and put on show, the manager asked for its name and ports), `POST /api/active` (`id`), `POST /api/upgrade/check` and `POST /api/upgrade/install` (neither takes a body, both answer 202 at once and `upgrade` in the state says how it goes; 400 `no-upgrade` on a display offered none, 400 `up-to-date` where no later release is known, 409 `busy`), `DELETE /api/player/:id`, `GET /api/config/export` (the configuration as a file), `POST /api/config/import` (a configuration, checked and applied at once), `POST /api/window` (`mode`: `fullscreen`, `windowed` or `frameless`, applied to the open window at once, for the run), `GET /api/play-here` and `POST /api/play-here` (`on`, true or false, and `gain`, 0 to 100, either or both: Play here's switch and volume on this remote, applied at once and kept; the answer and the status carry `play_here` with `on`, `gain`, `state` in words and `shape`, the stream's rate, width and channels while one is on), `GET /api/discover?seconds=` (the beacons heard), `GET /api/player/themes` (the installed themes of the player on show with their meters, from its manager; `?id=` for another of the remote's players), `GET /api/local/themes?dir=` (the themes under a folder on the remote's machine, the configuration's folder when `dir` is left out: `folder`, `meters`, `spectrum`, `width`, `height`, and `problem` where a theme's text cannot be read, with the `templates` and `spectrum` folders resolved; `not-a-folder` when it cannot be read. `&act=1` marks a read the user asked for: on Android, where the app lacks access to the device's files, Android is then asked for it. Where that access is what is missing the answer, read or not, carries `access` with `words`, the fact, and `asked`, and a folder that cannot be read answers `no-access`). The status carries `folder` and `folder_at`, how and when the themes folder was last read; `prerequisites` carries `system` and `files_access` (`given` or `not given`) on Android. The status carries `monitors`, the screens the window's system reports, once the window has opened.

## Artwork on a remote

Album art comes from the player as it does on the player's own screen, and so does the artist fanart slideshow. Pictures a theme takes from the playing track's folder, folder layers and a record or reel picture from the album, are brought from the player's manager into the remote's cache home, under `track/`, once per track folder and off the frame loop, so they appear a moment after the track starts and a track change costs no frame. A bundle also brings the picture when nothing plays, where the player's look names one, to `backgrounds/` under its home beside the faces, and shows it behind the clock as the player's screen does; a change of picture on the player reaches the remote with the configuration.

## The forecast on a remote

The forecast a bundle shows is the player's reading: the player asks the weather service, and hands each reading to every display with the moment it ends, three hours after it was read. A remote lets go of the forecast at that moment by its own clock, also with the player switched off, so a forecast is never older on a remote than on the player. Its log says so once, "the last reading is over". The next reading from the player brings the forecast back. The remote's clock should be right for this: one that is ahead lets a forecast go that much early, one that is behind keeps it that much longer once the player is away. Find a problem on the player, under the remotes and under the forecast, names a remote whose clock differs from the player's by more than five minutes.

## The movie on a remote

When the player plays a video file with the picture on (the [[Manager]]'s Video tab, **Show the picture of a video file**), a Linux or Windows remote shows the film in the theme's box too, as the player's screen does: the player serves the file to the remote, and the remote decodes it with the decoder the release archive carries beside the display, Glass's own `evovpeg` and `evovprobe` (the installers put them beside the display, and the remote's own upgrade keeps them in step), reading the file over HTTP with range seeks, scaled on the way to the box's size and held to the room's sound by the sound output delay the player measured or has set; the remote measures nothing of its own, since the sound it is held to is the player's. A remote that should use the machine's own `ffmpeg` and `ffprobe` on the path instead says so in its settings file, `"decoder": "system"`; the Status panel's movie row names which decoder runs. A seek on the player shows the new place within a second and a half, a pause holds the frame, a stop leaves the box clean. The remote's page says what the movie does on its Status panel, **The movie**: off on the player, no box in the meter shown, the decoder this machine lacks, or the file showing with the delay applied. A remote with no decoder to run (an install from before the archive carried one, or `"decoder": "system"` on a machine without ffmpeg) shows the theme with the words in the movie's box, "No picture on this remote: no decoder ran on this machine", and what to do, and the row says so too; a file that cannot be opened for another reason puts that reason in the box the same way. The file is served to a remote only while the switch is on. An Android remote does not show the movie.

A tap in the film's box on the remote brings the picture to the remote's whole screen, decoded again at that size, letterboxed with a blurred dimmed copy of the frame in the bars and the theme and the face hidden under it; the next tap brings the box back. The tap is the remote's own: the player's screen is not moved by it, as the player's tap does not move the remote. The remote's way out, a finger held two seconds, stays ahead of the tap. The Status panel's **The movie** row says "at the whole screen after a tap" while it is.

## Where the Android app comes from

The release page, as the Linux and Windows remotes do; the app is not in the Play Store.
